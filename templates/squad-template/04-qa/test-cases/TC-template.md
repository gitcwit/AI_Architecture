# TC-XXX: <ชื่อ test case descriptive>

**Story:** STORY-XXX
**AC mapped:** AC-1, AC-2
**Type:** Functional / Regression / Negative / Performance / a11y / Security
**Priority:** P0 / P1 / P2
**Automation:** Manual / Automated (link)
**Created:** YYYY-MM-DD
**Last run:** YYYY-MM-DD — Pass / Fail / Blocked

---

## Preconditions

- ...

## Test Data

| Field | Value |
|--|--|
| ... | ... |

## Steps

| # | Action | Expected Result |
|--|--|--|
| 1 | ... | ... |
| 2 | ... | ... |
| 3 | ... | ... |

## Pass Criteria

- ทุก step expected ตรง
- ไม่มี console error / network error ที่ไม่คาดคิด
- a11y check ผ่าน (ถ้าระบุ type = a11y)

## Variations / Edge Cases

| # | Variation | Expected |
|--|--|--|
| V1 | input ว่าง | error message X |
| V2 | input ยาวเกิน limit | truncate / reject |
| V3 | network slow | loading state ไม่ค้าง |
| V4 | concurrent action | last-write-wins / reject |

## Evidence (เมื่อ run)

- Screenshot: `evidence/TC-XXX-run-YYYY-MM-DD.png`
- Log: `evidence/TC-XXX-run-YYYY-MM-DD.log`

## Notes

- bugs found: BUG-XXX
- known issue: ...
