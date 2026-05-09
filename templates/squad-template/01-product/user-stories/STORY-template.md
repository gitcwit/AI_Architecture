# STORY-XXX: <ชื่อสั้น descriptive>

**Epic:** EPIC-XXX
**Created:** YYYY-MM-DD
**Status:** Draft / Refined / Ready / In Sprint / Done / Rejected
**Priority:** P0 / P1 / P2 / P3
**Story Points:** 1 / 2 / 3 / 5 / 8 / 13
**Sprint:** —

---

## Story

**As a** <persona>
**I want** <capability>
**So that** <business value>

## Background / Context

ทำไมเรื่องนี้ถึงสำคัญตอนนี้ — link to research, support ticket, metric, stakeholder request

## Acceptance Criteria

### AC-1: <สั้น>
- **Given** <context>
- **When** <action>
- **Then** <result>

### AC-2: <สั้น>
- **Given** ...
- **When** ...
- **Then** ...

### AC-3: ...

## Out of Scope

- ❌ <สิ่งที่ "ไม่" รวมใน story นี้>
- ❌ ...

## Dependencies

- Blocked by: STORY-XXX, ADR-XXX
- Blocks: STORY-YYY

## Handoff Notes

### For UX
- <persona ใช้ device อะไร, screen flow ที่คาดหวัง>

### For Architect
- <NFR: latency, throughput, integration point>

### For Dev
- <hint จาก PO/Architect — แต่อย่า prescribe implementation>

### For QA
- <test scenario สำคัญ, edge case ที่ห่วง>

### For Security
- [ ] กระทบ PII? (ระบุ field)
- [ ] กระทบ auth/authz?
- [ ] เรียก external service?
- [ ] เก็บ/ส่งข้อมูล sensitive?

## Definition of Ready Checklist

- [ ] AC ระบุชัด (Given/When/Then)
- [ ] Out of scope ระบุชัด
- [ ] Dependency ระบุครบ
- [ ] Estimable (Dev confirm)
- [ ] Testable (QA confirm)
- [ ] Security flag ตอบครบ

## Links

- Wireframe: `02-design/ux/wireframes/WF-XXX.md`
- ADR: `02-design/architecture/adr/ADR-XXX.md`
- Test cases: `04-qa/test-cases/TC-XXX.md`
- Implementation: `03-development/...` หรือ branch `feat/STORY-XXX`
