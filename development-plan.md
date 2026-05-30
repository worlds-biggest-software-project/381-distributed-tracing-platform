# Distributed Tracing Platform — Phased Development Plan

> Project: 381-distributed-tracing-platform · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the three `data-model-suggestion-*.md` files. The data layer follows **data-model-suggestion-1** (entity-centric relational control plane) for the PostgreSQL control plane, paired with a **ClickHouse columnar span store** for production-scale telemetry — the consensus architecture across all three data-model proposals and the 2026 industry direction documented in `standards.md` (ClickStack reference architecture).

---

## Product Summary

An OpenTelemetry-native distributed tracing platform that ingests OTLP traces, stores them cost-efficiently in a columnar/object-storage backend, and gives engineers a waterfall trace viewer, service dependency map, TraceQL-compatible query, threshold/SLO alerting, and AI-augmented root-cause suggestions — self-hostable, multi-tenant, and free of vendor lock-in.

- **Primary users:** platform engineers, SREs, engineering leaders running microservice estates.
- **Differentiators:** open AI-native debugging (root cause, NL query, predictive SLO burn), object-storage economics with commercial-grade UX, business-rule-aware tail sampling, true multi-tenant isolation.
- **Deployment model:** self-hosted (Docker Compose for dev/small, Kubernetes Operator for production) and an optional managed/SaaS variant. Standards-compliant OTLP ingest means existing OTel SDKs and Collectors work unchanged.
- **Integration surface:** OTLP (gRPC 4317 / HTTP 4318), Jaeger & Zipkin ingest formats, Slack/PagerDuty/email alert channels, Loki/Elasticsearch/CloudWatch log linking by trace ID, OAuth2/OIDC SSO, LLM providers for AI features.
- **Standards implemented:** OpenTelemetry Spec + OTLP v1.10.0, W3C Trace Context (+ B3 extraction), OTel Semantic Conventions (incl. `gen_ai.*`), TraceQL semantics, OpenAPI 3.1, RFC 7807 errors, RFC 6749/7519 + OIDC auth, OpenMetrics 1.0 self-metrics, OWASP API Security Top 10.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | **Go** (ingest, query, projector, collector-compat services) | OTLP/OTel ecosystem is Go-native (the Collector, Jaeger v2, Tempo are all Go). Best protobuf/gRPC support, low-allocation hot paths for span ingest at high throughput, single static binaries for self-hosting. |
| Secondary language | **Python** (AI service only) | Root-cause/anomaly/NL-query features need the LLM + data-science ecosystem (LiteLLM, scikit-learn, pandas). Isolated as a separate service so the data plane stays in Go. |
| Frontend | **TypeScript + React (Vite) + TanStack Query + Tailwind + shadcn/ui** | Rich interactive waterfall viewer, service-map canvas, and query UI need an SPA. shadcn gives commercial-grade UX cheaply (closes the "Jaeger UI is unpolished" gap). |
| Ingest protocol | **OTLP via `go.opentelemetry.io/proto/otlp`** over gRPC (4317) and HTTP (4318) | Mandated by standards.md for compliance; reuse the official protobuf definitions rather than hand-rolling. |
| Span storage (production) | **ClickHouse** | standards.md: 5–10x compression vs row stores, efficient aggregation over billions of spans, ClickStack is the reference architecture. `Map(String,String)` columns preserve high-cardinality query ability (Honeycomb's advantage). |
| Span storage (dev/small) | **PostgreSQL 16 (partitioned `spans`/`traces`)** | Zero-extra-ops reference deployment; matches data-model-suggestion-1 DDL. Same storage interface as ClickHouse so deployments swap backends via config. |
| Cold/archive storage | **Object storage (S3/GCS/Azure Blob) as Parquet** | Tiered retention for cost control; object-storage-first model proven by Tempo. |
| Control plane DB | **PostgreSQL 16** | Tenants, users, services, dependencies, sampling rules, alerts, SLOs, AI suggestions, audit log need FK integrity and transactions (data-model-suggestion-1). |
| Cache / queue / coordination | **Redis (Streams + KV)** | Tail-sampling decision buffer, rate-limit counters, alert-evaluation work queue, session cache. |
| API framework (Go) | **`chi` router + `grpc-go`** | Thin, idiomatic; REST query/management API documented as OpenAPI 3.1, plus a gRPC query API mirroring Jaeger's `query.proto`. |
| API framework (Python AI) | **FastAPI** | Auto OpenAPI 3.1, Pydantic validation, async for LLM calls. |
| LLM access | **LiteLLM** (provider-agnostic) | Avoids lock-in; routes to OpenAI/Anthropic/local models. Matches the "no trade-secret algorithms" positioning. |
| Auth | **OIDC (coreos/go-oidc) + JWT (golang-jwt) + hashed API keys** | RFC 6749/7519 + OIDC from standards.md; API keys for SDK/service-account ingest. |
| Migrations | **golang-migrate** (Postgres) + ClickHouse SQL migrations | Versioned, reversible control-plane schema. |
| Containerisation | **Docker + docker-compose (dev)**, **Helm chart + Kubernetes Operator (prod)** | README deployment modes. Operator built with Kubebuilder. |
| Testing (Go) | **`testing` + `testify` + `dockertest`/testcontainers-go** | Standard; testcontainers for real Postgres/ClickHouse/Redis integration tests. |
| Testing (Python) | **pytest + pytest-asyncio + respx** | Mock LLM/HTTP calls. |
| Testing (frontend) | **Vitest + React Testing Library + Playwright** | Unit + e2e of the trace viewer. |
| Lint/format | **golangci-lint + gofumpt**; **ruff + mypy**; **eslint + prettier** | Per-ecosystem standard quality gates. |
| Package managers | **Go modules**, **uv (Python)**, **pnpm (frontend)** | Reproducible, fast. |
| Self-metrics | **prometheus/client_golang** exposing OpenMetrics 1.0 | standards.md: internal services expose `/metrics`. |
| Query language | **TraceQL subset** (parser → AST → backend query) | standards.md + features.md "Should-have"; PromQL/LogQL-style traces query. |

### Project Structure

```
distributed-tracing-platform/
├── go.work                          # Go workspace tying the services together
├── docker-compose.yml               # dev: postgres, clickhouse, redis, all services, UI
├── Makefile
├── README.md
├── api/
│   ├── openapi/openapi.yaml          # OpenAPI 3.1 spec (query + management API)
│   └── proto/                        # OTLP vendored + query.proto (gRPC query API)
├── services/
│   ├── ingest/                       # OTLP receiver, sampling, write to storage
│   │   ├── cmd/ingest/main.go
│   │   └── internal/{otlp,sampling,ratelimit,writer}/
│   ├── query/                        # REST + gRPC query API, TraceQL engine
│   │   ├── cmd/query/main.go
│   │   └── internal/{rest,grpc,traceql,handlers}/
│   ├── projector/                    # service map, metrics, SLO burn, dependency edges
│   │   ├── cmd/projector/main.go
│   │   └── internal/{topology,metrics,slo}/
│   ├── alerting/                     # alert evaluation + notification dispatch
│   │   ├── cmd/alerting/main.go
│   │   └── internal/{evaluator,channels}/
│   └── ai/                           # Python FastAPI: root cause, NL query, anomaly
│       ├── pyproject.toml
│       └── src/ai_service/{rootcause,nlquery,anomaly,llm}/
├── pkg/                              # shared Go libraries
│   ├── model/                        # core domain types (Span, Trace, Service...)
│   ├── storage/                      # SpanStore + ControlStore interfaces + impls
│   │   ├── postgres/
│   │   ├── clickhouse/
│   │   └── objectstore/
│   ├── otelconv/                     # OTLP proto → domain model conversion
│   ├── propagation/                  # W3C Trace Context + B3 extraction
│   ├── authz/                        # OIDC/JWT/API-key middleware, scopes, tenant guard
│   ├── tenancy/                      # tenant resolution + rate limiting
│   ├── problem/                      # RFC 7807 error responses
│   └── telemetry/                    # self-instrumentation + OpenMetrics
├── migrations/
│   ├── postgres/                     # golang-migrate files
│   └── clickhouse/
├── web/                             # React SPA
│   ├── package.json
│   └── src/{components,pages,api,traceql}/
├── deploy/
│   ├── helm/
│   └── operator/                    # Kubebuilder operator
└── test/
    ├── fixtures/                    # sample OTLP payloads, traces, SARIF-style golden files
    └── e2e/
```

The structure is grouped by concern (service + shared `pkg/`) so every phase adds files without restructuring.

---

## Phase 1: Foundation — Domain Model, Storage Interfaces, Project Skeleton

### Purpose
Establish the shared domain model, the storage abstraction that lets the platform swap Postgres/ClickHouse/object-store backends, the control-plane database schema, configuration loading, and the self-instrumentation/metrics baseline. Everything else builds on these abstractions, so getting the interfaces right here avoids rework later.

### Tasks

#### 1.1 — Core domain model

**What**: Define the canonical Go types for spans, traces, services, and supporting enums, independent of any wire format or storage.

**Design**:
```go
// pkg/model/span.go
type SpanKind string
const (
    SpanKindInternal SpanKind = "internal"
    SpanKindServer   SpanKind = "server"
    SpanKindClient   SpanKind = "client"
    SpanKindProducer SpanKind = "producer"
    SpanKindConsumer SpanKind = "consumer"
)

type StatusCode string
const (
    StatusUnset StatusCode = "unset"
    StatusOK    StatusCode = "ok"
    StatusError StatusCode = "error"
)

type Span struct {
    TenantID       string            `json:"tenant_id"`
    TraceID        string            `json:"trace_id"`     // 32-char lowercase hex (W3C 128-bit)
    SpanID         string            `json:"span_id"`      // 16-char lowercase hex (W3C 64-bit)
    ParentSpanID   string            `json:"parent_span_id,omitempty"`
    ServiceName    string            `json:"service_name"`
    OperationName  string            `json:"operation_name"`
    Kind           SpanKind          `json:"kind"`
    StartTime      time.Time         `json:"start_time"`
    EndTime        time.Time         `json:"end_time"`
    DurationNS     int64             `json:"duration_ns"`
    StatusCode     StatusCode        `json:"status_code"`
    StatusMessage  string            `json:"status_message,omitempty"`
    ResourceAttrs  map[string]any    `json:"resource_attributes"`
    SpanAttrs      map[string]any    `json:"span_attributes"`
    Events         []SpanEvent       `json:"events"`
    Links          []SpanLink        `json:"links"`
    InstrLibrary   string            `json:"instrumentation_library,omitempty"`
    InstrVersion   string            `json:"instrumentation_version,omitempty"`
}

type SpanEvent struct {
    Name       string         `json:"name"`
    Timestamp  time.Time      `json:"timestamp"`
    Attributes map[string]any `json:"attributes"`
}
type SpanLink struct {
    TraceID    string         `json:"trace_id"`
    SpanID     string         `json:"span_id"`
    Attributes map[string]any `json:"attributes"`
}

// Trace is the lightweight metadata summary derived from a span set.
type Trace struct {
    TenantID        string
    TraceID         string
    RootServiceName string
    RootOperation   string
    RootSpanID      string
    StartTime       time.Time
    EndTime         time.Time
    DurationNS      int64
    StatusCode      StatusCode
    HasError        bool
    SpanCount       int
    ServiceCount    int
    Services        []string
    Depth           int
    Sampled         bool
    SamplingReason  string
}
```
- Provide `func (s Span) Validate() error` enforcing: trace ID is 32 hex chars, span ID 16 hex chars, `EndTime >= StartTime`, non-empty `ServiceName`/`OperationName`.
- Provide `func BuildTrace(spans []Span) Trace` that computes root span (the one with empty/absent parent present among the set), service set, depth (longest parent chain), error flag, and duration.

**Testing**:
- `Unit: Span.Validate with 32-hex trace + 16-hex span → nil`.
- `Unit: Span.Validate with 30-char trace ID → error mentioning "trace_id"`.
- `Unit: Span.Validate with EndTime < StartTime → error`.
- `Unit: BuildTrace over 5 spans across 2 services → ServiceCount=2, Depth correct, HasError=true when any span errors`.
- `Unit: BuildTrace with no parentless span → picks earliest-start span as root` (orphan-trace edge case).

#### 1.2 — Storage interfaces

**What**: Define `SpanStore`, `TraceStore`, and `ControlStore` interfaces so ingest/query depend on abstractions, not concrete DBs.

**Design**:
```go
// pkg/storage/store.go
type SpanStore interface {
    WriteSpans(ctx context.Context, spans []model.Span) error
    GetTrace(ctx context.Context, tenantID, traceID string) ([]model.Span, error)
    SearchTraces(ctx context.Context, q TraceQuery) ([]model.Trace, error)
    // backend-side aggregation for service/dependency metrics
    AggregateSpans(ctx context.Context, a AggregateQuery) ([]AggregateRow, error)
}

type TraceQuery struct {
    TenantID    string
    ServiceName string
    Operation   string
    MinDuration time.Duration
    MaxDuration time.Duration
    HasError    *bool
    AttrFilters []AttrFilter   // produced by TraceQL compiler in Phase 6
    Start, End  time.Time
    Limit       int
}
type AttrFilter struct { Key, Op string; Value any } // Op ∈ {eq,neq,gt,gte,lt,lte,regex,exists}

type ControlStore interface {
    Tenants() TenantRepo
    Users() UserRepo
    Services() ServiceRepo
    Dependencies() DependencyRepo
    SamplingRules() SamplingRuleRepo
    Alerts() AlertRepo
    Incidents() IncidentRepo
    SLOs() SLORepo
    AISuggestions() AISuggestionRepo
    Audit() AuditRepo
    WithTx(ctx context.Context, fn func(ControlStore) error) error
}
```
- Each repo is a CRUD interface scoped by `tenantID` on every method (enforces tenant isolation at the data layer — OWASP API3 broken object-level authorisation).
- Config selects backend: `STORAGE_SPAN_BACKEND ∈ {postgres, clickhouse}`, `STORAGE_ARCHIVE_BACKEND ∈ {none, s3, gcs, azure}`.

**Testing**:
- `Unit: compile-time assertion that *postgres.SpanStore and *clickhouse.SpanStore satisfy SpanStore` (via `var _ SpanStore = ...`).
- Conformance test suite `storagetest.RunSpanStoreSuite(t, factory)` reused by every backend implementation (filled in Phases 2–3).

#### 1.3 — Control-plane schema & migrations

**What**: Implement the PostgreSQL control-plane DDL from data-model-suggestion-1 as golang-migrate files, plus the partitioned `traces`/`spans` tables for the Postgres span backend.

**Design**:
- Migrate the 12 tables exactly as specified in `data-model-suggestion-1.md`: `tenants`, `users`, `services`, `service_dependencies`, `traces` (partitioned by `start_time`), `spans` (partitioned by `start_time`), `sampling_rules`, `alerts`, `alert_incidents`, `slo_definitions`, `ai_suggestions`, `audit_log` (partitioned by `created_at`), with all listed indexes (including GIN on JSONB attributes).
- Add a `pg_partman`-style monthly partition creator job, or a simple `EnsurePartitions(ctx, from, to)` helper that creates daily partitions for `spans`/`traces`.
- Migration `0001_init.up.sql` / `.down.sql` etc.

**Testing**:
- `Integration (testcontainers Postgres): apply all up migrations → 12 tables exist with expected indexes (query pg_indexes)`.
- `Integration: apply up then down → clean schema (no leftover tables)`.
- `Unit: EnsurePartitions(today..today+7) → 7 daily partitions created on spans`.

#### 1.4 — Config, logging, self-metrics skeleton

**What**: Shared config loader, structured logging, and an OpenMetrics `/metrics` endpoint mounted into each service.

**Design**:
```go
// pkg/config — viper/env-based, 12-factor
type Config struct {
    Postgres   PostgresConfig
    ClickHouse ClickHouseConfig
    Redis      RedisConfig
    OTLP       OTLPConfig   // GRPCAddr ":4317", HTTPAddr ":4318"
    Auth       AuthConfig   // OIDC issuer, JWKS URL, JWT signing key
    AI         AIConfig     // base URL of Python AI service
    LogLevel   string       // default "info"
}
```
- `pkg/telemetry`: registers Prometheus collectors (`spans_ingested_total`, `ingest_errors_total`, `query_duration_seconds`, `sampling_decisions_total{decision}`) and serves OpenMetrics 1.0 on `:9090/metrics`.
- `pkg/problem`: RFC 7807 `ProblemDetails{Type,Title,Status,Detail,Instance}` + `Write(w, status, detail)` helper used by all REST handlers.

**Testing**:
- `Unit: config loads from env with defaults → OTLP.GRPCAddr == ":4317"`.
- `Unit: problem.Write(w, 400, "bad x") → response content-type application/problem+json, body has status:400`.
- `Unit: metrics endpoint returns OpenMetrics text exposition with registered counters`.

---

## Phase 2: OTLP Ingest Pipeline (Postgres backend)

### Purpose
Make the platform able to receive real telemetry. Implement the OTLP gRPC + HTTP receivers, convert OTLP protobuf into the domain model (with semantic-convention awareness), and persist to the Postgres span backend. After this phase, any OpenTelemetry SDK or Collector can point at the platform and traces land in storage — the minimum viable spine of the product.

### Tasks

#### 2.1 — OTLP receivers (gRPC 4317 + HTTP 4318)

**What**: Implement `TraceService/Export` over gRPC and the `/v1/traces` HTTP endpoint accepting protobuf and JSON OTLP, per OTLP v1.10.0.

**Design**:
- gRPC: implement `collectortrace.TraceServiceServer` from vendored `opentelemetry-proto`.
- HTTP: `POST /v1/traces`, content-types `application/x-protobuf` and `application/json`; respond `200` with `ExportTraceServiceResponse`, partial-success field populated on partial rejects.
- Auth: extract API key from `Authorization: Bearer` or `X-Api-Key`; resolve tenant via `users.api_key_prefix` + hash compare (Phase 4 wires full authz; here a stub validates key → tenant_id).
- Pipeline: `receive → authz/tenant resolve → convert → sample (Phase 5; pass-through now) → write`.

**Testing**:
- `Integration (mocked store): gRPC Export with 1 ResourceSpans (3 spans) → store.WriteSpans called with 3 converted spans, response OK`.
- `Integration: HTTP POST /v1/traces protobuf body → 200, spans written`.
- `Integration: HTTP POST /v1/traces JSON body → 200, spans written`.
- `Integration: missing/invalid API key → 401 RFC7807 problem, store not called`.
- `Integration: malformed protobuf → 400, partial_success rejected_spans set`.

#### 2.2 — OTLP → domain conversion (`pkg/otelconv`)

**What**: Convert OTLP `ResourceSpans/ScopeSpans/Span` into `[]model.Span`, flattening resource attributes onto each span and normalising IDs and timestamps.

**Design**:
- `func FromOTLP(req *tracepb.ExportTraceServiceRequest, tenantID string) ([]model.Span, []RejectedSpan)`.
- Hex-encode trace/span IDs to lowercase; map OTLP `SpanKind`/`StatusCode` enums to domain enums; convert `KeyValue` attribute list to `map[string]any` (string/int/double/bool/bytes/array).
- Pull `service.name`, `service.version`, `deployment.environment` from resource attributes; reject spans with no `service.name` (semantic-conventions compliance).
- Recognise and preserve `gen_ai.*` attributes unchanged for the AI-workload view (Phase 9).

**Testing**:
- `Unit: FromOTLP with golden fixture (test/fixtures/otlp_payment_trace.pb) → expected []Span (compare to golden JSON)`.
- `Unit: span with no service.name → RejectedSpan with reason "missing service.name"`.
- `Unit: nanosecond start/end → DurationNS computed correctly`.
- `Unit: gen_ai.request.model attribute preserved verbatim in SpanAttrs`.
- `Unit: array-valued attribute (http.request.header.x) → []any preserved`.

#### 2.3 — Postgres span writer + conformance suite

**What**: Implement `postgres.SpanStore` (`WriteSpans`, `GetTrace`, `SearchTraces`) and run the shared conformance suite.

**Design**:
- `WriteSpans`: batch insert into `spans`; upsert `traces` row (recompute summary via `BuildTrace` grouped by trace_id within the batch, merging with existing row). Ensure target partition exists.
- `GetTrace`: `SELECT * FROM spans WHERE tenant_id=$1 AND trace_id=$2 ORDER BY start_time`.
- `SearchTraces`: filter `traces` on tenant/service/duration/error/time, paginate by `start_time DESC`.

**Testing**:
- `Integration (testcontainers): WriteSpans(5 spans across 2 traces) → GetTrace returns the 3 spans of trace A in start order`.
- `Integration: SearchTraces with HasError=true → only error traces returned`.
- `Integration: SearchTraces with MinDuration=200ms → filters correctly`.
- `Integration: tenant A cannot GetTrace of tenant B's trace ID → empty result`.
- `storagetest.RunSpanStoreSuite passes for postgres backend`.

---

## Phase 3: ClickHouse Span Backend + Object-Storage Archive

### Purpose
Add the production-scale storage path. ClickHouse delivers the columnar compression and high-cardinality scan performance needed at billions of spans; object-storage archival enables cheap long-term retention. Because Phase 1 defined the `SpanStore` interface, this phase is purely additive — deployments choose a backend by config.

### Tasks

#### 3.1 — ClickHouse span store

**What**: Implement `clickhouse.SpanStore` against a `spans` table using `Map(String,String)` attribute columns and a `MergeTree` engine partitioned by day.

**Design**:
- ClickHouse DDL: `spans` with `ORDER BY (tenant_id, service_name, start_time)`, `PARTITION BY toYYYYMMDD(start_time)`, attributes as `Map(String, String)` (+ typed shadow columns for hot keys: `http_status_code`, `duration_ns`).
- Materialised view `traces_mv` maintaining a `traces` summary table (`AggregatingMergeTree`) for fast trace-list search.
- `SearchTraces`/`AggregateSpans` push filters/aggregations down to ClickHouse SQL (RED metrics, percentiles via `quantile()`).
- TTL clause moves partitions older than `retention_days` to the archive tier hook.

**Testing**:
- `Integration (testcontainers ClickHouse): same storagetest.RunSpanStoreSuite passes`.
- `Integration: AggregateSpans p95 latency per service → matches hand-computed value on fixture`.
- `Integration: attribute Map filter (http.response.status_code='500') → returns only matching spans`.

#### 3.2 — Object-storage archive (Parquet)

**What**: Implement `objectstore` writer that exports aged partitions to S3/GCS/Azure as Parquet, and a read-through for archived traces.

**Design**:
- `ArchiveStore` interface: `ArchivePartition(ctx, tenantID, day)`, `ReadArchivedTrace(ctx, tenantID, traceID, day)`.
- Parquet schema mirrors `model.Span`; path layout `s3://bucket/{prefix}/tenant={id}/date={yyyy-mm-dd}/part-*.parquet` (matches `tenants.storage_config`).
- Use `gocloud.dev/blob` for provider-neutral access (S3/GCS/Azure via one API).

**Testing**:
- `Integration (testcontainers MinIO): ArchivePartition writes Parquet; ReadArchivedTrace reconstructs spans equal to originals`.
- `Unit: path layout for tenant+date → expected key`.
- `Integration: query falls back to archive when trace not in hot store`.

---

## Phase 4: Multi-Tenancy, AuthN/AuthZ, Rate Limiting

### Purpose
Turn the single-tenant spine into a secure multi-tenant platform. Implements OIDC/JWT user auth, hashed API keys for ingest, per-method tenant scoping, scope-based authorisation, and per-tenant rate limiting — directly addressing the underserved "multi-tenant trace isolation" opportunity and the OWASP API Security Top 10.

### Tasks

#### 4.1 — Authentication (OIDC + JWT + API keys)

**What**: Middleware that authenticates UI users via OIDC/JWT and SDK clients via API keys, producing a `Principal{TenantID, UserID, Role, Scopes}`.

**Design**:
```go
// pkg/authz
type Principal struct {
    TenantID string; UserID string; Role string; Scopes []string; IsServiceAccount bool
}
```
- OIDC: validate bearer JWT against issuer JWKS (`go-oidc`), map `sub`/`email` → user, derive tenant from `users.tenant_id`.
- API keys: format `dtp_{prefix8}_{secret}`; look up by `api_key_prefix`, constant-time compare bcrypt/argon2 hash; never log full key.
- Endpoint `POST /v1/api-keys` (scoped `keys:manage`) issues a key, returns plaintext once, stores hash + prefix + scopes.

**Testing**:
- `Unit: valid JWT (mock JWKS) → Principal with correct tenant/scopes`.
- `Unit: expired JWT → 401`.
- `Unit: API key correct secret → Principal; wrong secret → 401; timing constant (no early return)`.
- `Integration: create API key → returned key authenticates ingest; revoked key → 401`.

#### 4.2 — Authorisation (scopes + tenant guard)

**What**: Enforce required scope per endpoint and guarantee every data access is tenant-scoped.

**Design**:
- `RequireScope("traces:read")` chi middleware → 403 RFC7807 if missing.
- Scopes: `traces:write`, `traces:read`, `services:read`, `alerts:manage`, `slos:manage`, `keys:manage`, `tenant:admin`.
- Tenant guard: handlers obtain `tenantID` only from `Principal`, never from request body/path (prevents OWASP API1 BOLA). Lint check / code review rule documented.

**Testing**:
- `Unit: viewer role calling alerts:manage endpoint → 403`.
- `Integration: user of tenant A requests GET /v1/traces?... → only tenant A traces, even if X-Tenant header spoofs B`.

#### 4.3 — Per-tenant rate limiting

**What**: Enforce `tenants.max_spans_per_second` and `max_traces_per_day` at the ingest layer using Redis token buckets.

**Design**:
- Redis Lua token-bucket keyed `rl:{tenant}:sps` (refilled at `max_spans_per_second`) and a daily counter `rl:{tenant}:traces:{yyyymmdd}`.
- Over-limit → reject batch with `429`, `Retry-After`, RFC7807 body; increment `ingest_rate_limited_total{tenant}` metric.
- `null` limit = unlimited (self-hosted default).

**Testing**:
- `Integration (testcontainers Redis): exceed sps limit → 429 once bucket drained, recovers after refill`.
- `Unit: null limit → never rate-limited`.
- `Integration: one tenant's burst does not affect another tenant's bucket`.

---

## Phase 5: Tail-Based Sampling Engine

### Purpose
Control storage cost without losing the traces that matter. Implements business-rule-aware tail sampling (always keep errors/slow traces/premium-customer traces) evaluated after a full trace is assembled — the "underserved opportunity" from features.md and a core MVP requirement.

### Tasks

#### 5.1 — Trace assembly buffer

**What**: Buffer incoming spans by `trace_id` in Redis for a decision window, then emit complete traces to the sampler.

**Design**:
- Spans appended to Redis Stream/hash `trace:{tenant}:{traceId}` with a TTL = `decision_window` (default 30s, configurable).
- A timer or "root span seen + quiet period" trigger flushes the trace to the sampler. Late spans within retention are appended and re-evaluated additively.
- Backpressure: cap buffered traces per tenant; overflow falls back to head-sampling decision.

**Testing**:
- `Integration (Redis): spans for trace arriving out of order within window → assembled into one complete trace`.
- `Unit: span arriving after window flush → handled as late append, not dropped`.

#### 5.2 — Rule evaluation engine

**What**: Evaluate `sampling_rules` (priority-ordered) against an assembled trace to produce keep/drop + reason.

**Design**:
```go
type Decision struct { Keep bool; Reason string; RuleID string }
func Evaluate(trace Trace, spans []Span, rules []SamplingRule) Decision
```
- Rule types (from schema): `always_sample`, `never_sample`, `tail_error`, `tail_slow` (`min_duration_ms`), `tail_status_code`, `tail_attribute_match` (`attribute_conditions`), `head_probabilistic` (`sampling_rate`, deterministic hash of trace_id for consistency).
- Evaluate in `priority ASC`; first matching rule wins; default keep-rate from `tenants.config_json.default_sampling_rate`.
- Kept traces written to storage with `sampled=true, sampling_reason=...`; dropped traces increment a counter only.

**Testing**:
- `Unit: trace with error span + tail_error rule → Keep, reason "tail_error"`.
- `Unit: 250ms trace + tail_slow(min=200ms) → Keep`.
- `Unit: attribute user.tier=premium + tail_attribute_match → Keep`.
- `Unit: head_probabilistic 0.1 → deterministic for same trace_id, ~10% over many IDs`.
- `Unit: priority ordering — higher-priority never_sample beats lower-priority always_sample`.

---

## Phase 6: Query API + TraceQL Engine

### Purpose
Expose stored traces for programmatic and UI consumption. Implements the REST query/management API (OpenAPI 3.1), a gRPC query API mirroring Jaeger's `query.proto`, and a TraceQL-compatible parser/compiler — moving the platform from "data lands somewhere" to "engineers can find the trace they need."

### Tasks

#### 6.1 — REST query & management API

**What**: chi-based REST API for trace search, trace detail, service list, and CRUD for sampling rules / alerts / SLOs, documented as OpenAPI 3.1.

**Design** (selected endpoints; all return RFC7807 on error):
- `GET /v1/traces?service=&operation=&min_duration=&max_duration=&error=&start=&end=&q=&limit=` → `[]TraceSummary`.
- `GET /v1/traces/{traceId}` → `{trace: TraceSummary, spans: []Span}`.
- `GET /v1/services` → `[]Service`; `GET /v1/services/{name}/operations`.
- `GET /v1/dependencies?start=&end=` → service-map edges.
- `POST/GET/PUT/DELETE /v1/sampling-rules`, `/v1/alerts`, `/v1/slos`.
- `q=` accepts a TraceQL expression (6.3).
- Publish `api/openapi/openapi.yaml`; serve Swagger UI at `/docs`.

**Testing**:
- `Integration: GET /v1/traces?error=true → only error traces; pagination via limit + next cursor`.
- `Integration: GET /v1/traces/{unknown} → 404 RFC7807`.
- `Contract: generated requests validate against openapi.yaml (schemathesis/oapi-codegen golden)`.

#### 6.2 — gRPC query API

**What**: Implement a `query.proto` service (FindTraces, GetTrace, GetServices, GetDependencies) so alternative front-ends (e.g. existing Jaeger UI) can consume the platform.

**Design**:
- Define `api/proto/query.proto` modelled on Jaeger's query service; implement server delegating to `SpanStore`/`ControlStore`.

**Testing**:
- `Integration: gRPC FindTraces with service filter → matches REST results for same query`.
- `Integration: GetServices → discovered services list`.

#### 6.3 — TraceQL parser & compiler

**What**: Parse a TraceQL subset into an AST, then compile to `TraceQuery.AttrFilters` (Postgres JSONB / ClickHouse Map predicates).

**Design**:
- Grammar subset: `{ .service.name = "payment" && .duration > 200ms && .http.status_code >= 500 }`, with `&&`, `||`, comparison ops, duration literals, and `status = error`.
- Pipeline: lexer → Pratt parser → AST → backend compiler (`ToPostgres`, `ToClickHouse`).
- Reject unsupported constructs with a clear error pointing at the offending token.

**Testing**:
- `Unit: parse '{ .service.name = "x" && .duration > 200ms }' → expected AST`.
- `Unit: compile AST → Postgres WHERE with parameterised args (no SQL injection)`.
- `Unit: compile AST → ClickHouse Map predicate`.
- `Unit: malformed '{ .service.name = }' → parse error citing position`.
- `Integration: end-to-end q= over fixtures returns expected traces on both backends`.

---

## Phase 7: Projector — Service Map, Metrics, SLO Burn Rates

### Purpose
Derive the higher-order views engineers actually look at: the service dependency map, per-service RED metrics, dependency-edge metrics, and SLO burn rates. Runs as a background consumer of the span stream so dashboards load pre-computed state instead of scanning raw spans on every request.

### Tasks

#### 7.1 — Service & dependency discovery

**What**: Continuously update `services` and `service_dependencies` from incoming spans.

**Design**:
- Consume kept spans (Redis Stream from ingest). Upsert `services` on new `(tenant, service.name, environment)`; update `last_seen_at`, discovered `operations`.
- Derive edges from parent→child spans crossing service boundaries (client/server kind pairs); upsert `service_dependencies` with rolling `call_rate`/`error_rate`/percentiles.

**Testing**:
- `Integration: spans for service A calling B → services rows for A,B; dependency edge A→B`.
- `Unit: same span re-processed → idempotent upsert (no duplicate edge)`.

#### 7.2 — Rolling RED metrics

**What**: Maintain `spans_per_second`, `error_rate`, `p50/p95/p99` on `services` and edges over a rolling window.

**Design**:
- Window aggregation (default 5m) via ClickHouse `AggregateSpans` or in-memory t-digest for Postgres; write back to `services` columns on a tick (e.g. every 30s).

**Testing**:
- `Integration: known fixture latencies → p95 matches expected within tolerance`.
- `Unit: zero traffic window → error_rate stays 0, not NaN`.

#### 7.3 — SLO burn-rate projector

**What**: Compute `current_sli`, `error_budget_remaining`, `burn_rate_1h/6h/24h`, and `status` for each `slo_definition`.

**Design**:
- For each active SLO (latency/error_rate/availability), compute SLI over the window, error budget = `1 - target`, multi-window burn rates per Google SRE workbook; set `status ∈ {healthy,warning,breaching,exhausted}`.

**Testing**:
- `Unit: 99.9% target, 0.2% errors over window → burn_rate ~2x, status warning`.
- `Unit: budget fully consumed → status exhausted`.
- `Integration: SLO row updated by projector tick`.

---

## Phase 8: Alerting & SLO Burn Alerts

### Purpose
Close the loop from "metrics computed" to "humans notified." Implements threshold and SLO-burn alert evaluation, incident lifecycle, and notification dispatch to Slack/PagerDuty/email — the alerting capability that Jaeger/Tempo lack natively (a key differentiator from features.md).

### Tasks

#### 8.1 — Alert evaluator

**What**: Periodically evaluate active `alerts` against projector metrics and open/close `alert_incidents`.

**Design**:
- Loop over active alerts; evaluate `conditions_json` by `alert_type` (latency_threshold, error_rate_threshold, throughput_threshold, slo_burn_rate, anomaly_detection→Phase 9, trace_pattern).
- On breach with no firing incident → create `alert_incident` (status `firing`, `trigger_value`, `threshold_value`, sample trace IDs). On recovery → `resolved`. Respect `cooldown_minutes`.

**Testing**:
- `Unit: p99=600ms vs threshold 500ms → incident firing with trigger_value=600`.
- `Unit: within cooldown → no duplicate incident`.
- `Integration: metric recovers → incident resolved with resolved_at set`.

#### 8.2 — Notification channels

**What**: Dispatch incident notifications to configured channels with delivery tracking.

**Design**:
- `Channel` interface; implementations: Slack (webhook), PagerDuty (Events API v2), email (SMTP). Record into `alert_incidents.notifications_sent`.
- Deep-link each notification to the trace query scope (`/traces?...&start=&end=`) — UX pattern from Honeycomb/X-Ray.
- Retries with backoff; failures recorded, not fatal.

**Testing**:
- `Integration (mock HTTP): firing incident → Slack webhook POSTed with deep link; notifications_sent updated`.
- `Unit: channel error → recorded as failed, evaluator continues`.

#### 8.3 — Log-backend trace linking

**What**: Generate trace-ID deep links into Loki/Elasticsearch/CloudWatch from incidents and trace detail.

**Design**:
- Per-tenant `log_links` config (template URLs with `{trace_id}` / `{start}` / `{end}`); render links in API responses and notifications.

**Testing**:
- `Unit: Loki template + trace_id → correct URL`.

---

## Phase 9: AI-Augmented Debugging Service

### Purpose
Deliver the AI-native advantage that incumbents keep proprietary: automated root-cause suggestion, natural-language trace query, anomaly/attribute-correlation detection, and predictive SLO-burn alerting — as an open, provider-agnostic Python service. This is the project's headline differentiator and depends on storage (3), query (6), projector (7), and alerting (8).

### Tasks

#### 9.1 — AI service skeleton (FastAPI + LiteLLM)

**What**: FastAPI service exposing AI endpoints, calling LLMs through LiteLLM, persisting outputs to `ai_suggestions`.

**Design**:
- `POST /ai/root-cause`, `/ai/nl-query`, `/ai/anomaly-scan`, `/ai/slo-forecast`. Auth via internal service token; tenant passed from query service.
- All suggestions written to `ai_suggestions` with `model_id`, `confidence`, `suggestion_json`, `status=pending`; feedback endpoint updates `accepted/rejected`.

**Testing**:
- `Unit (respx mock LLM): root-cause request → ai_suggestions row created with confidence`.
- `Unit: missing internal token → 401`.

#### 9.2 — Anomaly / attribute-correlation detection (BubbleUp-style)

**What**: Given a degraded window vs baseline, surface attribute combinations correlated with errors/latency.

**Design**:
- Pull span attributes for "slow/error" vs "fast/ok" populations; compute per-attribute-value lift/correlation (chi-square / mutual information) — deterministic statistics, no LLM required for the core signal.
- Output ranked `correlated_attributes:[{key,value,impact}]` into `ai_suggestions` (`anomaly_correlation`) and into `alert_incidents.root_cause_json`.

**Testing**:
- `Unit: synthetic population where db.host=h3 appears in 90% of errors → ranked top with high impact`.
- `Unit: no signal (uniform) → low/empty correlations, low confidence`.

#### 9.3 — Root-cause suggestion (LLM over evidence)

**What**: Summarise the statistical evidence + sample traces into a human-readable root cause via LLM.

**Design**:
- Prompt template (system): *"You are an SRE assistant. Given correlated span attributes, sample spans, and service metrics, state the most likely root cause, supporting evidence, and a recommended action. Return JSON {root_cause, evidence[], recommended_action, confidence}."* User message: structured evidence from 9.2 + redacted sample spans.
- Strict JSON output (function/tool schema); store in `ai_suggestions.suggestion_json`.

**Testing**:
- `Unit (mock LLM returning fixture JSON): evidence → suggestion_json parsed and stored; bad JSON → retried/marked failed`.

#### 9.4 — Natural-language trace query

**What**: Translate NL ("traces where payment service was slow last Tuesday") into TraceQL/`TraceQuery`.

**Design**:
- LLM with TraceQL grammar + service/attribute catalog in context → emit TraceQL string; validate by parsing with Phase 6.3 parser before execution; reject/repair on parse failure. Store as `query_translation` suggestion.

**Testing**:
- `Unit (mock LLM): NL → TraceQL string that parses cleanly`.
- `Unit: LLM emits invalid TraceQL → repair loop or graceful error`.

#### 9.5 — Predictive SLO-burn alerting

**What**: Forecast SLO burn to warn before thresholds are breached.

**Design**:
- Time-series forecast (e.g. Holt-Winters / simple linear on recent burn-rate samples) projecting budget-exhaustion ETA; emit `slo_prediction` suggestion and optionally pre-fire an alert when ETA < lead-time threshold.

**Testing**:
- `Unit: steadily rising burn series → predicts exhaustion within expected window`.
- `Unit: flat series → no premature prediction`.

---

## Phase 10: Web UI (React SPA)

### Purpose
Provide the commercial-grade UX that open-source incumbents lack: a polished waterfall viewer, interactive service map, query builder, SLO/alert dashboards, and an AI-workload view for `gen_ai.*` spans. This is what converts the engine into a product engineers want to use daily.

### Tasks

#### 10.1 — App shell, auth, API client

**What**: Vite + React app with OIDC login, tenant context, and a typed API client generated from `openapi.yaml`.

**Design**: shadcn/ui layout, TanStack Query for data, route guards by scope, generated client via `openapi-typescript`.

**Testing**:
- `Unit (RTL): unauthenticated → redirected to login`.
- `E2E (Playwright): login → dashboard loads service list`.

#### 10.2 — Trace search + waterfall viewer

**What**: Search form (service/operation/duration/error/time + TraceQL box) and a waterfall trace detail with expandable spans, attributes, events, and log deep links.

**Design**: virtualised span tree, latency bars proportional to `duration_ns`, error spans highlighted, span-detail drawer showing attributes/events/links; dedicated panel when `gen_ai.*` attributes present (model, token usage).

**Testing**:
- `E2E: search error=true → results list; open trace → waterfall renders spans in tree order`.
- `Unit: span with gen_ai attrs → AI panel shown`.

#### 10.3 — Service map

**What**: Interactive call-graph from `/v1/dependencies` with RED metrics on nodes/edges.

**Design**: force-directed graph (e.g. reactflow), edge thickness = call rate, colour = error rate, click node → filtered trace search.

**Testing**:
- `E2E: service map renders nodes/edges for fixture; clicking a node navigates to filtered search`.

#### 10.4 — Alerts, SLOs, and AI suggestions UI

**What**: CRUD UIs for alerts/SLOs, an incident feed, SLO burn-rate dashboards, and an AI-suggestions inbox with accept/reject feedback.

**Design**: forms validated against OpenAPI schemas; burn-rate charts; suggestion cards showing evidence/confidence with feedback buttons that POST to the AI feedback endpoint.

**Testing**:
- `E2E: create latency alert via UI → appears in list; trigger fixture incident → shows in feed`.
- `E2E: accept an AI suggestion → status updates to accepted`.

---

## Phase 11: Compatibility Ingest, Tiered Retention, Hardening

### Purpose
Round out compatibility and operational maturity: accept Jaeger/Zipkin formats and B3 propagation, enforce tiered retention, and apply security hardening per OWASP/NIST before deployment automation.

### Tasks

#### 11.1 — Jaeger & Zipkin ingest + B3 extraction

**What**: Accept Jaeger Thrift/proto and Zipkin JSON v2 on dedicated endpoints, converting to `model.Span`; support B3 header extraction alongside W3C in `pkg/propagation`.

**Design**: `pkg/propagation`: extract W3C `traceparent`/`tracestate` and B3 (multi + single header); converters `jaeger→model`, `zipkin→model`.

**Testing**:
- `Unit: Zipkin v2 JSON fixture → equivalent []Span as the OTLP version of the same trace`.
- `Unit: B3 multi-header + single-header extraction → same trace/span IDs`.

#### 11.2 — Tiered retention enforcement

**What**: Enforce `tenants.retention_days`: hot store TTL, archive to Parquet, then purge.

**Design**: scheduled job per tenant: archive partitions older than hot window, drop hot partitions past `retention_days`, expire archive past archive policy.

**Testing**:
- `Integration: partition older than retention_days → archived then dropped from hot store; still readable via archive`.

#### 11.3 — Security hardening

**What**: Apply OWASP API Security Top 10 and NIST SP 800-204 controls.

**Design**: input size limits + request body caps on ingest, per-endpoint rate limits, mTLS option for inter-service traffic, PII-redaction option on configured span attributes, audit-log writes for all control-plane mutations, dependency vulnerability scanning in CI.

**Testing**:
- `Integration: oversized ingest body → 413`.
- `Integration: control-plane mutation → audit_log row with actor/changes`.
- `Security: BOLA probe (tenant A → tenant B resource) → 403/empty across all endpoints`.

---

## Phase 12: Deployment — Docker Compose, Helm, Kubernetes Operator

### Purpose
Make the platform deployable in the two modes promised by the README: a one-command dev/small stack and a production Kubernetes rollout via an Operator.

### Tasks

#### 12.1 — Docker Compose stack

**What**: `docker-compose.yml` bringing up Postgres, ClickHouse, Redis, MinIO, all Go services, the Python AI service, and the web UI.

**Design**: healthchecks, migration init container, seeded demo tenant + sample traces, OTel demo app emitting traces.

**Testing**:
- `E2E: docker compose up → POST sample trace to :4318 → appears in UI search`.

#### 12.2 — Helm chart

**What**: Production Helm chart with values for storage backends, autoscaling, secrets, and ingress.

**Testing**:
- `helm lint passes; helm template renders valid manifests for default + clickhouse-backend values`.

#### 12.3 — Kubernetes Operator

**What**: Kubebuilder Operator with a `TracingPlatform` CRD that reconciles the full stack.

**Design**: CRD spec (storage backend, retention, replicas, ingress); controller reconciles Deployments/Services/ConfigMaps/Secrets; status reports component health.

**Testing**:
- `Integration (envtest): apply TracingPlatform CR → expected Deployments created; update replicas → scaled`.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation (model, storage ifaces, control schema, config) ── required by everything
   │
Phase 2: OTLP Ingest (Postgres backend) ─── requires 1
   │
   ├── Phase 3: ClickHouse + Object-store archive ── requires 1,2 (additive backend)
   ├── Phase 4: Multi-tenancy / Auth / Rate limit ── requires 1,2
   │      │
   │      └── Phase 5: Tail Sampling ── requires 2,4
   │
Phase 6: Query API + TraceQL ── requires 2 (3 for ClickHouse path)
   │
Phase 7: Projector (service map, metrics, SLO) ── requires 2 (3,6 for aggregation)
   │
Phase 8: Alerting & SLO burn alerts ── requires 7
   │
Phase 9: AI service (root cause, NL query, anomaly, forecast) ── requires 3,6,7,8
   │
Phase 10: Web UI ── requires 6,7,8 (9 for AI views)
   │
Phase 11: Compat ingest / retention / hardening ── requires 2,3,4
   │
Phase 12: Deployment (compose, Helm, Operator) ── requires all
```

**Parallelism opportunities:**
- After Phase 2: **Phase 3** (ClickHouse/archive) and **Phase 4** (auth/tenancy) can be developed concurrently.
- After Phase 4: **Phase 5** (sampling) can proceed while **Phase 6** (query) is built on Phase 2/3.
- After Phase 6/7: **Phase 8** (alerting), **Phase 10** (UI), and the statistical parts of **Phase 9** can largely parallelise.
- **Phase 11** (compat/hardening) can be developed alongside Phases 6–10 once Phase 4 exists.

---

## Definition of Done (per phase)

Every phase must satisfy all of the following before it is considered complete:

1. All tasks in the phase implemented.
2. All unit and integration tests pass (`go test ./...`, `pytest`, `pnpm test`).
3. Integration tests against real dependencies (Postgres, ClickHouse, Redis, MinIO via testcontainers) pass.
4. Linting and formatting pass (`golangci-lint run`, `gofumpt`, `ruff`, `mypy`, `eslint`, `prettier`).
5. Type checking passes (`mypy` for Python, `tsc --noEmit` for the SPA).
6. Docker images build; the affected services start cleanly in `docker-compose up`.
7. The phase's capability works end-to-end against the demo stack (e.g. trace flows ingest → store → query → UI).
8. New REST endpoints appear in `api/openapi/openapi.yaml` and validate; new gRPC methods compile from proto.
9. New control-plane tables/columns have golden up/down migrations (Postgres) and ClickHouse migrations where applicable.
10. New config options documented in README and `.env.example`; new self-metrics registered on `/metrics`.
11. Security: all new data-access paths are tenant-scoped (BOLA-safe) and any new mutation writes an `audit_log` entry.
12. Standards compliance for the phase verified (e.g. OTLP v1.10.0 conformance in Phase 2; RFC 7807 errors; OpenAPI 3.1 validity).
```
