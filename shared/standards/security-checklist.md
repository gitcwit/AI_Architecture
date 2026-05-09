# Security Checklist (Baseline)

> Baseline สำหรับทุก project — `05-security/security-review/checklist.md` ใน project ใช้เป็น override / extend

## OWASP Top 10 (2021) Mapping

| # | Category | Key Check |
|--|--|--|
| A01 | Broken Access Control | RBAC, IDOR test, principle of least privilege |
| A02 | Cryptographic Failures | TLS 1.2+, strong hash (bcrypt/argon2), no MD5/SHA1 |
| A03 | Injection | Parameterized query, input validation (zod/joi/pydantic) |
| A04 | Insecure Design | Threat model, secure SDLC, design review |
| A05 | Security Misconfig | Hardened headers, no default cred, env separation |
| A06 | Vulnerable Components | npm audit / pip-audit, SBOM, dependabot |
| A07 | Auth Failures | MFA, rate limit, session expiry, no enum |
| A08 | Data Integrity Failures | CI signing, SRI, secure deserialization |
| A09 | Logging & Monitoring | Audit log, no PII in log, alert on anomaly |
| A10 | SSRF | URL allowlist, no user-controlled outbound |

## Pre-commit (Dev)

- [ ] No secret (gitleaks pre-commit hook)
- [ ] Lint security rules (eslint-plugin-security / bandit / gosec)
- [ ] No `eval`, `dangerouslySetInnerHTML` ที่ไม่ sanitize

## Per-PR

- [ ] Diff ไม่มี secret
- [ ] New endpoint มี auth + authz
- [ ] New input มี validation
- [ ] New SQL ใช้ parameterized
- [ ] New external HTTP call: TLS, timeout, secret จาก vault
- [ ] New dependency: vuln scan + license check
- [ ] Logging ไม่มี PII

## Per-Sprint (Security agent review)

อ้าง `templates/squad-template/05-security/security-review/checklist.md` — ครบทุก section

## Per-Release

- [ ] Penetration test (สำหรับ external-facing app, frequency ตาม risk)
- [ ] Compliance audit (ตาม regulation)
- [ ] DR drill (backup restore, failover)
- [ ] Incident response runbook updated
- [ ] On-call rotation confirmed

## Sensitive Data Classification

| Class | Examples | Storage | Encryption | Access |
|--|--|--|--|--|
| Public | marketing copy | any | optional | anyone |
| Internal | architecture docs | git/wiki | optional | employees |
| Confidential | customer email, phone | DB | rest + transit | role-based |
| Restricted | password, token, SSN, card | secure DB / vault | rest + transit + at-use | minimum role + audit |

## Secret Management

- **Source of truth**: Vault / AWS Secrets Manager / sealed-secrets / 1Password
- **Rotation**:
  - DB password: 90 days
  - API key: 90 days (or per vendor policy)
  - Token signing key: 180 days (with grace period)
- **Detection**: gitleaks in CI + pre-commit
- **Incident**: leak detected → rotate immediately + audit access

## Incident Response (Outline)

1. **Detect** — alert / report
2. **Contain** — isolate (revoke key, block IP, take service offline)
3. **Assess** — scope (data, users, duration)
4. **Eradicate** — fix root cause
5. **Recover** — restore service
6. **Postmortem** — within 5 days, blameless

## Compliance Quick Reference

### GDPR / PDPA (similar)
- Lawful basis (consent / contract / legitimate interest)
- Data subject rights: access, rectify, delete, portable
- DPA with sub-processor
- Breach notification ≤ 72h
- DPO (if scale requires)

### HIPAA
- BAA with vendor
- Encryption (rest + transit)
- Access audit log
- Minimum necessary access
- Breach notification ≤ 60d

### SOC2
- Trust criteria: Security (mandatory) + others (Availability, Confidentiality, Processing Integrity, Privacy)
- Continuous monitoring
- Evidence collection
- Annual audit
