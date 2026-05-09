---
description: Run sprint retrospective — agents reflect on what went well, what didn't, and action items for improvement
argument-hint: <project-name> <sprint-number>
---

# /retro

รัน Sprint Retrospective หลัง sprint review จบ

## Arguments

- `$1` = project name
- `$2` = sprint number (เพิ่งจบ)

## Pre-conditions

- `sprints/sprint-$2/review.md` status = `closed`

## Steps

1. **Setup retro file**
   - สร้าง `sprints/sprint-$2/retro.md` จาก template

2. **Each agent self-reflect (parallel)**
   เรียก agent ทั้ง 6 ตัว parallel ขอ:
   - **What went well** (2-3 ข้อ)
   - **What didn't go well** (2-3 ข้อ)
   - **What to try next sprint** (1-2 actionable)
   
   อ้างอิงจาก:
   - `sprints/sprint-$2/planning.md` (commitment)
   - `sprints/sprint-$2/review.md` (outcome)
   - `sprints/sprint-$2/standup.md` (blockers)
   - findings/bugs ที่เกิดใน sprint

3. **Aggregate & cluster**
   รวมจุดที่ซ้ำกันจากหลาย agent → cluster theme เช่น:
   - "Communication gap" (ถ้า PO + Dev บ่นเรื่อง spec ไม่ชัด)
   - "Test data flaky" (ถ้า QA + Dev บ่น)

4. **Action items**
   แต่ละ action ระบุ:
   - Owner (agent)
   - Due (sprint ไหน)
   - Success criteria

5. **Update shared retrospectives**
   - ถ้ามี learning ที่กระทบ cross-project → append เข้า `shared/retrospectives/<theme>.md`
   - เช่น "PII handling — เพิ่ม checklist ใน security baseline"

6. **Update standards (ถ้ามี)**
   - ถ้า retro นำไปสู่ rule ใหม่ → update `shared/standards/`
   - ถ้าเป็น team rule เฉพาะ project → update `00-charter/team-agreement.md`

## Output: `sprints/sprint-$2/retro.md`

```markdown
# Sprint $2 Retrospective

**Date:** YYYY-MM-DD
**Facilitator:** (rotating)

## Format

4Ls (Liked / Learned / Lacked / Longed-for) — หรือ Start/Stop/Continue

## What Went Well

- (PO) Backlog refined ก่อน planning → planning ชั่วโมงเดียวจบ
- (Dev) ADR-003 (caching) ตัดสินใจชัด → ไม่มี bikeshedding
- (QA) Test automation framework ใช้งานได้แล้ว → save manual 4h
- ...

## What Didn't Go Well

- (UX → Dev handoff) Spec ขาด empty state → Dev ต้องถามกลาง sprint × 3 ครั้ง
- (Security) Threat model update ช้า → review รอบสอง near deadline
- (QA) Test data ใน staging โดน reset โดยทีมอื่น
- ...

## Themes (clustered)

1. **Handoff completeness** — UX, Dev, QA agree ว่า empty state, error state, loading state ต้องอยู่ใน wireframe เสมอ
2. **Test environment isolation** — staging ใช้ร่วมหลายทีม ไม่เสถียร
3. **Security shift-left** — ต้องเริ่ม threat modeling ตั้งแต่ planning

## Action Items

| # | Action | Owner | Due | Success Criteria |
|--|--|--|--|--|
| A1 | เพิ่ม "states checklist" ใน wireframe template | UX | sprint-$2+1 | template มี checklist; PO accept |
| A2 | สร้าง test env แยก (per-squad namespace) | Dev | sprint-$2+2 | env up; QA ใช้ได้ |
| A3 | Security เข้าร่วม sprint planning ทุกครั้ง | Security | sprint-$2+1 | attend + flag scope |

## Cross-project Learnings

→ Append to `shared/retrospectives/handoff-checklist.md`

## Carry-over

- Action จาก retro ก่อนหน้า ที่ยังไม่จบ:
  - (sprint-$2-1) "Add code coverage gate to CI" — IN PROGRESS, due sprint-$2+1
```
