# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Distributed Tracing Platform · Created: 2026-05-26

## Philosophy

This model separates the tracing platform into distinct relational tables for every major concept: tenants, services, service dependencies, traces, spans, sampling rules, alerts, SLO definitions, and AI suggestions. The spans table is partitioned by time for cost-efficient retention and query performance, while the control-plane tables (tenants, services, alerts, SLOs) use standard relational design.

The design follows OpenTelemetry's data model closely: a trace is a collection of spans, each span has a service, operation, timing, status, and arbitrary attributes stored in a JSONB column. Service dependencies are derived from span parent-child relationships and materialised for the service map. The separation of traces (lightweight metadata) from spans (full detail) enables two-tier querying: fast trace-list filtering on the traces table, then span-level drill-down.

This model is most appropriate for the platform's PostgreSQL control plane. Production span storage at scale would typically use ClickHouse or object storage (S3/Parquet), but the relational DDL here captures the complete data model and can serve as the schema for a reference implementation or smaller deployments.

**Best for:** Reference implementation, smaller deployments, and as the control-plane schema alongside a columnar span store (ClickHouse) for production scale.

**Trade-offs:**
- (+) Clear entity separation enables fine-grained access control per tenant
- (+) Service and dependency tables support fast service-map rendering
- (+) SLO and alert definitions are first-class relational entities with FK integrity
- (+) Standard SQL for all control-plane queries
- (-) Spans table at high volume (millions/sec) requires partitioning and eventually columnar storage
- (-) Span attributes in JSONB lose the high-cardinality query advantage of columnar storage
- (-) Normalised trace → span join is slower than denormalised wide-event access
- (-) Service discovery via span ingestion requires async materialisation

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| OpenTelemetry Specification | Span schema maps directly to OTel trace data model |
| OTLP v1.10.0 | Ingest endpoint writes to spans table via OTLP receiver |
| W3C Trace Context | trace_id and span_id follow W3C 128-bit/64-bit formats |
| OTel Semantic Conventions | resource_attributes and span_attributes use semconv keys |
| TraceQL | Query engine reads from spans table with attribute filtering |
| OpenMetrics 1.0 | Internal platform metrics exposed via /metrics endpoint |
| Protocol Buffers (proto3) | OTLP ingest format; gRPC query API definitions |
| OAuth 2.0 / OIDC | Tenant authentication and API key management |
| OWASP API Security Top 10 | Rate limiting and authorisation on ingest/query APIs |
| B3 Propagation | Legacy span context extraction supported alongside W3C |

---

## Multi-Tenant Control Plane

### tenants

```sql
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    plan            TEXT NOT NULL DEFAULT 'free' CHECK (plan IN (
                        'free', 'pro', 'enterprise', 'self_hosted'
                    )),
    status          TEXT NOT NULL DEFAULT 'active' CHECK (status IN (
                        'active', 'suspended', 'trial', 'cancelled'
                    )),
    retention_days  INTEGER NOT NULL DEFAULT 30,
    max_spans_per_second BIGINT,         -- rate limit; null = unlimited
    max_traces_per_day BIGINT,
    storage_backend TEXT NOT NULL DEFAULT 'postgres' CHECK (storage_backend IN (
                        'postgres', 'clickhouse', 's3_parquet', 'gcs_parquet'
                    )),
    storage_config  JSONB NOT NULL DEFAULT '{}',
    -- { "bucket": "traces-prod", "prefix": "tenant-123/",
    --   "region": "us-east-1", "compression": "zstd" }
    config_json     JSONB NOT NULL DEFAULT '{}',
    -- { "default_sampling_rate": 0.1,
    --   "tail_sampling_enabled": true,
    --   "genai_tracing_enabled": true,
    --   "timezone": "America/New_York" }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_tenants_slug ON tenants (slug);
```

### users

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    email           TEXT NOT NULL,
    full_name       TEXT NOT NULL,
    role            TEXT NOT NULL CHECK (role IN (
                        'owner', 'admin', 'engineer', 'viewer',
                        'service_account'
                    )),
    api_key_hash    TEXT,                -- hashed API key for service accounts
    api_key_prefix  TEXT,                -- first 8 chars for identification
    scopes          TEXT[] DEFAULT '{}', -- e.g., ['traces:write', 'traces:read', 'alerts:manage']
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);

CREATE INDEX idx_users_tenant ON users (tenant_id);
CREATE INDEX idx_users_api_key ON users (api_key_prefix) WHERE api_key_prefix IS NOT NULL;
```

---

## Service Topology

### services

```sql
CREATE TABLE services (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    service_name    TEXT NOT NULL,        -- OTel resource attribute: service.name
    service_version TEXT,                 -- service.version
    service_namespace TEXT,               -- service.namespace
    deployment_environment TEXT,          -- deployment.environment
    -- Discovery
    first_seen_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_seen_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- Metrics (rolling window, updated by projector)
    spans_per_second NUMERIC(12, 2),
    error_rate      NUMERIC(5, 4),       -- 0.0000 to 1.0000
    p50_latency_ms  NUMERIC(12, 2),
    p95_latency_ms  NUMERIC(12, 2),
    p99_latency_ms  NUMERIC(12, 2),
    -- Operations discovered
    operations      TEXT[] DEFAULT '{}',
    -- Resource attributes
    resource_attributes JSONB NOT NULL DEFAULT '{}',
    -- { "service.name": "payment-api", "service.version": "2.3.1",
    --   "deployment.environment": "production",
    --   "host.name": "...", "k8s.namespace.name": "...",
    --   "k8s.deployment.name": "..." }
    status          TEXT NOT NULL DEFAULT 'active' CHECK (status IN (
                        'active', 'inactive', 'deprecated'
                    )),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, service_name, deployment_environment)
);

CREATE INDEX idx_services_tenant ON services (tenant_id);
CREATE INDEX idx_services_name ON services (service_name);
CREATE INDEX idx_services_env ON services (tenant_id, deployment_environment);
CREATE INDEX idx_services_last_seen ON services (last_seen_at);
```

### service_dependencies

```sql
CREATE TABLE service_dependencies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    source_service_id UUID NOT NULL REFERENCES services(id),
    target_service_id UUID NOT NULL REFERENCES services(id),
    operation       TEXT,                -- target operation called
    -- Edge metrics (rolling window)
    call_rate       NUMERIC(12, 2),      -- calls per second
    error_rate      NUMERIC(5, 4),
    p50_latency_ms  NUMERIC(12, 2),
    p95_latency_ms  NUMERIC(12, 2),
    p99_latency_ms  NUMERIC(12, 2),
    first_seen_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_seen_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, source_service_id, target_service_id, operation)
);

CREATE INDEX idx_deps_tenant ON service_dependencies (tenant_id);
CREATE INDEX idx_deps_source ON service_dependencies (source_service_id);
CREATE INDEX idx_deps_target ON service_dependencies (target_service_id);
```

---

## Trace & Span Storage

### traces

```sql
CREATE TABLE traces (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    trace_id        TEXT NOT NULL,        -- W3C 128-bit hex trace ID
    -- Root span summary
    root_service_name TEXT NOT NULL,
    root_operation  TEXT NOT NULL,
    root_span_id    TEXT NOT NULL,        -- 64-bit hex span ID
    -- Timing
    start_time      TIMESTAMPTZ NOT NULL,
    end_time        TIMESTAMPTZ,
    duration_ns     BIGINT NOT NULL,      -- nanoseconds
    -- Status
    status_code     TEXT NOT NULL DEFAULT 'unset' CHECK (status_code IN (
                        'unset', 'ok', 'error'
                    )),
    has_error       BOOLEAN NOT NULL DEFAULT false,
    -- Shape
    span_count      INTEGER NOT NULL DEFAULT 1,
    service_count   INTEGER NOT NULL DEFAULT 1,
    services        TEXT[] NOT NULL DEFAULT '{}',  -- all services in this trace
    depth           INTEGER NOT NULL DEFAULT 1,    -- max call depth
    -- Sampling
    sampled         BOOLEAN NOT NULL DEFAULT true,
    sampling_priority INTEGER,
    sampling_reason TEXT,                 -- 'head', 'tail_error', 'tail_slow', etc.
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, trace_id)
) PARTITION BY RANGE (start_time);

CREATE INDEX idx_traces_tenant ON traces (tenant_id, start_time);
CREATE INDEX idx_traces_service ON traces (root_service_name, start_time);
CREATE INDEX idx_traces_error ON traces (tenant_id, has_error, start_time)
    WHERE has_error = true;
CREATE INDEX idx_traces_duration ON traces (tenant_id, duration_ns, start_time);
CREATE INDEX idx_traces_services ON traces USING GIN (services);
```

### spans

```sql
CREATE TABLE spans (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    trace_id        TEXT NOT NULL,        -- W3C 128-bit hex
    span_id         TEXT NOT NULL,        -- W3C 64-bit hex
    parent_span_id  TEXT,                 -- null for root span
    -- Identity
    service_name    TEXT NOT NULL,        -- resource: service.name
    operation_name  TEXT NOT NULL,        -- span name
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
    -- Attributes (OTel semantic conventions)
    resource_attributes JSONB NOT NULL DEFAULT '{}',
    -- { "service.name": "...", "service.version": "...",
    --   "deployment.environment": "...", "host.name": "...",
    --   "k8s.pod.name": "..." }
    span_attributes JSONB NOT NULL DEFAULT '{}',
    -- { "http.request.method": "POST", "http.response.status_code": 200,
    --   "url.path": "/api/v1/payments", "db.system": "postgresql",
    --   "db.statement": "SELECT ...", "user.id": "...",
    --   "gen_ai.system": "openai", "gen_ai.request.model": "gpt-4" }
    -- Events (logs attached to span)
    events_json     JSONB NOT NULL DEFAULT '[]',
    -- [{ "name": "exception", "timestamp": "...",
    --    "attributes": { "exception.type": "...", "exception.message": "..." } }]
    -- Links (cross-trace references)
    links_json      JSONB NOT NULL DEFAULT '[]',
    -- [{ "trace_id": "...", "span_id": "...", "attributes": {...} }]
    -- Instrumentation
    instrumentation_library TEXT,
    instrumentation_version TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (start_time);

CREATE INDEX idx_spans_trace ON spans (tenant_id, trace_id);
CREATE INDEX idx_spans_service ON spans (tenant_id, service_name, start_time);
CREATE INDEX idx_spans_operation ON spans (tenant_id, service_name, operation_name, start_time);
CREATE INDEX idx_spans_error ON spans (tenant_id, status_code, start_time)
    WHERE status_code = 'error';
CREATE INDEX idx_spans_duration ON spans (tenant_id, duration_ns, start_time);
CREATE INDEX idx_spans_parent ON spans (tenant_id, trace_id, parent_span_id);
CREATE INDEX idx_spans_attributes ON spans USING GIN (span_attributes);
CREATE INDEX idx_spans_resource ON spans USING GIN (resource_attributes);
```

---

## Sampling & Configuration

### sampling_rules

```sql
CREATE TABLE sampling_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            TEXT NOT NULL,
    rule_type       TEXT NOT NULL CHECK (rule_type IN (
                        'head_probabilistic', 'tail_error', 'tail_slow',
                        'tail_status_code', 'tail_attribute_match',
                        'always_sample', 'never_sample'
                    )),
    priority        INTEGER NOT NULL DEFAULT 100,  -- lower = higher priority
    is_active       BOOLEAN NOT NULL DEFAULT true,
    -- Conditions
    service_name_pattern TEXT,            -- regex or exact match
    operation_pattern TEXT,
    min_duration_ms INTEGER,              -- for tail_slow rules
    attribute_conditions JSONB,
    -- { "http.response.status_code": {"op": ">=", "value": 500} }
    -- { "user.tier": {"op": "eq", "value": "premium"} }
    -- Action
    sampling_rate   NUMERIC(5, 4),       -- 0.0000 to 1.0000 for probabilistic
    -- Metadata
    created_by_id   UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sampling_tenant ON sampling_rules (tenant_id, priority);
CREATE INDEX idx_sampling_active ON sampling_rules (tenant_id, is_active)
    WHERE is_active = true;
```

---

## Alerts & SLOs

### alerts

```sql
CREATE TABLE alerts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            TEXT NOT NULL,
    alert_type      TEXT NOT NULL CHECK (alert_type IN (
                        'latency_threshold', 'error_rate_threshold',
                        'throughput_threshold', 'slo_burn_rate',
                        'anomaly_detection', 'trace_pattern'
                    )),
    status          TEXT NOT NULL DEFAULT 'active' CHECK (status IN (
                        'active', 'muted', 'disabled'
                    )),
    -- Scope
    service_name    TEXT,                 -- null = all services
    operation       TEXT,
    environment     TEXT,
    -- Conditions
    conditions_json JSONB NOT NULL,
    -- Latency: { "metric": "p99", "threshold_ms": 500, "window_minutes": 5 }
    -- Error rate: { "metric": "error_rate", "threshold": 0.05, "window_minutes": 5 }
    -- SLO burn: { "slo_id": "...", "burn_rate_threshold": 10, "window_hours": 1 }
    -- Anomaly: { "sensitivity": "medium", "baseline_hours": 168 }
    -- Notification
    notification_channels JSONB NOT NULL DEFAULT '[]',
    -- [{ "type": "slack", "webhook_url": "..." },
    --  { "type": "pagerduty", "integration_key": "..." },
    --  { "type": "email", "addresses": ["..."] }]
    cooldown_minutes INTEGER NOT NULL DEFAULT 15,
    created_by_id   UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_alerts_tenant ON alerts (tenant_id);
CREATE INDEX idx_alerts_service ON alerts (tenant_id, service_name);
CREATE INDEX idx_alerts_status ON alerts (status) WHERE status = 'active';
```

### alert_incidents

```sql
CREATE TABLE alert_incidents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    alert_id        UUID NOT NULL REFERENCES alerts(id),
    status          TEXT NOT NULL DEFAULT 'firing' CHECK (status IN (
                        'firing', 'resolved', 'acknowledged', 'muted'
                    )),
    triggered_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    resolved_at     TIMESTAMPTZ,
    -- Context
    trigger_value   NUMERIC(12, 4),      -- the value that triggered
    threshold_value NUMERIC(12, 4),      -- the threshold it exceeded
    service_name    TEXT,
    operation       TEXT,
    sample_trace_ids TEXT[] DEFAULT '{}', -- example traces exhibiting the issue
    -- AI root cause
    root_cause_json JSONB,
    -- { "suggestion": "...", "confidence": 0.87,
    --   "correlated_attributes": [{"key": "...", "value": "...", "impact": 0.9}],
    --   "model_id": "..." }
    -- Notification
    notifications_sent JSONB DEFAULT '[]',
    -- [{ "channel": "slack", "sent_at": "...", "status": "delivered" }]
    acknowledged_by_id UUID REFERENCES users(id),
    acknowledged_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_incidents_tenant ON alert_incidents (tenant_id, triggered_at);
CREATE INDEX idx_incidents_alert ON alert_incidents (alert_id);
CREATE INDEX idx_incidents_status ON alert_incidents (status)
    WHERE status IN ('firing', 'acknowledged');
```

### slo_definitions

```sql
CREATE TABLE slo_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            TEXT NOT NULL,
    description     TEXT,
    -- Scope
    service_name    TEXT NOT NULL,
    operation       TEXT,
    environment     TEXT,
    -- Target
    sli_type        TEXT NOT NULL CHECK (sli_type IN (
                        'latency', 'error_rate', 'throughput', 'availability'
                    )),
    target          NUMERIC(7, 4) NOT NULL,  -- e.g., 99.9000 for 99.9%
    -- Latency: percentage of requests under threshold
    latency_threshold_ms INTEGER,
    -- Windows
    window_type     TEXT NOT NULL DEFAULT 'rolling' CHECK (window_type IN (
                        'rolling', 'calendar_month', 'calendar_quarter'
                    )),
    window_days     INTEGER NOT NULL DEFAULT 30,
    -- Current state (updated by projector)
    current_sli     NUMERIC(7, 4),
    error_budget_remaining NUMERIC(7, 4), -- percentage
    burn_rate_1h    NUMERIC(8, 4),
    burn_rate_6h    NUMERIC(8, 4),
    burn_rate_24h   NUMERIC(8, 4),
    -- Status
    status          TEXT NOT NULL DEFAULT 'healthy' CHECK (status IN (
                        'healthy', 'warning', 'breaching', 'exhausted'
                    )),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_by_id   UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_slos_tenant ON slo_definitions (tenant_id);
CREATE INDEX idx_slos_service ON slo_definitions (tenant_id, service_name);
CREATE INDEX idx_slos_status ON slo_definitions (status)
    WHERE status IN ('warning', 'breaching', 'exhausted');
```

---

## AI & Audit

### ai_suggestions

```sql
CREATE TABLE ai_suggestions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    suggestion_type TEXT NOT NULL CHECK (suggestion_type IN (
                        'root_cause', 'anomaly_correlation',
                        'slo_prediction', 'sampling_recommendation',
                        'query_translation', 'span_enrichment',
                        'dependency_anomaly', 'capacity_warning'
                    )),
    status          TEXT NOT NULL DEFAULT 'pending' CHECK (status IN (
                        'pending', 'accepted', 'rejected', 'expired'
                    )),
    -- Context
    service_name    TEXT,
    alert_incident_id UUID REFERENCES alert_incidents(id),
    trace_ids       TEXT[] DEFAULT '{}',
    time_window     TSTZRANGE,
    -- Suggestion
    model_id        TEXT NOT NULL,
    suggestion_json JSONB NOT NULL,
    -- { "root_cause": "Database connection pool exhaustion in user-service",
    --   "evidence": [
    --     { "attribute": "db.connection_pool.active", "correlation": 0.94 },
    --     { "attribute": "http.response.status_code=503", "correlation": 0.87 }
    --   ],
    --   "recommended_action": "Increase pool size or investigate slow queries",
    --   "confidence": 0.89 }
    confidence      NUMERIC(4, 3),
    accepted_by_id  UUID REFERENCES users(id),
    accepted_at     TIMESTAMPTZ,
    feedback        TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_suggestions_tenant ON ai_suggestions (tenant_id);
CREATE INDEX idx_ai_suggestions_type ON ai_suggestions (suggestion_type);
CREATE INDEX idx_ai_suggestions_incident ON ai_suggestions (alert_incident_id)
    WHERE alert_incident_id IS NOT NULL;
CREATE INDEX idx_ai_suggestions_pending ON ai_suggestions (status) WHERE status = 'pending';
```

### audit_log

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID REFERENCES users(id),
    actor_type      TEXT NOT NULL DEFAULT 'user' CHECK (actor_type IN (
                        'user', 'system', 'ai', 'api_key',
                        'collector', 'projector'
                    )),
    action          TEXT NOT NULL,
    entity_type     TEXT NOT NULL,
    entity_id       UUID,
    changes_json    JSONB,
    ip_address      INET,
    api_key_prefix  TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_log_tenant ON audit_log (tenant_id, created_at);
CREATE INDEX idx_audit_log_user ON audit_log (user_id, created_at);
CREATE INDEX idx_audit_log_entity ON audit_log (entity_type, entity_id);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Multi-Tenant | 2 | Tenants with retention/rate-limit config; users with API keys |
| Service Topology | 2 | Auto-discovered services and dependency edges |
| Trace & Span | 2 | Partitioned traces (metadata) and spans (full detail) |
| Sampling | 1 | Configurable head/tail sampling rules |
| Alerts & SLOs | 3 | Alert definitions, incidents with AI root cause, SLO burn rates |
| AI & Audit | 2 | Root-cause suggestions; partitioned audit log |
| **Total** | **12** | |

---

## Key Design Decisions

1. **Traces and spans as separate partitioned tables** — traces hold lightweight metadata (root service, duration, error flag, service list) for fast list filtering. Spans hold full detail with attributes for drill-down. Both are partitioned by `start_time` for time-range queries and retention management.

2. **W3C trace ID format** — `trace_id` is a 128-bit hex string per W3C Trace Context, and `span_id` is 64-bit hex. These are stored as TEXT for readability and compatibility with all propagation formats (W3C, B3, Jaeger).

3. **Span attributes in JSONB** — `resource_attributes` and `span_attributes` use JSONB with GIN indexes, supporting OTel semantic convention keys and arbitrary user attributes. For production scale, a columnar store (ClickHouse) would replace this for high-cardinality queries.

4. **Service auto-discovery** — the `services` table is populated by a projector that scans incoming spans for new `service.name` values. `service_dependencies` are derived from parent-child span relationships across different services.

5. **Tail-based sampling as declarative rules** — `sampling_rules` supports priority-ordered rules with conditions on service, operation, duration, status, and attributes. The sampling engine evaluates rules in priority order, enabling "always sample errors" alongside probabilistic general sampling.

6. **SLO burn rates on the definition** — `slo_definitions` carries rolling burn-rate values (1h, 6h, 24h) updated by a background projector. This avoids recalculating burn rates on every dashboard load.

7. **Alert incidents with AI root cause** — `alert_incidents.root_cause_json` stores the AI model's suggested root cause with correlated attributes and confidence scores, bridging the gap between "something is wrong" and "here's why."

8. **Multi-tenant rate limiting** — `tenants.max_spans_per_second` and `max_traces_per_day` enable per-tenant rate limiting at the ingest layer, critical for SaaS deployments where one tenant's burst shouldn't affect others.

9. **GenAI span support** — `span_attributes` accommodates OTel `gen_ai.*` semantic conventions (system, model, token counts), enabling the AI-workload view without schema changes.

10. **Storage backend flexibility** — `tenants.storage_backend` and `storage_config` support per-tenant storage configuration. Small tenants can use PostgreSQL directly; larger tenants can be routed to ClickHouse or S3/Parquet without schema changes.
