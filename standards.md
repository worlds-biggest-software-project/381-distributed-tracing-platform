# Standards & API Reference

> Project: Distributed Tracing Platform · Generated: 2026-05-06

## Industry Standards & Specifications

### W3C Standards

**W3C Trace Context (Recommendation)**
- URL: https://www.w3.org/TR/trace-context/
- The foundational interoperability standard for distributed tracing. Defines the `traceparent` and `tracestate` HTTP headers that carry a unique trace ID, span ID, and sampling flag across service boundaries in a vendor-neutral format. Adopted by all major tracing platforms as the default propagation format. A Level 2 revision (https://www.w3.org/TR/trace-context-2/) is in progress and adds additional propagation fields.

**W3C Trace Context Level 2**
- URL: https://www.w3.org/TR/trace-context-2/
- A draft extension of the Trace Context recommendation that refines the `tracestate` header semantics and adds clarifications for multi-vendor propagation chains. Any new platform should implement Level 1 as stable and monitor Level 2 for emerging requirements.

### IETF / RFC Standards

**RFC 9110 — HTTP Semantics**
- URL: https://www.rfc-editor.org/rfc/rfc9110
- The core specification for HTTP semantics. Relevant because trace context is propagated via HTTP headers; understanding header naming conventions, case-insensitivity rules, and header list semantics is required when implementing context propagation middleware.

**RFC 7807 — Problem Details for HTTP APIs**
- URL: https://www.rfc-editor.org/rfc/rfc7807
- Standard format for machine-readable error details in HTTP responses. Should be adopted for the platform's own REST API error responses to ensure interoperability with standard API clients and tooling.

**RFC 6749 — OAuth 2.0 Authorization Framework**
- URL: https://www.rfc-editor.org/rfc/rfc6749
- The standard for delegated authorisation. Relevant for authenticating third-party integrations (e.g., alerting webhooks, Terraform providers) and for any multi-tenant identity model where tenant organisations authenticate with external identity providers.

**RFC 7519 — JSON Web Token (JWT)**
- URL: https://www.rfc-editor.org/rfc/rfc7519
- Standard for compact, URL-safe claims representation, typically used as bearer tokens within OAuth 2.0 flows. Required for any API authentication scheme that issues tokens to SDK clients or service accounts.

### CNCF / OpenTelemetry Specifications

**OpenTelemetry Specification (CNCF Graduated)**
- URL: https://opentelemetry.io/docs/specs/otel/
- GitHub: https://github.com/open-telemetry/opentelemetry-specification
- The de-facto open standard for observability instrumentation, now a CNCF graduated project. Defines API contracts, SDK requirements, semantic conventions, and the data model for traces, metrics, logs, and (from Q1 2026, release candidate) continuous profiles. Any new tracing platform must accept OTLP-encoded data to be considered standards-compliant.

**OpenTelemetry Protocol (OTLP) Specification — v1.10.0**
- URL: https://opentelemetry.io/docs/specs/otlp/
- GitHub (Protobuf definitions): https://github.com/open-telemetry/opentelemetry-proto
- Defines the binary wire format (Protocol Buffers) and transport bindings (gRPC on port 4317; HTTP/1.1 or HTTP/2 on port 4318) for exporting telemetry. Supports traces (`ExportTraceServiceRequest`), metrics, logs, and (RC status) profiles. Both gRPC and HTTP/JSON encodings must be supported by a compliant ingest endpoint.

**OpenTelemetry Semantic Conventions**
- URL: https://opentelemetry.io/docs/specs/semconv/
- GitHub: https://github.com/open-telemetry/semantic-conventions
- Standardised attribute names and values for span metadata (e.g., `http.request.method`, `db.system`, `server.address`). Compliance ensures that out-of-the-box dashboards and automatic service-map generation work correctly with any OTel-instrumented application. The GenAI conventions (`gen_ai.*`) define attributes for tracing LLM calls and agent invocations — an important growth area as AI-augmented workloads become common.

**OpenTelemetry Semantic Conventions — Generative AI (experimental)**
- URL: https://opentelemetry.io/docs/specs/semconv/gen-ai/
- Defines span attributes for LLM calls (`gen_ai.system`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`) and AI agent invocations (`gen_ai.operation.name = invoke_agent`). As of early 2026 these conventions are experimental but are already adopted by major vendors (Datadog, Grafana). A new tracing platform should ingest these spans and render them in a dedicated AI-workload view.

**OpenTelemetry Collector Architecture**
- URL: https://opentelemetry.io/docs/collector/
- Configuration reference: https://opentelemetry.io/docs/collector/configuration/
- The Collector is the standard agent and gateway for receiving, processing, and exporting telemetry. A new platform must at minimum provide a compatible OTLP receiver endpoint; offering a Collector exporter plugin (contributed to `opentelemetry-collector-contrib`) is the standard integration path.

### Context Propagation Formats

**B3 Propagation (Zipkin / OpenZipkin)**
- GitHub spec: https://github.com/openzipkin/b3-propagation
- Zipkin's original propagation format, predating W3C Trace Context. Defines multi-header (`X-B3-TraceId`, `X-B3-SpanId`, `X-B3-ParentSpanId`, `X-B3-Sampled`) and single-header (`b3`) encodings. Widely deployed in older service meshes and Spring Boot applications. A production platform should support B3 extraction for backward compatibility alongside W3C Trace Context.

### Data Model & API Specifications

**OpenAPI Specification 3.1**
- URL: https://spec.openapis.org/oas/v3.1.0
- The standard for describing RESTful APIs. A tracing platform's management and query APIs should be published as an OpenAPI 3.1 document to enable automatic SDK generation, Terraform providers, and third-party integrations.

**Protocol Buffers (proto3)**
- URL: https://protobuf.dev/programming-guides/proto3/
- The serialisation format used by OTLP for high-throughput ingest. The platform's ingest endpoint must parse proto3-encoded OTLP payloads; the platform's own gRPC query API (if provided, following Jaeger's model) should also be defined in proto3 IDL.

**OpenMetrics 1.0**
- URL: https://prometheus.io/docs/specs/om/open_metrics_spec/
- The IETF-submitted successor to the Prometheus text exposition format. Relevant because a tracing platform's internal services (ingest pipeline, query engine) should expose Prometheus/OpenMetrics endpoints for their own health monitoring and capacity metrics.

### Security & Compliance

**OWASP API Security Top 10**
- URL: https://owasp.org/www-project-api-security/
- The authoritative checklist for API security risks (broken object-level authorisation, excessive data exposure, rate limiting, etc.). Mandatory reference for securing both the ingest endpoint (accepting arbitrary telemetry from SDK clients) and the query API (exposing potentially sensitive trace data).

**NIST SP 800-204 — Security Strategies for Microservices**
- URL: https://csrc.nist.gov/publications/detail/sp/800-204/final
- Provides guidance on securing microservice architectures, including service identity, mutual TLS (mTLS) for inter-service communication, and API gateway patterns. Directly applicable to the platform's own internal services and to guidance it provides customers on securing their instrumented applications.

**OpenID Connect Core 1.0**
- URL: https://openid.net/specs/openid-connect-core-1_0.html
- Identity layer on top of OAuth 2.0, used for user authentication in multi-tenant SaaS deployments. Required for the platform's web UI login and for integrating with enterprise SSO providers (Okta, Azure AD, Google Workspace).

---

## Similar Products — Developer Documentation & APIs

### Jaeger

- **Description:** CNCF graduated open-source distributed tracing platform. Jaeger v2 (released late 2024; v1 fully deprecated January 2026) is built on the OpenTelemetry Collector core. Widely deployed across cloud-native organisations.
- **API Documentation:** https://www.jaegertracing.io/docs/1.76/architecture/apis/
- **SDKs/Libraries:** Uses OpenTelemetry SDKs for instrumentation (all languages). Jaeger-specific client libraries are deprecated.
- **Developer Guide:** https://www.jaegertracing.io/docs/latest/
- **GitHub:** https://github.com/jaegertracing/jaeger
- **Standards:** gRPC query service defined in `query.proto` (port 16685); HTTP/JSON UI API (port 16686); OTLP ingest (ports 4317/4318).
- **Authentication:** Supports bearer token and OAuth proxy patterns via the Collector's authentication extensions.

### Grafana Tempo

- **Description:** Open-source, object-storage-only trace backend (S3, GCS, Azure Blob) with a dedicated query language (TraceQL). Deeply integrated with the Grafana observability stack.
- **API Documentation:** https://grafana.com/docs/tempo/latest/api_docs/
- **TraceQL Reference:** https://grafana.com/docs/tempo/latest/traceql/
- **SDKs/Libraries:** Accepts any OTel-compatible SDK output via the OpenTelemetry Collector; Grafana Alloy is the recommended agent.
- **Developer Guide:** https://grafana.com/docs/tempo/latest/
- **Standards:** OTLP ingest; Jaeger and Zipkin format compatibility; TraceQL over HTTP (GET `/api/search`, POST `/api/traces`).
- **Authentication:** Bearer token (Grafana Cloud); mTLS or token auth on self-hosted deployments via Grafana Alloy.

### Honeycomb

- **Description:** Commercial SaaS observability platform with a high-cardinality, event-first model. Every span field is fully queryable without pre-aggregation, enabling ad-hoc debugging at scale.
- **API Documentation:** https://docs.honeycomb.io/api/ (OpenAPI spec available for download)
- **Complete API Reference:** https://api-docs.honeycomb.io/api
- **SDKs/Libraries:** OpenTelemetry SDKs (all languages) via the Honeycomb OTLP endpoint; Honeycomb-specific SDKs available for JavaScript, Python, Go, Java.
- **Developer Guide:** https://docs.honeycomb.io/
- **Standards:** OTLP ingest; REST/JSON management API (OpenAPI 3.x); Terraform provider for infrastructure-as-code.
- **Authentication:** API key (X-Honeycomb-Team header) for ingest; API key or OAuth for management API.

### Zipkin (OpenZipkin)

- **Description:** Open-source distributed tracing system. One of the earliest mainstream tracing tools; now largely superseded by OpenTelemetry-native platforms but still widely deployed in older Java (Spring) environments.
- **API Documentation:** https://zipkin.io/zipkin-api/ (Swagger UI)
- **API Spec (YAML):** https://github.com/openzipkin/zipkin-api/blob/master/zipkin2-api.yaml
- **SDKs/Libraries:** OpenZipkin Brave (Java); many language-specific clients; OpenTelemetry Collector Zipkin exporter.
- **Developer Guide:** https://zipkin.io/pages/instrumenting.html
- **Standards:** HTTP/JSON REST API; Thrift and Protocol Buffers interchange formats; B3 propagation headers.
- **Authentication:** No built-in authentication on the open-source server; typically placed behind a reverse proxy or service mesh policy.

### SigNoz

- **Description:** Open-source, full-stack observability platform (traces, metrics, logs) natively built on OpenTelemetry. Available as self-hosted (AGPLv3) or managed SaaS. Positioned as an open-source alternative to Datadog.
- **API Documentation:** https://signoz.io/docs/traces-management/trace-api/overview/
- **GitHub:** https://github.com/SigNoz/signoz
- **SDKs/Libraries:** OpenTelemetry SDKs (all languages); SigNoz provides language-specific quickstart guides.
- **Developer Guide:** https://signoz.io/docs/
- **Standards:** OTLP ingest (gRPC port 4317, HTTP port 4318); REST/JSON Trace API with API key auth; ClickHouse as the storage backend.
- **Authentication:** API key (service account keys generated in Settings → Service Accounts).

### AWS X-Ray

- **Description:** Fully managed AWS tracing service with native zero-configuration instrumentation for Lambda, API Gateway, ECS, EKS, and other AWS services. AWS X-Ray SDKs entered maintenance mode in February 2026; AWS now recommends migrating to AWS Distro for OpenTelemetry (ADOT).
- **API Documentation:** https://docs.aws.amazon.com/xray/latest/devguide/xray-api.html
- **API Reference:** https://docs.aws.amazon.com/xray/latest/api/Welcome.html
- **SDKs/Libraries:** AWS Distro for OpenTelemetry (ADOT) — Go, Java, JavaScript, Python, .NET; legacy X-Ray SDKs (maintenance mode only).
- **Developer Guide:** https://docs.aws.amazon.com/xray/latest/devguide/
- **Standards:** Proprietary X-Ray segment/subsegment JSON format for ingest; OTLP via ADOT; AWS-specific trace ID format (`1-{timestamp}-{unique-id}`).
- **Authentication:** AWS IAM (SigV4 request signing); no separate API key mechanism.

### Dynatrace

- **Description:** Enterprise SaaS observability platform with automatic full-stack instrumentation via the OneAgent. The Grail data lakehouse backend enables petabyte-scale trace ingestion and querying.
- **API Documentation:** https://docs.dynatrace.com/docs/dynatrace-api
- **Distributed Tracing Docs:** https://docs.dynatrace.com/docs/observe/application-observability/distributed-tracing
- **SDKs/Libraries:** OneAgent (auto-instrumentation, no code changes); OpenTelemetry SDK via the Trace Ingest API; Dynatrace JavaScript and Java SDKs.
- **Developer Guide:** https://docs.dynatrace.com/docs/observe/application-observability/distributed-tracing/get-started
- **Standards:** OTLP ingest via Trace Ingest API; proprietary PurePath ID format; Dynatrace Query Language (DQL) for analytical queries; OpenAPI 3.x for management API.
- **Authentication:** API token with scoped permissions; OAuth 2.0 (client credentials) for automated integrations.

---

## Notes

**ClickHouse as a trace storage engine** has become a popular choice in 2026 for self-hosted observability stacks. ClickHouse's columnar storage delivers 5–10x compression versus row-oriented databases and supports efficient aggregation queries over billions of spans. ClickStack (ClickHouse's open-source observability stack) provides a reference architecture combining the OpenTelemetry Collector, ClickHouse storage, and a query layer. The OpenTelemetry Collector `clickhouseexporter` is the standard integration path.

**GenAI / LLM tracing** is an emerging area where the OTel `gen_ai.*` semantic conventions (experimental as of 2026) are standardising span attributes for model invocations, token usage, and agent step sequences. A new tracing platform that surfaces these spans in a dedicated AI-workload view would address a gap not yet filled by incumbent tools.

**Profiling signal** — OpenTelemetry's fourth signal (continuous profiling based on Linux perf / eBPF) reached release candidate status in Q1 2026 and is targeting GA by Q3 2026. When stable, Collector deployments will be able to correlate flame-graph data with specific traces. A forward-looking platform should plan for OTLP profiling signal ingest.
