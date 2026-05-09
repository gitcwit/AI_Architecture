# Security Review Checklist

> รัน checklist นี้ใน security review ทุก sprint
> Source of truth: `../../../shared/standards/security-checklist.md` — ที่นี่ override / extend ได้ตาม project

## Per-Sprint Checklist

### Input & Output
- [ ] ทุก endpoint validate input ด้วย schema (zod / joi / pydantic)
- [ ] Output sanitize / encode ก่อน render (XSS prevention)
- [ ] File upload: validate type, size, scan malware

### AuthN
- [ ] Endpoint protected ทั้งหมด require token (ยกเว้น whitelist เช่น /health)
- [ ] Password hash: bcrypt (cost ≥ 12) หรือ argon2id
- [ ] Session: HttpOnly + Secure + SameSite=Lax/Strict cookie
- [ ] Token expiry ≤ 15 min (access), refresh rotation

### AuthZ
- [ ] ทุก resource access check ownership / role
- [ ] No IDOR — ไม่เชื่อ id จาก client โดยไม่ check
- [ ] Admin endpoint check role server-side (ไม่ใช่ UI hide)

### Secrets
- [ ] No hardcoded secret (gitleaks scan clean)
- [ ] Secret อยู่ใน vault / env / KMS
- [ ] Secret rotation policy ระบุไว้

### Crypto
- [ ] ไม่ใช้ MD5 / SHA1 / DES
- [ ] ใช้ random ที่ secure (ไม่ใช่ Math.random สำหรับ token)
- [ ] TLS 1.2+ enforced

### Logging
- [ ] ไม่ log password / token / full PII
- [ ] Log มี correlation id
- [ ] Audit log สำหรับ sensitive action (login, role change, data export)

### Error Handling
- [ ] ไม่ leak stack trace ใน production response
- [ ] Generic error message สำหรับ auth failure (ไม่บอกว่า "user ไม่มี" vs "password ผิด")

### Network
- [ ] CORS whitelist (ไม่ใช้ `*` กับ credentials)
- [ ] Security headers: HSTS, CSP, X-Frame-Options, X-Content-Type-Options
- [ ] Rate limit on login, password reset, expensive op

### Dependency
- [ ] `npm audit` / `pip-audit` / `cargo audit` clean (no high+ vuln)
- [ ] Lockfile committed
- [ ] License audit (no GPL ถ้า project ปิด source)

### Data
- [ ] PII encrypted at rest
- [ ] Backup encrypted + access controlled
- [ ] Retention policy ระบุ + automatic delete
- [ ] PII masking/redaction ใน log

### Compliance (ถ้าเกี่ยว)
- [ ] GDPR: consent, right to delete, data export
- [ ] PDPA (TH): consent, data subject rights
- [ ] HIPAA: encryption, audit, BAA
- [ ] SOC2: control, evidence

## Per-PR Quick Check

- [ ] Diff ไม่มี secret
- [ ] New endpoint มี auth + authz
- [ ] New input validate
- [ ] New external call ใช้ vault secret
- [ ] New dependency check vuln + license
