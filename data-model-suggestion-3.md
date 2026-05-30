# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: Distributed Tracing Platform · Created: 2026-05-26

## Philosophy

A distributed tracing platform is inherently event-sourced: spans ARE immutable events. This model embraces that reality by treating the span ingest stream as the primary event source and building all platform state — service maps, latency metrics, SLO compliance, anomaly baselines, and alert status — as materialised projections from that stream. Platform configuration changes (sampling rules, alert definitions, SLO targets) are also recorded as events, making the entire system's history reproducible.

The architecture has two event stores: the **span store** for telemetry data (the product's core), and a **platform event store** for configuration and operational events. Read models are projections optimised for specific views: the service map, trace search index, latency dashboard, SLO burn rates, and anomaly feed. When a new dashboard or analysis is needed, a new projection is built by replaying the span stream — no ETL pipeline required.

This design is particularly powerful for AI-augmented debugging: the anomaly detection model operates directly on the span event stream, and its outputs (detected anomalies, root-cause suggestions) are themselves events that feed into the anomaly feed projection. The entire chain — from span ingest through anomaly detection to alert firing — is traceable and reproducible.

**Best for:** Platforms prioritising AI-powered debugging, reproducible analytics, and the ability to add new projections (dashboards, reports, integrations) without schema changes.

**Trade-offs:**
- (+) Spans are already immutable events — no impedance mismatch
- (+) New analytics views are just new projections from existing data
- (+) AI anomaly detection operates directly on the event stream
- (+) Full audit trail for platform configuration changes
- (+) Temporal queries ("what was the SLO status at deploy time?") are natural
- (-) Read models must be maintained; adding a new view requires projection code
- (-) Span store grows large and requires tiered retention
- (-) Eventual consistency between span ingest and read models
- (-) Platform event store is a second persistence layer to operate

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| OpenTelemetry Specification | Span store schema maps to OTel span data model |
| OTLP v1.10.0 | Ingest writes to span_store via OTLP receiver |
| W3C Trace Context | trace_id/span_id in W3C hex format |
| OTel Semantic Conventions | All attributes follow semconv naming |
| CloudEvents 1.0 | Platform events use CloudEvents envelope |
| TraceQL | Query engine reads from rm_trace_index projection |
| OpenMetrics 1.0 | Projection health exposed as /metrics |
| OAuth 2.0 / OIDC | Authentication events in platform store |

---

## Span Store (Telemetry Events)

### span_store

```sql
CREATE TABLE span_store (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    -- W3C Trace Context
    trace_id        TEXT NOT NULL,
    span_id         TEXT NOT NULL,
    parent_span_id  TEXT,
    -- Identity
    service_name    TEXT NOT NULL,
    operation_name  TEXT NOT NULL,
    span_kind       TEXT NOT NULL DEFAULT 'internal' CHECK (span_kind IN (
                        'internal', 'server', 'client', 'producer', 'consumer'
                    )),
    -- Timing
    start_time      TIMESTAMPTZ NOT NULL,
    end_time        TIMESTAMPTZ NOT NULL,
    duration_ns     BIGINT NOT NULL,
    -- Status
    status_code     TEXT NOT NULL DEFAULT 'unset' CHECK (status_code IN (
                        'unset', 'ok', 'error'
                    )),
    status_message  TEXT,
    is_root         BOOLEAN NOT NULL DEFAULT false,
    -- Attributes (full OTel data model)
    resource_attributes JSONB NOT NULL DEFAULT '{}',
    span_attributes JSONB NOT NULL DEFAULT '{}',
    events_json     JSONB NOT NULL DEFAULT '[]',
    links_json      JSONB NOT NULL DEFAULT '[]',
    -- Instrumentation
    instrumentation_library TEXT,
    -- Sampling metadata
    sampling_priority INTEGER,
    sampling_reason TEXT,
    -- Ingest metadata
    received_at     TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (start_time);

CREATE INDEX idx_span_store_trace ON span_store (tenant_id, trace_id);
CREATE INDEX idx_span_store_service ON span_store (tenant_id, service_name, start_time);
CREATE INDEX idx_span_store_error ON span_store (tenant_id, start_time)
    WHERE status_code = 'error';
CREATE INDEX idx_span_store_root ON span_store (tenant_id, start_time)
    WHERE is_root = true;
CREATE INDEX idx_span_store_duration ON span_store (tenant_id, duration_ns, start_time);
CREATE INDEX idx_span_store_attributes ON span_store USING GIN (span_attributes);
```

---

## Platform Event Store (Configuration & Operations)

### platform_events

```sql
CREATE TABLE platform_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type     TEXT NOT NULL CHECK (stream_type IN (
                        'tenant', 'user', 'service', 'sampling',
                        'alert', 'slo', 'anomaly', 'ai', 'config'
                    )),
    stream_id       UUID NOT NULL,
    sequence_num    BIGINT NOT NULL,
    event_type      TEXT NOT NULL,
    event_data      JSONB NOT NULL,
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- CloudEvents
    ce_source       TEXT NOT NULL,
    ce_specversion  TEXT NOT NULL DEFAULT '1.0',
    ce_type         TEXT NOT NULL,
    ce_time         TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- Actor
    actor_id        UUID,
    actor_type      TEXT NOT NULL DEFAULT 'user' CHECK (actor_type IN (
                        'user', 'system', 'ai', 'api_key',
                        'collector', 'projector', 'anomaly_detector',
                        'slo_evaluator', 'alert_engine'
                    )),
    tenant_id       UUID NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_type, stream_id, sequence_num)
);

CREATE INDEX idx_platform_stream ON platform_events (stream_type, stream_id, sequence_num);
CREATE INDEX idx_platform_type ON platform_events (event_type, created_at);
CREATE INDEX idx_platform_tenant ON platform_events (tenant_id, created_at);
CREATE INDEX idx_platform_actor ON platform_events (actor_id, created_at);
```

### projection_checkpoints

```sql
CREATE TABLE projection_checkpoints (
    projection_name TEXT PRIMARY KEY,
    last_span_id    UUID,                -- last processed span
    last_span_time  TIMESTAMPTZ,
    last_event_id   UUID,                -- last processed platform event
    last_event_seq  BIGINT,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Platform Event Taxonomy

### Tenant Stream
| Event | Key Fields |
|-------|------------|
| `tenant.created` | name, slug, plan, retention_days |
| `tenant.plan_changed` | old_plan, new_plan |
| `tenant.config_updated` | changed_keys, old_values, new_values |
| `tenant.rate_limit_changed` | max_spans_per_second |
| `tenant.suspended` | reason |
| `tenant.reactivated` | |

### User Stream
| Event | Key Fields |
|-------|------------|
| `user.created` | email, role, scopes |
| `user.role_changed` | old_role, new_role |
| `user.api_key_created` | key_prefix, scopes |
| `user.api_key_revoked` | key_prefix, reason |
| `user.deactivated` | reason |

### Service Stream (derived from span analysis)
| Event | Key Fields |
|-------|------------|
| `service.discovered` | service_name, environment, first_span_time |
| `service.operation_discovered` | operation_name |
| `service.dependency_discovered` | target_service, operation |
| `service.metrics_updated` | spans_per_sec, error_rate, p50/p95/p99 |
| `service.marked_inactive` | last_seen_at |

### Sampling Stream
| Event | Key Fields |
|-------|------------|
| `sampling.rule_created` | name, type, priority, conditions, rate |
| `sampling.rule_updated` | changes |
| `sampling.rule_activated` | rule_id |
| `sampling.rule_deactivated` | rule_id, reason |
| `sampling.rule_deleted` | rule_id |

### Alert Stream
| Event | Key Fields |
|-------|------------|
| `alert.defined` | name, type, service, conditions, notifications |
| `alert.updated` | changes |
| `alert.muted` | duration, reason |
| `alert.unmuted` | |
| `alert.disabled` | reason |
| `alert.incident_opened` | trigger_value, threshold, sample_traces |
| `alert.incident_acknowledged` | user_id |
| `alert.incident_resolved` | resolved_value, duration |
| `alert.notification_sent` | channel, status |

### SLO Stream
| Event | Key Fields |
|-------|------------|
| `slo.defined` | name, service, type, target, window |
| `slo.updated` | changes |
| `slo.status_changed` | old_status, new_status (healthy→warning→breaching) |
| `slo.burn_rate_calculated` | sli, budget_remaining, burn_1h/6h/24h |
| `slo.budget_exhausted` | sli_at_exhaustion |
| `slo.deactivated` | reason |

### Anomaly Stream
| Event | Key Fields |
|-------|------------|
| `anomaly.detected` | service, type, severity, correlated_attributes |
| `anomaly.root_cause_suggested` | suggestion, confidence, evidence |
| `anomaly.acknowledged` | user_id |
| `anomaly.resolved` | resolution_summary |
| `anomaly.false_positive` | user_id, reason |

### AI Stream
| Event | Key Fields |
|-------|------------|
| `ai.suggestion_generated` | type, context, suggestion, confidence |
| `ai.suggestion_accepted` | suggestion_id, user_id |
| `ai.suggestion_rejected` | suggestion_id, user_id, reason |
| `ai.query_translated` | natural_language, traceql, user_id |
| `ai.model_updated` | model_id, version, training_window |
| `ai.baseline_recalculated` | service, metric, old_baseline, new_baseline |

---

## Read Models

### rm_service_map

```sql
CREATE TABLE rm_service_map (
    service_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id           UUID NOT NULL,
    service_name        TEXT NOT NULL,
    deployment_environment TEXT,
    status              TEXT NOT NULL DEFAULT 'active',
    -- Current metrics
    spans_per_second    NUMERIC(12, 2),
    error_rate          NUMERIC(5, 4),
    p50_ms              NUMERIC(12, 2),
    p95_ms              NUMERIC(12, 2),
    p99_ms              NUMERIC(12, 2),
    -- Operations
    operations          JSONB NOT NULL DEFAULT '[]',
    -- [{ "name": "GET /api/users", "rate": 50.2, "error_rate": 0.01, "p99_ms": 120 }]
    -- Dependencies (edges in the service graph)
    dependencies        JSONB NOT NULL DEFAULT '[]',
    -- [{ "target": "postgres-db", "operation": "SELECT",
    --    "call_rate": 150.2, "error_rate": 0.001, "p99_ms": 12.5 }]
    depended_on_by      JSONB NOT NULL DEFAULT '[]',
    -- Resource attributes
    resource_attributes JSONB NOT NULL DEFAULT '{}',
    first_seen_at       TIMESTAMPTZ,
    last_seen_at        TIMESTAMPTZ,
    -- SLO summary
    slos                JSONB NOT NULL DEFAULT '[]',
    -- Projection metadata
    last_span_time      TIMESTAMPTZ NOT NULL,
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, service_name, deployment_environment)
);

CREATE INDEX idx_rm_service_tenant ON rm_service_map (tenant_id);
CREATE INDEX idx_rm_service_name ON rm_service_map (service_name);
```

### rm_trace_index

```sql
CREATE TABLE rm_trace_index (
    trace_id            TEXT NOT NULL,
    tenant_id           UUID NOT NULL,
    -- Root span summary
    root_service        TEXT NOT NULL,
    root_operation      TEXT NOT NULL,
    start_time          TIMESTAMPTZ NOT NULL,
    duration_ns         BIGINT NOT NULL,
    -- Status
    has_error           BOOLEAN NOT NULL DEFAULT false,
    status_code         TEXT NOT NULL,
    -- Shape
    span_count          INTEGER NOT NULL DEFAULT 1,
    service_count       INTEGER NOT NULL DEFAULT 1,
    services            TEXT[] NOT NULL DEFAULT '{}',
    depth               INTEGER NOT NULL DEFAULT 1,
    -- Key attributes (denormalized for search)
    root_attributes     JSONB NOT NULL DEFAULT '{}',
    -- Subset of root span attributes for fast filtering:
    -- { "http.response.status_code": 500, "user.id": "...",
    --   "deployment.environment": "production" }
    -- Sampling
    sampling_reason     TEXT,
    -- Projection metadata
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, trace_id)
) PARTITION BY RANGE (start_time);

CREATE INDEX idx_rm_trace_service ON rm_trace_index (tenant_id, root_service, start_time);
CREATE INDEX idx_rm_trace_error ON rm_trace_index (tenant_id, start_time)
    WHERE has_error = true;
CREATE INDEX idx_rm_trace_duration ON rm_trace_index (tenant_id, duration_ns, start_time);
CREATE INDEX idx_rm_trace_services ON rm_trace_index USING GIN (services);
CREATE INDEX idx_rm_trace_attrs ON rm_trace_index USING GIN (root_attributes);
```

### rm_latency_metrics

```sql
CREATE TABLE rm_latency_metrics (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id           UUID NOT NULL,
    service_name        TEXT NOT NULL,
    operation_name      TEXT,             -- null = service-level aggregate
    environment         TEXT,
    -- Time bucket
    bucket_time         TIMESTAMPTZ NOT NULL,
    bucket_width        TEXT NOT NULL CHECK (bucket_width IN (
                            '1m', '5m', '15m', '1h', '6h', '1d'
                        )),
    -- Metrics
    request_count       BIGINT NOT NULL DEFAULT 0,
    error_count         BIGINT NOT NULL DEFAULT 0,
    error_rate          NUMERIC(5, 4),
    p50_ns              BIGINT,
    p95_ns              BIGINT,
    p99_ns              BIGINT,
    max_ns              BIGINT,
    min_ns              BIGINT,
    avg_ns              BIGINT,
    -- Histogram buckets for custom percentile calculation
    histogram_json      JSONB,
    -- Projection metadata
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, service_name, operation_name, environment, bucket_time, bucket_width)
) PARTITION BY RANGE (bucket_time);

CREATE INDEX idx_rm_latency_service ON rm_latency_metrics
    (tenant_id, service_name, bucket_width, bucket_time);
CREATE INDEX idx_rm_latency_operation ON rm_latency_metrics
    (tenant_id, service_name, operation_name, bucket_width, bucket_time);
```

### rm_slo_burn_rate

```sql
CREATE TABLE rm_slo_burn_rate (
    slo_id              UUID PRIMARY KEY,
    tenant_id           UUID NOT NULL,
    name                TEXT NOT NULL,
    service_name        TEXT NOT NULL,
    operation           TEXT,
    environment         TEXT,
    -- Target
    sli_type            TEXT NOT NULL,
    target_pct          NUMERIC(7, 4) NOT NULL,
    latency_threshold_ms INTEGER,
    window_days         INTEGER NOT NULL,
    -- Current state
    current_sli         NUMERIC(7, 4),
    error_budget_total  NUMERIC(12, 4),   -- total allowed bad events
    error_budget_consumed NUMERIC(12, 4),
    error_budget_remaining_pct NUMERIC(7, 4),
    -- Burn rates
    burn_rate_1h        NUMERIC(8, 4),
    burn_rate_6h        NUMERIC(8, 4),
    burn_rate_24h       NUMERIC(8, 4),
    burn_rate_3d        NUMERIC(8, 4),
    -- Status
    status              TEXT NOT NULL DEFAULT 'healthy' CHECK (status IN (
                            'healthy', 'warning', 'breaching', 'exhausted'
                        )),
    status_changed_at   TIMESTAMPTZ,
    -- Counters
    total_events        BIGINT NOT NULL DEFAULT 0,
    good_events         BIGINT NOT NULL DEFAULT 0,
    bad_events          BIGINT NOT NULL DEFAULT 0,
    -- Time range
    window_start        TIMESTAMPTZ NOT NULL,
    window_end          TIMESTAMPTZ NOT NULL,
    -- Projection metadata
    last_span_time      TIMESTAMPTZ NOT NULL,
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_slo_tenant ON rm_slo_burn_rate (tenant_id);
CREATE INDEX idx_rm_slo_service ON rm_slo_burn_rate (tenant_id, service_name);
CREATE INDEX idx_rm_slo_status ON rm_slo_burn_rate (status)
    WHERE status IN ('warning', 'breaching', 'exhausted');
```

### rm_anomaly_feed

```sql
CREATE TABLE rm_anomaly_feed (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id           UUID NOT NULL,
    anomaly_type        TEXT NOT NULL CHECK (anomaly_type IN (
                            'latency_spike', 'error_rate_increase',
                            'throughput_drop', 'new_error_type',
                            'dependency_degradation', 'attribute_correlation',
                            'deploy_regression', 'capacity_pressure'
                        )),
    severity            TEXT NOT NULL CHECK (severity IN (
                            'info', 'warning', 'critical'
                        )),
    status              TEXT NOT NULL DEFAULT 'open' CHECK (status IN (
                            'open', 'acknowledged', 'resolved', 'false_positive'
                        )),
    detected_at         TIMESTAMPTZ NOT NULL,
    -- Scope
    service_name        TEXT NOT NULL,
    operation           TEXT,
    environment         TEXT,
    -- Detection
    baseline_value      NUMERIC(12, 4),
    anomalous_value     NUMERIC(12, 4),
    deviation_sigma     NUMERIC(6, 2),    -- standard deviations from baseline
    -- Correlated attributes (BubbleUp-style)
    correlated_attributes JSONB NOT NULL DEFAULT '[]',
    -- [{ "key": "http.response.status_code", "value": "503",
    --    "impact_score": 0.94, "affected_span_pct": 0.87 },
    --  { "key": "k8s.pod.name", "value": "payment-api-7f8d9...",
    --    "impact_score": 0.72, "affected_span_pct": 0.65 }]
    -- AI root cause
    root_cause_json     JSONB,
    -- { "suggestion": "...", "confidence": 0.89,
    --   "evidence": [...], "recommended_action": "..." }
    -- Sample traces
    sample_trace_ids    TEXT[] DEFAULT '{}',
    -- Resolution
    resolved_at         TIMESTAMPTZ,
    resolved_by         TEXT,
    resolution_notes    TEXT,
    -- Linked alert
    alert_incident_id   UUID,
    -- Projection metadata
    source_event_id     UUID,
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_anomaly_tenant ON rm_anomaly_feed (tenant_id, detected_at);
CREATE INDEX idx_rm_anomaly_service ON rm_anomaly_feed (tenant_id, service_name);
CREATE INDEX idx_rm_anomaly_status ON rm_anomaly_feed (status)
    WHERE status IN ('open', 'acknowledged');
CREATE INDEX idx_rm_anomaly_severity ON rm_anomaly_feed (tenant_id, severity, detected_at);
```

---

## Example Queries

### Replay service topology changes after a deployment

```sql
SELECT ce_time, event_type, event_data
FROM platform_events
WHERE stream_type = 'service'
  AND tenant_id = $1
  AND event_type IN ('service.discovered', 'service.dependency_discovered',
                     'service.metrics_updated')
  AND ce_time BETWEEN $2 AND $3
ORDER BY ce_time;
```

### SLO status history (what was the burn rate at deploy time?)

```sql
SELECT ce_time, event_type,
       event_data->>'sli' AS sli,
       event_data->>'budget_remaining' AS budget,
       event_data->>'burn_rate_1h' AS burn_1h,
       event_data->>'status' AS status
FROM platform_events
WHERE stream_type = 'slo'
  AND stream_id = $1           -- SLO stream ID
  AND event_type = 'slo.burn_rate_calculated'
  AND ce_time BETWEEN $2 AND $3
ORDER BY ce_time;
```

### Anomaly detection audit trail

```sql
SELECT ce_time, event_type, event_data
FROM platform_events
WHERE stream_type = 'anomaly'
  AND tenant_id = $1
  AND ce_time > now() - interval '24 hours'
ORDER BY ce_time;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Span Store | 1 | Partitioned immutable span data (the product's core) |
| Platform Events | 2 | Configuration/operational events + projection checkpoints |
| Read Models | 5 | Service map, trace index, latency metrics, SLO burn rates, anomaly feed |
| **Total** | **8** | |

---

## Key Design Decisions

1. **Dual event store architecture** — span_store holds telemetry events (the product), platform_events holds configuration events (the platform). Spans are the high-volume hot path; platform events are low-volume control plane. Different retention and scaling characteristics justify the separation.

2. **Trace index as a projection** — `rm_trace_index` is built by a projector that processes root spans from `span_store`, extracting trace-level metadata for fast trace-list queries. This avoids the dual-write problem of maintaining both spans and traces on ingest.

3. **Latency metrics as time-bucketed projection** — `rm_latency_metrics` pre-computes percentiles and counts per service/operation/time-bucket. Multiple bucket widths (1m through 1d) support both real-time dashboards and historical analysis without scanning raw spans.

4. **SLO burn rates as a continuously updated projection** — `rm_slo_burn_rate` is updated by a projector that continuously evaluates spans against SLO targets. Multiple burn-rate windows (1h, 6h, 24h, 3d) follow the multi-window SLO burn-rate methodology.

5. **Anomaly feed as the AI output surface** — `rm_anomaly_feed` stores detected anomalies with their correlated attributes (the BubbleUp-equivalent) and AI root-cause suggestions. Engineers interact with anomalies here rather than querying raw spans.

6. **Platform events capture configuration provenance** — every sampling rule change, alert definition, SLO modification, and anomaly acknowledgment is an immutable event. This enables temporal questions like "what sampling rules were active when we missed that incident?"

7. **Projector-centric architecture** — dedicated actor types (`projector`, `anomaly_detector`, `slo_evaluator`, `alert_engine`) process event streams and update read models. Each projector tracks its checkpoint in `projection_checkpoints`, enabling replay and catch-up.

8. **Span store partitioned by start_time** — time-based partitioning enables efficient retention management (drop old partitions) and time-range queries. Combined with object-storage offloading (S3/GCS), this supports cost-efficient long-term retention.

9. **Correlated attributes on anomalies** — each anomaly carries the attributes most correlated with the degradation, with impact scores. This is the data structure that powers the "BubbleUp" equivalent: "503 errors concentrated on pod payment-api-7f8d9, affecting 87% of slow spans."

10. **No separate alerts table in event store** — alert definitions and incidents are events in the platform event stream. The read models serve the alert dashboard; the event stream provides the audit trail. Configuration changes (alert created, muted, updated) are events, not mutable rows.
