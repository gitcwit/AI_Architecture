---
description: Run sprint planning ceremony — PO grooms backlog, Architect checks feasibility, Dev estimates, team commits to sprint goal
argument-hint: <project-name> <sprint-number>
---

# /sprint-plan

รัน Sprint Planning ceremony สำหรับ project ตาม Scrum framework

## Arguments

- `$1` = project name (ใต้ `projects/`)
- `$2` = sprint number (เลข) — ถ้าไม่ระบุ ดึงจาก `.squad-meta.yml > current_sprint + 1`

## Pre-conditions

- `projects/$1/` ต้องมีอยู่
- ถ้า sprint > 1: ต้องมี `sprints/sprint-(N-1)/retro.md` แล้ว (เพื่อนำ action item มาใช้)

## Steps

1. **Setup sprint folder**
   - สร้าง `projects/$1/sprints/sprint-$2/` จาก template
   - update `.squad-meta.yml > current_sprint = $2`

2. **Invoke `product-owner` agent**
   ขอให้ทำ:
   - อ่าน `01-product/backlog.md` → top stories
   - คัด story ที่ "Ready" (DoR ผ่าน) ตาม priority
   - เสนอ sprint goal (1 ประโยค)
   - ระบุ stories ที่จะเข้า sprint + story points รวม
   - บันทึกที่ `sprints/sprint-$2/planning.md` section "Proposed"

3. **Invoke `architect` agent (parallel กับ #4)**
   ขอให้ทำ:
   - Review proposed stories
   - Flag story ที่มี architectural risk / unknown
   - ระบุ ADR ที่ต้องเขียนใน sprint นี้
   - เพิ่มใน planning.md section "Architecture Notes"

4. **Invoke `developer` agent (parallel กับ #3)**
   ขอให้ทำ:
   - Estimate story points (compare กับ similar story ก่อนหน้า)
   - Flag dependency / blocker
   - คาดการณ์ capacity (ถ้าระบุ team size + sprint length)
   - เพิ่มใน planning.md section "Dev Estimate"

5. **Invoke `security-engineer` agent**
   ขอให้ทำ:
   - Flag story ที่ต้อง security review (data, auth, external integration)
   - ระบุ threat model update ที่ต้องทำ
   - เพิ่มใน planning.md section "Security Scope"

6. **Invoke `qa-engineer` agent**
   ขอให้ทำ:
   - Plan test scope สำหรับ stories ที่เข้า sprint
   - ระบุ regression area ที่ต้อง cover
   - เพิ่มใน planning.md section "QA Scope"

7. **Finalize**
   - สรุป section "Sprint Commitment" ใน planning.md
   - แสดง risk + dependency กลับให้ user
   - ถามยืนยัน: "Commit sprint goal นี้?"
   - ถ้า user OK → mark planning.md status = `committed`

## Output: `sprints/sprint-$2/planning.md`

```markdown
# Sprint $2 Planning

**Date:** YYYY-MM-DD
**Sprint length:** 2 weeks (DD MMM – DD MMM)
**Status:** Proposed / Committed

## Sprint Goal

<1 ประโยค ที่ user สามารถ demo ได้จบ sprint>

## Committed Stories

| Story | Points | Owner | Risk |
|--|--|--|--|
| STORY-001 | 5 | Dev | low |
| STORY-002 | 8 | Dev | med (new lib) |
| ... | | | |

**Total Points:** XX
**Capacity:** XX (Y devs × Z days)

## Architecture Notes

- ต้องเขียน ADR-003 (caching strategy) ก่อน STORY-002

## Security Scope

- STORY-001 มี PII → security review required
- Threat model update: add /payment endpoint

## QA Scope

- New TC: TC-001..TC-008
- Regression: auth flow (sprint-2 critical path)

## Dependencies & Blockers

- STORY-002 รอ vendor API key (Tom กำลัง follow)

## Risks

- ทีมขาด 2 วันต้น sprint (holiday) → ลด capacity 20%

## Sign-off

- [x] PO
- [x] Architect
- [x] Dev (lead)
- [x] QA
- [x] Security
```
