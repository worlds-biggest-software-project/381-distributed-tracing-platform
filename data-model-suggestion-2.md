# Data Model Suggestion 2: Hybrid Relational + JSONB (Wide-Event Model)

> Project: Distributed Tracing Platform · Created: 2026-05-26

## Philosophy

This model follows the Honeycomb-inspired "wide event" approach where each span is a self-contained JSONB-rich row with all its attributes, resource metadata, and events embedded directly. The key insight is that distributed tracing is fundamentally about ad-hoc querying across arbitrary combinations of high-cardinality attributes — and the fewer tables and joins involved, the faster those queries resolve.

The design uses just 6 tables: tenants, services (auto-discovered), spans (the wide-event table), alerts, AI suggestions, and audit log. Traces are not a separate table — they're a virtual concept derived by grouping spans on `trace_id`. Services are materialised from spans for the service map and SLO management. Everything else is embedded.

This model is most effective when backed by a columnar store (ClickHouse) that can efficiently scan and filter across JSONB or MAP columns. The PostgreSQL DDL here captures the logical schema; production deployments would use ClickHouse's `Map(String, String)` type for attributes to get full columnar scan performance.

**Best for:** Teams that prioritise ad-hoc debugging queries, high-cardinality attribute exploration, and fast time-to-value over strict entity separation.

**Trade-offs:**
- (+) Every span is a complete, self-contained document — no joins for full context
- (+) Arbitrary attribute queries without pre-defining indexes
- (+) GIN indexes on attributes support containment queries for filtering
- (+) Simpler schema: 6 tables instead of 12
- (-) No trace-level table means trace-list queries must aggregate across spans
- (-) SLO and sampling state embedded in services/tenants rather than separate entities
- (-) JSONB attribute queries in PostgreSQL are slower than columnar storage for scans
- (-) Service dependency graph must be derived from span analysis, not a pre-built table

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| OpenTelemetry Specification | Span row maps 1:1 to OTel span data model |
| OTLP v1.10.0 | Ingest writes directly to spans table |
| W3C Trace Context | trace_id/span_id columns use W3C hex format |
| OTel Semantic Conventions | All semconv attributes in span_attributes JSONB |
| TraceQL | Query engine reads from spans with attribute-based filtering |
| OAuth 2.0 / OIDC | API keys and tenant auth |

---

## Core Tables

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
    config_json     JSONB NOT NULL DEFAULT '{}',
    -- { "retention_days": 30, "max_spans_per_second": 100000,
    --   "storage_backend": "clickhouse",
    --   "storage_config": { "cluster": "prod", "database": "traces" },
    --   "default_sampling_rate": 0.1,
    --   "tail_sampling_enabled": true,
    --   "genai_tracing_enabled": true }
    sampling_json   JSONB NOT NULL DEFAULT '[]',
    -- [{ "name": "Always sample errors", "type": "tail_error",
    --    "priority": 1, "active": true, "rate": 1.0,
    --    "conditions": { "status_code": "error" } },
    --  { "name": "Slow traces", "type": "tail_slow",
    --    "priority": 2, "active": true, "rate": 1.0,
    --    "conditions": { "min_duration_ms": 5000 } },
    --  { "name": "Default probabilistic", "type": "head_probabilistic",
    --    "priority": 100, "active": true, "rate": 0.1 }]
    users_json      JSONB NOT NULL DEFAULT '[]',
    -- [{ "user_id": "...", "email": "...", "name": "...",
    --    "role": "admin", "api_key_prefix": "sk_prod_",
    --    "scopes": ["traces:write", "traces:read", "alerts:manage"],
    --    "is_active": true }]
    integrations_json JSONB NOT NULL DEFAULT '{}',
    -- { "slack_webhook": "...", "pagerduty_key": "...",
    --   "email_recipients": ["..."],
    --   "terraform_api_key_prefix": "tf_..." }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### services

```sql
CREATE TABLE services (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    service_name    TEXT NOT NULL,
    deployment_environment TEXT,
    first_seen_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_seen_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    topology_json   JSONB NOT NULL DEFAULT '{}',
    -- { "operations": ["GET /api/users", "POST /api/payments", ...],
    --   "dependencies": [
    --     { "target": "postgres-db", "operation": "SELECT", "call_rate": 150.2,
    --       "error_rate": 0.001, "p99_ms": 12.5 },
    --     { "target": "redis-cache", "operation": "GET", "call_rate": 500.0,
    --       "error_rate": 0.0, "p99_ms": 1.2 }
    --   ],
    --   "depended_on_by": [
    --     { "source": "api-gateway", "operation": "POST /api/payments" }
    --   ] }
    metrics_json    JSONB NOT NULL DEFAULT '{}',
    -- { "spans_per_second": 245.5, "error_rate": 0.012,
    --   "p50_ms": 15.3, "p95_ms": 85.2, "p99_ms": 245.8,
    --   "throughput_rpm": 14730, "window": "5m" }
    slos_json       JSONB NOT NULL DEFAULT '[]',
    -- [{ "slo_id": "...", "name": "Payments Latency",
    --    "type": "latency", "target": 99.9,
    --    "latency_threshold_ms": 500, "window_days": 30,
    --    "current_sli": 99.92, "error_budget_remaining": 72.3,
    --    "burn_rate_1h": 2.1, "burn_rate_6h": 1.5,
    --    "status": "healthy" }]
    resource_attributes JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, service_name, deployment_environment)
);

CREATE INDEX idx_services_tenant ON services (tenant_id);
CREATE INDEX idx_services_name ON services (service_name);
CREATE INDEX idx_services_env ON services (tenant_id, deployment_environment);
CREATE INDEX idx_services_topology ON services USING GIN (topology_json);
CREATE INDEX idx_services_slos ON services USING GIN (slos_json);
```

### spans

```sql
CREATE TABLE spans (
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
    -- Trace-level flags (denormalized for fast filtering)
    is_root         BOOLEAN NOT NULL DEFAULT false,
    has_error       BOOLEAN NOT NULL DEFAULT false,
    -- Wide-event attributes (the core of the model)
    resource_attributes JSONB NOT NULL DEFAULT '{}',
    span_attributes JSONB NOT NULL DEFAULT '{}',
    -- Everything Honeycomb calls "wide events":
    -- { "http.request.method": "POST",
    --   "http.response.status_code": 200,
    --   "url.path": "/api/v1/payments",
    --   "db.system": "postgresql",
    --   "db.statement": "SELECT ...",
    --   "user.id": "u_123",
    --   "user.tier": "premium",
    --   "feature_flag.payment_v2": true,
    --   "gen_ai.system": "openai",
    --   "gen_ai.request.model": "gpt-4o",
    --   "gen_ai.usage.input_tokens": 150,
    --   "gen_ai.usage.output_tokens": 89,
    --   "custom.order_value_cents": 9999 }
    -- Events and links embedded
    events_json     JSONB NOT NULL DEFAULT '[]',
    links_json      JSONB NOT NULL DEFAULT '[]',
    -- Instrumentation
    instrumentation_library TEXT,
    -- Sampling
    sampling_priority INTEGER,
    sampling_reason TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (start_time);

CREATE INDEX idx_spans_trace ON spans (tenant_id, trace_id);
CREATE INDEX idx_spans_service ON spans (tenant_id, service_name, start_time);
CREATE INDEX idx_spans_operation ON spans (tenant_id, service_name, operation_name, start_time);
CREATE INDEX idx_spans_error ON spans (tenant_id, start_time) WHERE status_code = 'error';
CREATE INDEX idx_spans_root ON spans (tenant_id, start_time) WHERE is_root = true;
CREATE INDEX idx_spans_duration ON spans (tenant_id, duration_ns, start_time);
CREATE INDEX idx_spans_attributes ON spans USING GIN (span_attributes);
CREATE INDEX idx_spans_resource ON spans USING GIN (resource_attributes);
```

---

## Alerts, AI & Audit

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
    scope_json      JSONB NOT NULL DEFAULT '{}',
    -- { "service_name": "payment-api", "operation": "POST /charge",
    --   "environment": "production" }
    conditions_json JSONB NOT NULL,
    notification_json JSONB NOT NULL DEFAULT '[]',
    cooldown_minutes INTEGER NOT NULL DEFAULT 15,
    -- Incidents embedded as array
    incidents_json  JSONB NOT NULL DEFAULT '[]',
    -- [{ "incident_id": "...", "status": "firing",
    --    "triggered_at": "...", "trigger_value": 523.4,
    --    "threshold_value": 500.0,
    --    "sample_trace_ids": ["..."],
    --    "root_cause": { "suggestion": "...", "confidence": 0.87 },
    --    "notifications_sent": [...],
    --    "resolved_at": null }]
    created_by      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_alerts_tenant ON alerts (tenant_id);
CREATE INDEX idx_alerts_status ON alerts (status) WHERE status = 'active';
CREATE INDEX idx_alerts_incidents ON alerts USING GIN (incidents_json);
```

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
    context_json    JSONB NOT NULL,
    -- { "service_name": "...", "trace_ids": [...],
    --   "time_window": { "start": "...", "end": "..." },
    --   "alert_id": "..." }
    suggestion_json JSONB NOT NULL,
    confidence      NUMERIC(4, 3),
    model_id        TEXT NOT NULL,
    accepted_by     TEXT,
    accepted_at     TIMESTAMPTZ,
    feedback        TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_suggestions_tenant ON ai_suggestions (tenant_id);
CREATE INDEX idx_ai_suggestions_type ON ai_suggestions (suggestion_type);
CREATE INDEX idx_ai_suggestions_pending ON ai_suggestions (status) WHERE status = 'pending';
```

### audit_log

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID,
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

## Example Queries

### High-cardinality attribute exploration (BubbleUp-style)

```sql
SELECT span_attributes->>'http.response.status_code' AS status,
       span_attributes->>'url.path' AS path,
       span_attributes->>'user.tier' AS tier,
       count(*) AS span_count,
       percentile_cont(0.99) WITHIN GROUP (ORDER BY duration_ns) / 1e6 AS p99_ms,
       avg(CASE WHEN status_code = 'error' THEN 1.0 ELSE 0.0 END) AS error_rate
FROM spans
WHERE tenant_id = $1
  AND service_name = 'payment-api'
  AND start_time BETWEEN $2 AND $3
GROUP BY status, path, tier
HAVING count(*) > 10
ORDER BY p99_ms DESC
LIMIT 20;
```

### Trace reconstruction from wide events

```sql
SELECT span_id, parent_span_id, service_name, operation_name,
       span_kind, duration_ns / 1e6 AS duration_ms,
       status_code, span_attributes
FROM spans
WHERE tenant_id = $1
  AND trace_id = $2
ORDER BY start_time;
```

### Natural-language query translation target: "slow payment traces from premium users"

```sql
SELECT DISTINCT trace_id,
       max(duration_ns) FILTER (WHERE is_root) / 1e6 AS root_duration_ms,
       bool_or(status_code = 'error') AS has_error
FROM spans
WHERE tenant_id = $1
  AND service_name = 'payment-api'
  AND span_attributes @> '{"user.tier": "premium"}'
  AND duration_ns > 500000000  -- > 500ms
  AND start_time > now() - interval '24 hours'
GROUP BY trace_id
ORDER BY root_duration_ms DESC
LIMIT 50;
```

### SLO compliance check from spans

```sql
SELECT count(*) AS total_requests,
       count(*) FILTER (WHERE duration_ns <= 500000000) AS good_requests,
       100.0 * count(*) FILTER (WHERE duration_ns <= 500000000) / count(*) AS sli_pct
FROM spans
WHERE tenant_id = $1
  AND service_name = 'payment-api'
  AND is_root = true
  AND start_time > now() - interval '30 days';
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenant | 1 | Config, users, sampling rules, integrations all in JSONB |
| Services | 1 | Auto-discovered with topology, metrics, SLOs in JSONB |
| Spans | 1 | Wide-event table: the core of the platform (partitioned) |
| Alerts | 1 | Definitions with incidents embedded |
| AI & Audit | 2 | Suggestions and partitioned audit log |
| **Total** | **6** | |

---

## Key Design Decisions

1. **Spans as wide events** — every span carries its full context (resource attributes, span attributes, events, links) in a single row. This is the Honeycomb model: no joins, no lookups, just filter and aggregate on any attribute combination.

2. **No traces table** — traces are a virtual concept derived by grouping spans on `trace_id`. The `is_root` flag on spans enables root-span queries without a separate table. This avoids dual-write complexity and keeps the ingest path simple: one row per span.

3. **SLOs embedded on services** — `services.slos_json` keeps SLO definitions and burn-rate state alongside the service they measure. This makes the service detail view a single SELECT and avoids a separate SLO-to-service join.

4. **Sampling rules on tenants** — `tenants.sampling_json` stores the ordered rule set. The sampling engine reads this once on startup and caches it, reloading on config change. Simple and cacheable.

5. **Service topology derived from spans** — `services.topology_json` stores dependencies discovered by analysing parent-child span relationships. A background projector updates this periodically from the spans table.

6. **Alert incidents embedded** — `alerts.incidents_json` keeps the incident history within the alert definition. For platforms with high alert volume, this could be extracted to a separate table, but for typical deployments (dozens of alerts, not thousands), embedding keeps queries simple.

7. **GIN indexes on attributes** — `span_attributes` and `resource_attributes` use GIN indexes for containment queries (`@>`). This supports the "find all spans where user.tier = premium" pattern without pre-indexing. For production columnar storage, these become native Map columns.

8. **Duration in nanoseconds** — `duration_ns` as BIGINT provides sub-microsecond precision for latency analysis. Percentile calculations use PostgreSQL's `percentile_cont` aggregate function.
