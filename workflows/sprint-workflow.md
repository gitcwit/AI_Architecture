# Sprint Workflow (Scrum-based, AI Agentic)

> End-to-end flow ของ 1 sprint — agent ไหนทำอะไร ลำดับยังไง

## Visual Flow

```mermaid
flowchart TB
    subgraph Sprint0[Sprint 0 — Discovery]
        A1[PO: Vision + Initial Backlog]
        A2[Architect: Initial System Design]
        A3[UX: Persona + Top Flows]
        A4[Security: Initial Threat Model]
        A1 --> A2
        A1 --> A3
        A2 --> A4
    end

    subgraph Refine[Backlog Refinement — continuous]
        B1[PO: Write/groom stories]
        B2[UX: Wireframe per story]
        B3[Architect: ADR per technical decision]
        B4[Security: Story security flag]
        B1 --> B2
        B1 --> B3
        B1 --> B4
    end

    subgraph Sprint[Sprint Loop]
        C1[/sprint-plan/]
        C2[Dev: Implement parallel]
        C3[QA: Write test plan parallel]
        C4[Security: Review parallel]
        C5[/handoff dev qa/]
        C6[QA: Execute test]
        C7[QA: File bug → Dev fix]
        C8[/handoff dev security/]
        C9[/sprint-review/]
        C10[/retro/]

        C1 --> C2
        C1 --> C3
        C1 --> C4
        C2 --> C5
        C5 --> C6
        C6 --> C7
        C7 --> C2
        C2 --> C8
        C8 --> C9
        C9 --> C10
    end

    Sprint0 --> Refine
    Refine --> Sprint
    C10 --> C1
```

## Phase Detail

### Phase 1: Sprint 0 (Discovery, ครั้งเดียวต่อ project)

**Trigger**: `/new-project <name> <type>`

| Step | Agent | Output |
|--|--|--|
| 1.1 | PO | `00-charter/project-charter.md`, initial `01-product/backlog.md` (top 10 stories) |
| 1.2 | Architect (parallel) | `02-design/architecture/system-design.md`, `tech-stack.md`, ADR-001..003 |
| 1.3 | UX (parallel) | `02-design/ux/user-flows/FLOW-001` (top epic) |
| 1.4 | Security | `05-security/threat-model.md` (initial STRIDE) |

Duration: ~1 sprint (1-2 weeks) — ไม่ commit story อื่น

### Phase 2: Backlog Refinement (continuous, ก่อน sprint planning)

ตลอดเวลา ไม่ใช่ ceremony เดียว:

- PO เขียน story ใหม่จาก feedback / metric / stakeholder
- UX wireframe story ที่จะเข้า sprint ถัดไป
- Architect เขียน ADR ที่จำเป็น
- Security flag story
- ทีม estimate

**Quality gate**: story ที่ status = `Ready` เท่านั้นที่ pull เข้า sprint

### Phase 3: Sprint Planning (Day 1, 2h)

**Trigger**: `/sprint-plan <project> <N>`

ดูรายละเอียดที่ `.claude/commands/sprint-plan.md`

Output: `sprints/sprint-N/planning.md` status `committed`

### Phase 4: Sprint Execution (Day 2 → Day N-1)

**Daily**:
- Each agent update `sprints/sprint-N/standup.md` (async)
- Dev implement story → branch `feat/STORY-XXX`
- QA เขียน test plan + test case (parallel กับ Dev — ไม่ต้องรอ code)
- Security review (parallel)

**Per-story handoff**:
```
Dev done → /handoff <project> dev qa STORY-XXX
QA found bug → /handoff <project> qa dev BUG-XXX
Security review → /handoff <project> dev security STORY-XXX
```

### Phase 5: Sprint Review (Last day, 1h)

**Trigger**: `/sprint-review <project> <N>`

ดูรายละเอียดที่ `.claude/commands/sprint-review.md`

Output: `sprints/sprint-N/review.md` status `closed`

### Phase 6: Retrospective (Last day, after review, 1h)

**Trigger**: `/retro <project> <N>`

ดูรายละเอียดที่ `.claude/commands/retro.md`

Output: `sprints/sprint-N/retro.md` + action items + cross-project learning

## Parallelism Map

| Phase | Sequential (must wait) | Parallel (can run together) |
|--|--|--|
| Sprint 0 | PO → others | Arch + UX after PO |
| Refine | story ready ก่อน estimate | UX + Arch + Security after PO |
| Sprint | Dev → handoff → QA → fix | Dev + QA test plan + Security review |
| Review | implementation done ก่อน | demo + accept + metric |

## Error / Deviation Handling

| Situation | Response |
|--|--|
| Story ไม่ Ready ตอน planning | Drop จาก sprint, ใส่ refinement queue |
| Dev block ระหว่าง sprint | Standup flag → escalate ถ้ายังไม่จบใน 1 day |
| QA reject (AC ไม่ผ่าน) | กลับให้ Dev — ถ้าหา root cause ไม่ได้ใน 1 day → spike story |
| Security Critical/High พบ | Stop sprint commit, fix ก่อน — re-plan |
| Stakeholder ขอ scope ใหม่กลาง sprint | PO ตัดสินใจ — preserve sprint goal เป็นหลัก, เพิ่ม story → backlog |
| Demo fail ตอน review | Capture เป็น bug, decide sprint ถัดไป |
