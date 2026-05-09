---
description: Run sprint review — demo completed stories, PO accepts/rejects, capture stakeholder feedback
argument-hint: <project-name> <sprint-number>
---

# /sprint-review

รัน Sprint Review (demo + acceptance) สำหรับ project

## Arguments

- `$1` = project name
- `$2` = sprint number

## Pre-conditions

- `sprints/sprint-$2/planning.md` status = `committed`
- Dev hand off เสร็จ (`03-development/` มี code ของ stories)
- QA test result พร้อม (`04-qa/test-results/sprint-$2-results.md`)
- Security review พร้อม (`05-security/security-review/sprint-$2-review.md`)

## Steps

1. **Collect status — invoke `developer` agent**
   - List stories ที่ implement เสร็จ (link branch/PR)
   - List stories ที่ "in progress" หรือ "not started"
   - บันทึกที่ `sprints/sprint-$2/review.md` section "Implementation Status"

2. **Collect QA results — invoke `qa-engineer` agent**
   - Test coverage: TC pass / fail / blocked
   - Open bug: count + severity
   - Regression status
   - บันทึก section "QA Results"

3. **Collect security status — invoke `security-engineer` agent**
   - Findings: Critical / High / Medium / Low (open)
   - Threat model updates
   - Compliance status
   - บันทึก section "Security Status"

4. **PO acceptance — invoke `product-owner` agent**
   สำหรับแต่ละ committed story:
   - Match กับ AC
   - Decision: `Accepted` / `Rejected` / `Partial`
   - ถ้า Rejected/Partial: เหตุผล + นำกลับ backlog
   - บันทึก section "Acceptance"

5. **Demo script — invoke `ux-designer` agent**
   - เขียน demo script ตาม user flow ของ accepted stories
   - ลำดับ click/action ที่จะแสดง stakeholder
   - บันทึก section "Demo Script"

6. **Velocity & burn**
   - คำนวณ velocity จริง (sum points ของ Accepted)
   - Compare planned vs actual
   - Update `01-product/velocity.md`

7. **Stakeholder feedback (manual input)**
   - Section "Stakeholder Feedback" — ให้ user fill
   - PO agent ช่วยแปลง feedback → backlog item ใหม่ (ถ้ามี)

8. **Close sprint**
   - mark review.md status = `closed`
   - ขั้นต่อไป: `/retro $1 $2`

## Output: `sprints/sprint-$2/review.md`

```markdown
# Sprint $2 Review

**Date:** YYYY-MM-DD
**Attendees:** PO, UX, Architect, Dev, QA, Security, Stakeholders
**Status:** Closed

## Sprint Goal Recap

<goal จาก planning.md>

**Goal achieved?** Yes / Partial / No
**Why:** ...

## Implementation Status

| Story | Status | Branch / PR |
|--|--|--|
| STORY-001 | Done | feat/STORY-001 |
| STORY-002 | Partial (AC-3 missing) | feat/STORY-002 |
| STORY-005 | Not started | — |

## QA Results

- TC executed: 24 / 24
- Pass: 22 | Fail: 2 | Blocked: 0
- Open bugs: 1 Major (BUG-014), 2 Minor

## Security Status

- Findings: 0 Critical, 1 High (SEC-007 — pending fix), 2 Medium
- Threat model: updated for /payment

## Acceptance (PO decision)

| Story | Decision | Note |
|--|--|--|
| STORY-001 | Accepted | All AC met |
| STORY-002 | Rejected | AC-3 missing → back to backlog |
| STORY-005 | Not delivered | move to next sprint |

## Velocity

- Planned: 21 points
- Actual (accepted): 13 points
- Velocity (last 3 sprint avg): 17 → 19 → 13

## Demo Script

1. Login as test user
2. Navigate to ...
3. Show ...

## Stakeholder Feedback

> "Search ช้าเวลาผลลัพธ์เกิน 100" — Marketing
→ New story: STORY-024 (search pagination/lazy load)

> "อยาก export PDF" — Operations
→ New story: STORY-025

## Action Items for next sprint

- Re-plan STORY-002 (fix AC-3)
- New: STORY-024, STORY-025
- Fix SEC-007 (carry over)
```
