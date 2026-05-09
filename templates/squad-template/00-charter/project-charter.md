# Project Charter — {{PROJECT_NAME}}

**Created:** {{CREATED_DATE}}
**Tech Type:** {{TECH_TYPE}}
**Status:** Draft / Active / On-hold / Closed

---

## 1. Vision

> 1-2 ประโยค: ทำ product นี้ไปทำไม สำหรับใคร แก้ปัญหาอะไร

## 2. Problem Statement

ปัญหาที่ user เจอตอนนี้ + impact

## 3. Target Users / Personas

| Persona | Role | Pain Point | Goal |
|--|--|--|--|
| Persona A | ... | ... | ... |
| Persona B | ... | ... | ... |

## 4. Success Metrics

| Metric | Baseline | Target | Measure when |
|--|--|--|--|
| ... | ... | ... | ... |

## 5. Scope

**In:**
- ...

**Out:**
- ...

## 6. Constraints

- **Budget:** ...
- **Timeline:** ...
- **Tech:** (must use / cannot use ...)
- **Compliance:** (GDPR/PDPA/HIPAA/etc.)

## 7. Stakeholders

| Name/Role | Interest | Influence | Communication |
|--|--|--|--|
| ... | high/med/low | high/med/low | weekly demo / monthly report |

## 8. Squad

| Role | Agent | Human Lead (ถ้ามี) |
|--|--|--|
| Product Owner | `product-owner` | — |
| UX Designer | `ux-designer` | — |
| Architect | `architect` | — |
| Developer | `developer` | — |
| QA Engineer | `qa-engineer` | — |
| Security Engineer | `security-engineer` | — |

## 9. Sprint Cadence

- **Length:** 2 weeks (default)
- **Planning:** day 1, 2h
- **Standup:** daily (async ได้, log ที่ `sprints/sprint-NN/standup.md`)
- **Review:** last day, 1h
- **Retro:** last day after review, 1h

## 10. Tech Overlay

(จะ append โดย `/new-project` ตาม `$2`)

## 11. Initial Risks

- ...

## 12. Team Agreements

(จะถูก update หลัง retro แต่ละครั้งถ้ามี new agreement)

- **Definition of Ready:** อ่าน `../shared/standards/definition-of-done.md` (DoR section)
- **Definition of Done:** อ่าน `../shared/standards/definition-of-done.md` (DoD section)
- **Code Review:** Architect approve PR ที่กระทบ architecture; ทุก PR ต้องผ่าน lint + test
