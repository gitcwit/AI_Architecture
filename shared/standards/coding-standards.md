# Coding Standards (Cross-language baseline)

> Baseline สำหรับทุก project — ภาษาเฉพาะ override ใน `03-development/docs/style-guide.md`

## Naming

- **Variable / function:** verb + noun, descriptive (`getUserById`, `isActive`)
- **Class / type:** PascalCase, noun (`UserRepository`, `OrderState`)
- **Constant:** SCREAMING_SNAKE (`MAX_RETRY_COUNT`)
- **File:** kebab-case (`user-service.ts`) หรือ snake_case ตามภาษา
- **No abbreviation** ที่ไม่ standard (`usr`, `cfg`) — เขียนเต็ม
- **Boolean:** prefix `is`, `has`, `should`, `can` (`isAdmin`, `canEdit`)

## Functions

- **Single responsibility** — ทำงานเดียว
- **Length** — ≤ 50 บรรทัด (soft limit) ถ้าเกินสะสม → refactor
- **Args** — ≤ 4 ตัว ถ้าเกิน → wrap ใน object
- **Pure** — ถ้าทำได้ (input → output, no side effect)
- **Return early** — guard clause แทน nested if

## Comments

- **Default = ไม่เขียน** — ใช้ naming + structure อธิบายแทน
- เขียนเฉพาะ "WHY" ที่ไม่ obvious:
  - Workaround สำหรับ bug ที่ใหม่กว่า
  - Constraint ทางธุรกิจ
  - Performance hack ที่จำเป็น
- **ห้าม** comment "WHAT" (`// increment counter`)
- **ห้าม** TODO ที่ไม่มี ticket id (`// TODO: fix later` → `// TODO(STORY-123)`)

## Error Handling

- **Fail fast** — validate input ที่ boundary
- **Don't swallow** — log + rethrow หรือ wrap with context
- **Specific error type** — ไม่ throw string / generic Error
- **No empty catch** — catch ต้อง do something
- **Boundary** — validate ที่ external boundary (API, file, env), ภายใน trust กัน

## Logging

- **Structured** — JSON, ไม่ใช่ free-text
- **Level**:
  - `error` — system broken, alert
  - `warn` — degraded, investigate
  - `info` — important event (login, payment, deploy)
  - `debug` — detail (off in prod)
- **Context** — correlation id, user id (hash), request path
- **No PII** — ไม่ log password, token, full email/phone

## Test

- **Arrange / Act / Assert** structure
- **Test name** descriptive: `should_<expected>_when_<condition>`
- **One concept per test**
- **No order dependency** — test ใดก็รันก่อนได้
- **No flaky** — ถ้า flaky = fix หรือ delete, ไม่มี middle ground
- **Coverage**: 80% line coverage target (suggest), critical path 100%

## Commits

Conventional Commits:
```
feat(scope): subject (TICKET-ID)
fix(scope): subject (TICKET-ID)
chore(scope): subject
docs(scope): subject
test(scope): subject
refactor(scope): subject
```

- Subject ≤ 72 chars
- Body explain WHY (ไม่ใช่ WHAT — diff อธิบายอยู่แล้ว)
- Reference ticket ID

## Code Review

### Reviewer
- ตอบ < 24h
- Approve / Request changes / Comment — ระบุชัด
- Comment style:
  - `nit:` minor, optional
  - `suggestion:` แนะนำแต่ไม่ block
  - `issue:` ต้องแก้
  - `question:` อยากเข้าใจ ไม่ block
  - `praise:` ดีมาก (เขียนได้!)

### Author
- PR ขนาด ≤ 400 lines diff (suggest) — เกินแยก PR
- Self-review diff ก่อน request review
- Reply ทุก comment (แก้ / explain / disagree)
- Squash + meaningful merge commit

## Dependency

- **Pinned** — exact version หรือ lock file commit
- **Audit** ก่อน add (vuln, license, maintenance)
- **Justify** ถ้า lib ใหม่ < 1k stars หรือ < 1 year
- **Update cadence**: dependabot/renovate auto-PR

## Security (อ้าง `security-checklist.md`)

- ห้าม commit secret
- Validate input ที่ boundary
- Encode output (XSS prevention)
- Parameterized query (SQL injection prevention)
- Authn + authz ทุก endpoint

## Performance

- Don't optimize ก่อน profile
- Big-O awareness สำหรับ loop / collection
- N+1 query — eager load หรือ dataloader
- Cache ที่ obvious (read-heavy, expensive)
