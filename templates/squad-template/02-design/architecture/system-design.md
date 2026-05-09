# System Design

> Owned by: Architect agent
> Updated: <YYYY-MM-DD>

## 1. Context (C4 Level 1)

```mermaid
graph LR
    User((User))
    System[<<System>>]
    Ext1[External Auth]
    Ext2[Payment Gateway]

    User --> System
    System --> Ext1
    System --> Ext2
```

## 2. Containers (C4 Level 2)

```mermaid
graph TB
    subgraph Client
      Web[Web App]
      Mobile[Mobile App]
    end
    subgraph Server
      API[API Gateway]
      Svc1[Service A]
      Svc2[Service B]
    end
    DB[(PostgreSQL)]
    Cache[(Redis)]

    Web --> API
    Mobile --> API
    API --> Svc1
    API --> Svc2
    Svc1 --> DB
    Svc1 --> Cache
    Svc2 --> DB
```

## 3. Components

| Component | Responsibility | Owns Data | Talks To |
|--|--|--|--|
| ... | ... | ... | ... |

## 4. Data Flow (sensitive paths)

(สำหรับ paths ที่กระทบ Security — link ไปที่ `05-security/threat-model.md`)

## 5. Non-Functional Requirements

| Aspect | Target | Measure |
|--|--|--|
| Availability | 99.9% | uptime monitor |
| API p95 latency | < 200ms | APM |
| Throughput | 1k RPS | load test |
| Recovery (RPO/RTO) | 1h / 4h | backup drill |

## 6. Cross-cutting Concerns

| Concern | Approach |
|--|--|
| Logging | structured JSON, correlation ID |
| Metrics | Prometheus + Grafana |
| Tracing | OpenTelemetry |
| AuthN | JWT (RS256), 15min access + 7d refresh |
| AuthZ | RBAC, row-level filter |
| Error format | RFC 7807 Problem Details |
| Config | env var via .env (dev), Vault (prod) |
| Secret | KMS / Vault, no hardcoded |
| Versioning | API: URL `/v1/`, Lib: SemVer |

## 7. Deployment Topology

| Env | Region | Infra | Notes |
|--|--|--|--|
| dev | ap-southeast-1 | k8s (1 node) | shared |
| staging | ap-southeast-1 | k8s (3 nodes) | per-PR namespace |
| prod | ap-southeast-1 + ap-northeast-1 | k8s HA | active-passive |

## 8. Open Questions

- [ ] ...

## 9. ADR Index

อ้าง `adr/` — list ADR สำคัญที่ scope ของ design นี้
