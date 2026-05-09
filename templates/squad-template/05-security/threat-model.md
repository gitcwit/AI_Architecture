# Threat Model

> Owned by: Security Engineer agent
> Method: STRIDE
> Updated: <YYYY-MM-DD>

## 1. System Overview

อ้าง `02-design/architecture/system-design.md` — สรุปสั้น 3-5 บรรทัด

## 2. Trust Boundaries

| Boundary | From | To | Control |
|--|--|--|--|
| Internet → API | User | API Gateway | TLS 1.3, WAF, rate limit |
| API → Service | Gateway | Internal services | mTLS / VPC |
| Service → DB | Service | Database | TLS, IAM auth |
| Service → External | Service | 3rd-party API | TLS, secret in vault |

## 3. Data Inventory (sensitive)

| Field | Classification | Storage | Encryption (rest) | Encryption (transit) | Retention |
|--|--|--|--|--|--|
| email | PII | DB | KMS | TLS | account lifetime |
| password | secret | DB | bcrypt | TLS | account lifetime |
| ... | ... | ... | ... | ... | ... |

## 4. STRIDE per Component

### Component: Auth Service

| Threat | Risk | Existing Control | Residual | Action / Finding |
|--|--|--|--|--|
| **S**poofing | High | password + MFA | Low | OK |
| **T**ampering | High | JWT signature | Low | OK |
| **R**epudiation | Med | audit log | Low | OK |
| **I**nfo Disclosure | Critical | bcrypt + no password log | Low | OK |
| **D**oS | High | rate limit | Med | Add CAPTCHA — SEC-006 |
| **E**oP | Critical | RBAC | Low | OK |

### Component: <Service B>

(ทำซ้ำ table ข้างบน)

## 5. Attack Surface Summary

- Public endpoints: ...
- Authenticated endpoints: ...
- Admin endpoints: ...
- 3rd-party integration: ...
- Webhook/inbound: ...

## 6. Known Risks Accepted

| Risk | Owner | Acceptance Date | Revisit |
|--|--|--|--|
| ... | PO | YYYY-MM-DD | next quarter |

## 7. Findings Index

อ้าง `findings/SEC-XXX.md` — list open findings เรียงตาม severity
