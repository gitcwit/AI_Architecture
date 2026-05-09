# Test Plan

> Owned by: QA Engineer agent
> Updated per sprint

## Strategy

| Test Level | Owner | When | Tool / Framework |
|--|--|--|--|
| Unit | Dev | per commit | — |
| Integration | Dev + QA | per PR | — |
| Contract | Dev | per PR (CI) | — |
| E2E | QA | per story done | — |
| Regression | QA | end of sprint | — |
| a11y | QA | per UI story | axe / lighthouse |
| Performance | QA | per release | k6 / JMeter |
| Security | Security agent | per sprint | (see 05-security) |

## Test Environments

| Env | Purpose | Refreshed | Owner |
|--|--|--|--|
| local | dev test | manual | Dev |
| dev | shared dev | per push | DevOps |
| staging | QA + UAT | per release candidate | QA |
| prod | live | — | — |

## Test Data

- Seeded via `scripts/seed.ts` (link)
- Test user accounts: `qa+001@test.local` ... `qa+010@test.local`
- ห้ามใช้ user ของจริงใน test

## Sprint-specific Plan

(เก็บที่ `04-qa/test-plan-sprint-NN.md` ต่อ sprint)
