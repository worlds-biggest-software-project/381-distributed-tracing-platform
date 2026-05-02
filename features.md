# Distributed Tracing Platform — Feature & Functionality Survey

> Candidate #381 · Researched: 2026-05-02

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| Honeycomb | SaaS | Commercial (free tier available) | https://www.honeycomb.io |
| Grafana Tempo | Open source | AGPLv3 (cloud: commercial) | https://grafana.com/oss/tempo/ |
| SigNoz | Open source / SaaS | AGPLv3 (cloud: commercial) | https://signoz.io |
| Jaeger | Open source | Apache 2.0 | https://www.jaegertracing.io |
| AWS X-Ray | Managed cloud | Commercial (pay-per-use) | https://aws.amazon.com/xray/ |
| Dynatrace | Enterprise SaaS | Commercial | https://www.dynatrace.com |

## Feature Analysis by Solution

### Honeycomb

**Core features**
- High-cardinality event storage: every span field is queryable without pre-aggregation
- BubbleUp anomaly detection automatically surfaces attribute combinations correlated with latency spikes or errors
- Wide-events model captures arbitrary fields per span, enabling ad-hoc debugging queries
- Service dependency maps generated from trace data, filterable to specific request subsets
- Unified query interface across logs, metrics, and traces simultaneously

**Differentiating features**
- Query engine processes billions of raw events in seconds rather than relying on pre-aggregated summaries
- Trigger-based sampling: head-based and tail-based sampling rules configurable without SDK changes
- SLO management with burn-rate alerting built directly into the tracing platform
- "Boards" for team-shared investigations and runbooks attached to trace queries

**UX patterns**
- Waterfall trace view with expandable span details and linked log lines
- Heatmap visualisations for latency distributions across trace populations
- Direct links from alert notifications to the relevant trace query scope
- Team-centric workspaces with shared query history

**Integration points**
- Full OpenTelemetry SDK support (traces, metrics, logs)
- Native Slack and PagerDuty alerting integrations
- Terraform provider for managing datasets and derived columns as code

**Known gaps**
- No self-hosted option; data must reside in Honeycomb's cloud
- Higher cost per GB than self-hosted alternatives at large scale
- Limited built-in infrastructure metrics compared with full-stack APM vendors

**Licence / IP notes**
- Proprietary SaaS; no source-available components. Vendor lock-in risk for query syntax and storage model.

---

### Grafana Tempo

**Core features**
- Object-storage-only backend (S3, GCS, Azure Blob) — no Elasticsearch or Cassandra required
- Accepts Jaeger, Zipkin, and OpenTelemetry trace formats natively
- TraceQL: a traces-first query language modelled on PromQL and LogQL
- TraceQL Metrics: experimental feature to derive time-series metrics directly from span data
- Traces Drilldown UI: RED (Rate, Errors, Duration) metrics surfaced from raw traces

**Differentiating features**
- Minimal operational overhead: single binary deployable with only object storage
- Deep native integration with Grafana dashboards, Loki logs, and Prometheus metrics for correlated observability
- vParquet5 block encoding (2026) delivers improved performance on high-cardinality attribute scenarios
- Cost-efficient at scale due to object-storage economics

**UX patterns**
- Trace search and waterfall view embedded in Grafana Explore
- Service graph panel shows call-graph topology derived from span metadata
- Exemplars link Prometheus metrics data points to individual traces

**Integration points**
- OpenTelemetry Collector as the standard ingest path
- Grafana Alloy (successor to Grafana Agent) for host-level collection
- Compatible with existing Jaeger query UI as an alternative front-end

**Known gaps**
- No built-in alerting on trace data without pairing with Grafana Alerting
- TraceQL Metrics is still experimental; production readiness varies
- Requires separate Grafana instance for full UI; not a standalone product

**Licence / IP notes**
- Core Tempo: AGPLv3 open source. Grafana Cloud hosted version is commercial. AGPLv3 requires source disclosure if deployed as a network service in a modified form.

---

### Jaeger

**Core features**
- CNCF graduated project; vendor-neutral and widely deployed
- Jaeger v2 (released late 2024, Jaeger v1 fully deprecated January 2026) uses OpenTelemetry Collector as its core, providing a flexible, extensible pipeline
- Pluggable storage backends: Cassandra, Elasticsearch, ClickHouse (official support added in 2026)
- Trace search, filtering, and waterfall visualisation via web UI
- Adaptive sampling for tail-based probabilistic decisions

**Differentiating features**
- Deep OpenTelemetry alignment: Jaeger v2 focuses exclusively on storage and query, delegating instrumentation and collection to OTel SDKs and Collector
- Large installed base and community; extensive operator knowledge available
- Kubernetes-native deployment via Jaeger Operator (Helm charts)

**UX patterns**
- Classic waterfall trace viewer with span-level tagging
- Service dependency graph derived from spans
- Comparison mode to diff two traces side-by-side

**Integration points**
- OpenTelemetry SDK (primary recommended path)
- Legacy Jaeger clients still supported during migration period
- gRPC-based query API accessible by alternative UIs

**Known gaps**
- Web UI is functional but less polished than commercial alternatives
- No built-in anomaly detection or SLO management
- High-cardinality querying requires careful index tuning in Elasticsearch backend

**Licence / IP notes**
- Apache 2.0 licence; permissive, no copyleft obligations. CNCF stewardship provides governance stability.

---

### AWS X-Ray

**Core features**
- Native tracing for AWS Lambda, API Gateway, ECS, EKS, and Elastic Beanstalk with zero-configuration instrumentation
- Service map showing request flows and error rates across AWS services
- Trace filtering by user, error type, response time, and custom annotations
- X-Ray Insights: automated anomaly detection on latency and fault rates

**Differentiating features**
- No infrastructure to manage; fully managed by AWS
- Sub-second trace ingestion for Lambda workloads
- IAM-based access control integrated with existing AWS permissions

**UX patterns**
- Service map in AWS Console with drill-down to trace lists
- Trace detail view with segment and subsegment hierarchy

**Integration points**
- AWS SDK auto-instrumentation for all major AWS service calls
- OpenTelemetry support via AWS Distro for OpenTelemetry (ADOT)
- CloudWatch Metrics and Logs correlation via trace IDs

**Known gaps**
- Vendor lock-in: leaving AWS requires re-instrumentation
- Limited cardinality compared with Honeycomb; annotations are indexed but field counts are constrained
- Higher cost at extreme trace volumes than self-hosted alternatives

**Licence / IP notes**
- Proprietary AWS service; pricing per trace recorded and retrieved. No open-source components.

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- OpenTelemetry SDK compatibility (all serious platforms now support this as a minimum)
- Waterfall trace visualisation with span-level metadata
- Service dependency graph derived from trace data
- Sampling controls (head-based at minimum; tail-based increasingly expected)
- Integration with log and metrics signals via shared trace/span IDs
- Alerting on latency and error-rate thresholds

### Differentiating Features
- High-cardinality field querying without pre-aggregation (Honeycomb's primary advantage)
- TraceQL or equivalent query language for programmatic trace exploration
- AI/ML-assisted anomaly detection (BubbleUp, X-Ray Insights, Dynatrace Davis)
- SLO management built into the tracing layer
- Cost-efficient object-storage backends for long retention windows

### Underserved Areas / Opportunities
- Tail-based sampling with business-rule awareness (e.g., always sample traces involving paying customers or elevated error codes) at affordable price points
- Multi-tenant trace isolation for SaaS platforms serving many customers
- Automated trace-to-incident correlation without requiring manual SLO configuration
- Budget-tier offering that combines self-hosting economics with commercial UX quality

### AI-Augmentation Candidates
- Automated root-cause suggestion from anomalous trace patterns
- Natural-language trace querying ("show me all traces where the payment service was slow last Tuesday")
- Predictive alerting before SLO burn rates reach critical thresholds
- Span attribute enrichment: inferring missing context (user tier, feature flag state) from correlated data

## Legal & IP Summary

The open-source tools in this space (Jaeger under Apache 2.0, Grafana Tempo under AGPLv3) present no significant patent risk for a new platform that builds on OpenTelemetry as its instrumentation standard. The AGPLv3 licence on Tempo requires care if any modified version is offered as a network service — source disclosure would be required. Commercial tools (Honeycomb, Dynatrace, AWS X-Ray) are proprietary; their query languages, storage formats, and anomaly-detection algorithms carry trade-secret protection. A new entrant building on OpenTelemetry standards and Apache-2.0-licensed components (such as Jaeger v2's collector framework) can do so without licence encumbrance.

## Recommended Feature Scope

**Must-have (MVP)**:
- OpenTelemetry-native ingest (traces, with logs and metrics correlation via trace IDs)
- Object-storage backend for cost-efficient retention at scale
- Waterfall trace viewer with span detail, service map, and basic filtering
- Tail-based sampling with configurable rules (always-sample errors, slow traces)
- Threshold-based alerting on p50/p95/p99 latency and error rates per service
- Multi-tenant data isolation for SaaS deployments

**Should-have (v1.1)**:
- TraceQL-compatible query language for programmatic trace search
- SLO definition and burn-rate dashboards surfaced from trace data
- Anomaly detection highlighting attribute combinations correlated with degraded performance
- Integration with popular log backends (Loki, Elasticsearch, CloudWatch) via trace ID linking
- Kubernetes Operator for self-hosted deployment automation

**Nice-to-have (backlog)**:
- Natural-language query interface backed by an LLM
- Predictive alerting using ML models trained on trace history
- Automated incident correlation linking traces to on-call alerts
- Cost-tiered retention: high-resolution recent traces, sampled long-term archive
- Comparative trace diffing between two time windows or deployments
