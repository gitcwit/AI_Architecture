# {{PROJECT_NAME}}

> Squad project — created {{CREATED_DATE}} | tech: `{{TECH_TYPE}}`

## Squad Structure

โปรเจกต์นี้ใช้ AI Agentic SDLC โดยมี 6 agents ทำหน้าที่:

| Agent | หน้าที่ | Folder |
|--|--|--|
| Product Owner | requirement → backlog + stories | `01-product/` |
| UX Designer | user flow + wireframe | `02-design/ux/` |
| Architect | system design + ADR | `02-design/architecture/` |
| Developer | implementation | `03-development/` |
| QA Engineer | test plan + execution | `04-qa/` |
| Security Engineer | threat model + finding | `05-security/` |

## Folder Layout

```
.
├── 00-charter/        Project vision, team, agreement
├── 01-product/        Backlog + user stories (PO)
├── 02-design/
│   ├── ux/            Flow + wireframe + spec (UX)
│   └── architecture/  System design + ADR + API (Architect)
├── 03-development/    Source code + dev docs (Dev)
├── 04-qa/             Test plan + cases + bugs (QA)
├── 05-security/       Threat model + findings (Security)
├── sprints/           Per-sprint records (planning, standup, review, retro)
└── .squad-meta.yml    Project metadata
```

## How to Run a Sprint

```
/sprint-plan {{PROJECT_NAME}} <N>     # day 1
# work happens — invoke agents as needed
/handoff {{PROJECT_NAME}} dev qa <STORY>
/sprint-review {{PROJECT_NAME}} <N>   # day end
/retro {{PROJECT_NAME}} <N>           # right after review
```

## Definition of Done

อ่าน `../../shared/standards/definition-of-done.md` — เป็น baseline ของทุกทีม
