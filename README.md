# AI Agentic SDLC Architecture

> Scrum-based AI squad: 1 squad ต่อ 1 project — มี AI agents ครบ 6 บทบาท ทำงาน end-to-end ตาม SDLC

## ทำไมโครงสร้างนี้

แทนที่จะมี AI 1 ตัวทำทุกอย่าง → แยกเป็น **role-based agents** ที่:
- มี responsibility ชัดเจน
- ส่งงานต่อกันผ่าน **artifact** (file) ไม่ใช่ verbal context
- ทำงาน parallel ได้เมื่อ task ไม่ขึ้นต่อกัน
- audit ได้ทุกการตัดสินใจ (ADR, finding, handoff log)

ผลคือ scale ได้: project ใหม่ = `/new-project` เดียว ทุก role พร้อม

## Folder Map

```
AI_Architecture/
├── .claude/
│   ├── agents/              6 role-based agent definitions
│   │   ├── product-owner.md
│   │   ├── ux-designer.md
│   │   ├── architect.md
│   │   ├── developer.md
│   │   ├── qa-engineer.md
│   │   └── security-engineer.md
│   └── commands/            slash commands สำหรับ orchestrate
│       ├── new-project.md
│       ├── sprint-plan.md
│       ├── sprint-review.md
│       ├── retro.md
│       └── handoff.md
│
├── templates/
│   ├── squad-template/      โครง project ที่ /new-project copy ไปใช้
│   │   ├── 00-charter/
│   │   ├── 01-product/      (PO)
│   │   ├── 02-design/
│   │   │   ├── ux/          (UX)
│   │   │   └── architecture/ (Architect)
│   │   ├── 03-development/  (Dev)
│   │   ├── 04-qa/           (QA)
│   │   ├── 05-security/     (Security)
│   │   └── sprints/
│   ├── web-app/             tech overlay
│   ├── mobile/              tech overlay
│   └── general/             tech overlay (backend/CLI/lib/pipeline)
│
├── projects/                actual squad projects ที่ scaffold ขึ้นมา
│
├── shared/
│   ├── standards/           DoD, coding standards, security checklist
│   ├── patterns/            architecture patterns
│   └── retrospectives/      cross-project learnings
│
├── workflows/               SDLC flow + handoff protocol
│   ├── sprint-workflow.md
│   └── handoff-protocol.md
│
└── README.md                ไฟล์นี้
```

## 6 Agents

| Agent | บทบาท | Folder ที่ owns |
|--|--|--|
| **product-owner** | requirement → backlog → user story → accept | `01-product/` |
| **ux-designer** | user flow + wireframe + a11y spec | `02-design/ux/` |
| **architect** | system design + tech stack + ADR + API contract | `02-design/architecture/` |
| **developer** | implementation + unit test + code | `03-development/` |
| **qa-engineer** | test plan + test case + bug report | `04-qa/` |
| **security-engineer** | threat model + finding + compliance | `05-security/` |

อ่าน detail ของแต่ละ agent ที่ `.claude/agents/<agent>.md`

## Quick Start

### สร้าง project ใหม่

```
/new-project customer-portal web-app
```

ผลลัพธ์:
- โฟลเดอร์ `projects/customer-portal/` พร้อม structure ครบ
- `00-charter/project-charter.md` — fill ชื่อ + tech overlay
- Agents bootstrap: PO ร่าง backlog, Architect ร่าง system design, UX ร่าง flow, Security ร่าง threat model

### รัน 1 sprint

```
/sprint-plan customer-portal 1            # day 1, 2h
# ...งานเกิดขึ้น...
/handoff customer-portal po ux STORY-001  # ส่งงาน UX
/handoff customer-portal ux dev STORY-001 # ส่งงาน Dev
/handoff customer-portal dev qa STORY-001 # ส่งงาน QA
/handoff customer-portal dev security STORY-001  # security review
/sprint-review customer-portal 1          # last day, 1h
/retro customer-portal 1                  # last day, 1h
```

### เรียก agent ตรงๆ

ไม่ต้องผ่าน slash command ก็ได้ — เรียก Agent tool พร้อม subagent_type:

```
Agent(subagent_type="product-owner", prompt="ช่วยเขียน story สำหรับ feature export PDF")
```

## SDLC Flow (Scrum)

ดูละเอียดที่ [workflows/sprint-workflow.md](workflows/sprint-workflow.md)

```
Sprint 0 (Discovery)
  PO vision → [Arch + UX parallel] → Security threat model

Backlog Refinement (continuous)
  PO write story → UX wireframe → Arch ADR → Sec flag

Sprint Loop (every 2 weeks)
  /sprint-plan
    → Dev impl + QA test plan + Sec review (parallel)
    → /handoff dev qa
    → QA execute → bug → Dev fix
    → /handoff dev security
  /sprint-review (PO accept/reject)
  /retro (action items)
```

## Tech Type Overlays

`/new-project` argument ตัวที่ 2:

| Type | When | Special focus |
|--|--|--|
| `web-app` | website, web app | responsive, a11y, CSP, Web Vitals |
| `mobile` | iOS/Android app | platform pattern, Keychain, store policy |
| `general` | backend, CLI, lib, pipeline | observability, supply chain, mTLS |

อ่าน `templates/<type>/overlay-notes.md`

## Standards & Quality Gate

อ่านที่ `shared/standards/`:
- `definition-of-done.md` — DoR + DoD baseline
- `coding-standards.md` — naming, comment, commit, review
- `security-checklist.md` — OWASP-mapped, per-PR + per-sprint + per-release

แต่ละ project override ได้ใน `00-charter/team-agreement.md`

## Conventions

| Type | ID Pattern | Example |
|--|--|--|
| Story | STORY-NNN | STORY-001 |
| Bug | BUG-NNN | BUG-014 |
| Test Case | TC-NNN | TC-018 |
| ADR | ADR-NNN | ADR-005 |
| Wireframe | WF-NNN | WF-001 |
| Flow | FLOW-NNN | FLOW-001 |
| Security Finding | SEC-NNN | SEC-007 |
| Handoff | HANDOFF-{from}-{to}-{story} | HANDOFF-ux-dev-STORY-001 |

Numbering = sequential per project (ไม่ใช่ global)

## Cross-project Learning

หลัง retro แต่ละ sprint ถ้ามี learning ใช้กับ project อื่นได้:
→ append เข้า `shared/retrospectives/<theme>.md`
→ ถ้ากลายเป็น rule → update `shared/standards/`

## Extensibility

เพิ่ม agent ใหม่: drop ไฟล์ `.claude/agents/<role>.md` (frontmatter format ตามตัวที่มี)

เพิ่ม slash command ใหม่: drop ไฟล์ `.claude/commands/<name>.md`

เพิ่ม tech overlay ใหม่: สร้าง `templates/<type>/overlay-notes.md` + แก้ `/new-project` ให้รับ type นี้

---

**Next steps**

1. รัน `/new-project <name> <type>` เพื่อทดลองสร้าง project แรก
2. อ่าน [workflows/sprint-workflow.md](workflows/sprint-workflow.md) เพื่อเข้าใจ flow ทั้งหมด
3. Customize `shared/standards/` ให้ตรงกับ org ของคุณ
