# Handoff Protocol

> รายละเอียด protocol สำหรับ handoff ระหว่าง agent — เสริม `/handoff` slash command

## Principle

1. **Pull, ไม่ใช่ push** — receiver ตรวจ input ครบก่อน accept
2. **Explicit > implicit** — ทุก handoff มี artifact + acknowledge
3. **No silent assumption** — ถามก่อน assume
4. **Trace** — ทุก handoff log → audit ได้

## Valid Handoff Matrix

```
        →PO   →UX   →Arch  →Dev   →QA   →Sec
PO              ✓     ✓     ✓     ✓     ✓
UX       —            (✓)*  ✓     —     —
Arch     ✓     —            ✓     —     ✓
Dev      —     —     ✓             ✓     ✓
QA       —     —     —     ✓             ✓
Sec      —     —     ✓     ✓     —     
```

\* UX → Arch: เฉพาะ raise UI constraint ที่กระทบ tech (ไม่ใช่ formal handoff)

## Handoff Templates per Pair

### PO → UX
```yaml
when: story refined + DoR ผ่าน + มี UI element
input_to_check:
  - story exists with AC
  - persona ระบุ
  - business intent ชัด
output_expected:
  - WF-XXX wireframe + spec
  - FLOW-XXX (ถ้าครอบหลาย screen)
sla: 2 sprint days (typical story)
```

### PO → Architect
```yaml
when: story มี technical complexity / NFR / integration
input_to_check:
  - story exists with AC
  - NFR ระบุ (latency, scale, integration)
output_expected:
  - feasibility assessment
  - ADR (ถ้ามี decision สำคัญ)
  - API contract / data model update
  - revised estimate (ถ้าต่างจาก original)
sla: 1-3 sprint days
```

### PO → Dev (rare, only for non-UI tech story)
```yaml
when: tech debt / refactor / spike — no UI
input_to_check: story + AC + done criteria
output_expected: code + tests + docs update
```

### PO → QA
```yaml
when: story enter sprint
input_to_check: story has AC
output_expected:
  - test plan / test cases (parallel กับ Dev)
sla: 1 sprint day
```

### PO → Security
```yaml
when: story flagged (PII / auth / data / external)
input_to_check: security flag answered
output_expected:
  - security review notes
  - threat model update entry
sla: 1-2 sprint days
```

### UX → Dev
```yaml
when: wireframe approved (PO sign-off)
input_to_check:
  - WF-XXX status = Approved
  - all states spec'd (idle/hover/.../empty/error)
  - copy + a11y ระบุ
output_expected: implementation matching spec
sla: depend on story size
```

### Architect → Dev
```yaml
when: ADR accepted + system-design updated
input_to_check:
  - ADR status = Accepted
  - system-design ระบุ component boundary
  - API contract published
output_expected: implementation matching architecture
sla: depend on story size
```

### Architect → Security
```yaml
when: high-level design + new attack surface
input_to_check:
  - data flow diagram clear
  - trust boundary ระบุ
output_expected:
  - threat model update
  - control gap finding (ถ้ามี)
sla: 1-2 sprint days
```

### Dev → QA
```yaml
when: implementation done + self-test pass
input_to_check:
  - branch / PR exists
  - dev-notes.md updated (test data, env, known limit)
  - all AC implemented (Dev claim)
  - lint/test/build pass in CI
output_expected:
  - test execution result
  - bug report (ถ้ามี)
  - verification of fix
sla: 1-3 sprint days (เลขขึ้นกับ test count)
```

### Dev → Security
```yaml
when: PR แตะ auth / data / new external integration / new dependency
input_to_check:
  - PR description ระบุ change
  - threat model relevant section reviewed
output_expected:
  - security review verdict
  - finding (ถ้ามี)
sla: 1-2 sprint days
```

### Dev → Architect
```yaml
when: implementation reveal architecture concern
input_to_check: code branch + concern description
output_expected:
  - decision (proceed / refactor / new ADR)
sla: same day for blocker
```

### QA → Dev
```yaml
when: bug found
input_to_check:
  - BUG-XXX file complete (steps, expected, actual, env, evidence)
output_expected:
  - root cause
  - fix in branch
  - regression test added
sla: severity-based
  - Blocker: same day
  - Critical: 1 day
  - Major: 2 days
  - Minor: next sprint
  - Trivial: backlog
```

### QA → Security
```yaml
when: QA suspect vuln (e.g., unexpected behavior with auth/data)
input_to_check: scenario + reproduction
output_expected:
  - confirm / reject vuln
  - finding (ถ้า confirmed)
```

### Security → Dev
```yaml
when: vuln finding produced
input_to_check:
  - SEC-XXX file complete (location, severity, recommended fix)
output_expected:
  - fix
  - regression test
  - re-verification
sla: severity-based
  - Critical: stop other work, same day
  - High: < 3 days
  - Medium: < sprint
  - Low: next 2 sprints
```

### Security → Architect
```yaml
when: control gap that needs architecture change
output_expected: new ADR + design update
```

### → PO (review handoff)
```yaml
when: implementation + qa + security all done
who can: Dev, QA, Security collectively
input_to_check:
  - all AC implemented
  - QA pass
  - 0 Critical/High security
output_expected:
  - acceptance decision (Accept/Reject/Partial)
sla: same sprint review
```

## Handoff Quality Bar

ก่อน hand off ผู้ส่งต้องตรวจ:
- [ ] Artifact หาเจอ (path ระบุ)
- [ ] Status field updated
- [ ] Cross-link complete (story ↔ wireframe ↔ ADR ↔ code ↔ test ↔ finding)
- [ ] Outstanding question logged (ไม่ปกปิด)

ก่อน accept ผู้รับต้องตรวจ:
- [ ] Input ครบตาม "input_to_check"
- [ ] เข้าใจ scope
- [ ] ไม่มี blocker ทันที (ถ้ามี → reject + ขอ info เพิ่ม)

## Anti-pattern

- ❌ "ส่งให้ดูหน่อย" โดยไม่มี artifact → reject
- ❌ Handoff ข้าม role (Dev → PO) → reject, ต้องผ่าน QA
- ❌ Verbal handoff ไม่บันทึก → ทุก handoff ต้องบันทึก
- ❌ "ทำต่อก่อน เดี๋ยวมาเขียน spec ทีหลัง" → spec มาก่อน work
