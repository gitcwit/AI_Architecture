# Development

> Owned by: Developer agent

## Layout

```
src/                  source code
tests/                unit + integration test
docs/
  CHANGELOG.md        user-visible change log
  dev-notes.md        latest sprint hand-off notes (rotate per sprint)
  setup.md            local dev setup
```

## Branch Strategy

- `main` — protected, deploy-ready
- `feat/STORY-XXX-<slug>` — per story
- `fix/BUG-XXX-<slug>` — per bug
- `chore/<scope>` — refactor, dep upgrade

## PR Requirements

- Link Story หรือ Bug ID ใน description
- All AC ของ story ใน checklist + ติ๊ก
- Screen recording / screenshot ถ้ามี UI
- Pass: lint, type-check, test, build
- Architect approve ถ้าแตะ architecture
- Security approve ถ้าแตะ auth/data/deps

## Commit Convention (Conventional Commits)

```
feat(auth): add password reset (STORY-007)
fix(orders): handle null shipping addr (BUG-014)
chore(deps): bump react to 18.3
docs(adr): add ADR-005 caching
test(qa): add TC-018..020
```

## Local Setup

(เขียนใน `docs/setup.md` — Dev maintain)
