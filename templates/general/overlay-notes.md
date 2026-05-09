# General Overlay

> Apply ทับ squad-template เมื่อ project type = `general`
> สำหรับ: backend service, CLI, library, data pipeline, ML model, infrastructure tool

## UX-specific guidance

UX = developer/operator experience, ไม่ใช่ end-user UI:

- **CLI tool**: wireframe = command spec
  ```
  Usage: mycli <command> [options]
  Commands:
    init    Initialize config
    run     Run the pipeline
  ```
- **API service**: wireframe = OpenAPI / GraphQL schema + example request/response
- **Library**: wireframe = public API signature + usage example
- **Pipeline**: wireframe = DAG diagram (Mermaid)

Spec ต้องครอบคลุม:
- Input format / validation
- Output format / schema
- Error message / exit code
- Progress indicator (long-running)
- Logging level + format
- Help text / man page

## Architecture defaults (suggest)

| Area | Common choice | When |
|--|--|--|
| Language | Go / Python / Rust / Node / Java | depends on perf + team |
| Framework | depends on type — FastAPI / Express / Gin / Actix | — |
| Config | YAML / TOML / env + 12-factor | — |
| Logging | structured (zap / pino / structlog) | — |
| Metrics | Prometheus / OpenTelemetry | — |
| Queue | Kafka / NATS / SQS / Redis Streams | — |
| Scheduler | cron / Airflow / Temporal | — |
| Container | Docker + multi-stage | — |
| Orchestration | Kubernetes / Nomad / ECS | — |

## QA-specific

- **Unit test** coverage ≥ 80% (suggest)
- **Integration test**: test กับ real dependency (DB, queue) ใน docker-compose
- **Contract test**: pact / schema test
- **Chaos test** (สำหรับ critical service): inject latency, error, partition
- **Load test**: k6 / vegeta — establish baseline + regression detect
- **Smoke test**: post-deploy 1 minute critical path

## Security-specific

- **Service-to-service**: mTLS หรือ short-lived token (JWT / SPIFFE)
- **Container**:
  - Non-root user
  - Read-only root filesystem
  - Distroless / Alpine base
  - Image scan (trivy / grype)
- **Secret**:
  - ห้าม hardcode
  - ใช้ Vault / AWS Secrets Manager / sealed-secrets
- **Supply chain**:
  - SBOM (Software Bill of Materials)
  - Sign image (cosign)
  - Verify dependency signature
- **Data pipeline**:
  - Encrypt in transit + rest
  - Tokenize PII before downstream
  - Retention + auto-delete
- **API**:
  - Rate limit per consumer
  - Quota
  - mTLS หรือ API key + rotation

## Observability baseline

- **Logs**: structured JSON, level (debug/info/warn/error/fatal), trace ID
- **Metrics**: RED (Rate, Error, Duration) + USE (Utilization, Saturation, Errors)
- **Traces**: OpenTelemetry, sampling 1-10%
- **Alerts**:
  - Error rate spike
  - Latency p95 > SLO
  - Resource exhausted
  - Dependency down

## Deployment

- **GitOps**: ArgoCD / Flux
- **Strategy**: rolling / blue-green / canary
- **Rollback**: automatic on SLO breach
- **Migration**: separate from app deploy (run before)
