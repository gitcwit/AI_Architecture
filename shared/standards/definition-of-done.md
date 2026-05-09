# Definition of Ready & Done

> Baseline ของทุก squad — แต่ละ project override ได้ใน `00-charter/team-agreement.md`

## Definition of Ready (DoR)

Story พร้อมเข้า sprint เมื่อ:

### Product (PO)
- [ ] User story format ครบ (As a / I want / So that)
- [ ] Acceptance criteria เขียน Given/When/Then ชัดเจน
- [ ] Out of scope ระบุชัด
- [ ] Priority + epic linkage
- [ ] Story points estimated โดย Dev

### Design (UX, ถ้า user-facing)
- [ ] Wireframe approved
- [ ] State ทุก component spec ครบ
- [ ] Copy + error message ระบุ
- [ ] a11y requirement ระบุ

### Architecture
- [ ] Architect ประเมิน feasibility
- [ ] ADR ที่จำเป็น draft แล้ว (อย่างน้อย proposed)
- [ ] API contract / data model draft

### Security
- [ ] Security flag ใน story ตอบครบ (PII / auth / external)
- [ ] ถ้ามี new attack surface → threat model entry exists

### Dev
- [ ] Dependency ระบุครบ (technical + story dependency)
- [ ] No blocker open

---

## Definition of Done (DoD)

Story Done เมื่อ:

### Code (Dev)
- [ ] AC ทุกข้อ implement ครบ
- [ ] Unit test เขียน + pass (cover happy + edge case)
- [ ] Integration test ที่จำเป็น
- [ ] Lint, type-check, build pass (no warning)
- [ ] Self-tested (golden path + edge case)
- [ ] Code review approved (อย่างน้อย 1 reviewer + Architect ถ้าแตะ architecture)
- [ ] PR description: link story, AC checklist, screenshot/video, breaking change note
- [ ] CHANGELOG entry (ถ้า user-visible)
- [ ] Merged to `main`

### QA
- [ ] Test plan ครอบคลุม AC ทุกข้อ
- [ ] Test cases run + pass (P0/P1 100%)
- [ ] Edge case + negative test ผ่าน
- [ ] a11y check (ถ้ามี UI)
- [ ] Regression suite pass
- [ ] Bug ที่ open: 0 Blocker, 0 Critical, < 3 Major (PO accept)

### Security
- [ ] Security checklist ผ่าน (อ้าง `security-checklist.md`)
- [ ] 0 Critical, 0 High open finding
- [ ] Dependency scan clean
- [ ] Secret scan clean

### Documentation
- [ ] README updated (ถ้ามี user-facing change)
- [ ] API docs updated (ถ้า API เปลี่ยน)
- [ ] ADR for major decision

### Deployment
- [ ] Deploy success ใน staging
- [ ] Smoke test pass post-deploy
- [ ] Rollback plan documented
- [ ] Feature flag config (ถ้าใช้)

### Acceptance
- [ ] PO accept (sprint review)
- [ ] Stakeholder sign-off (ถ้าจำเป็น)
