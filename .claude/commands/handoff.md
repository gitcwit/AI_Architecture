---
description: Hand off artifacts between agents (PO→UX, UX→Dev, Dev→QA, etc.) — verifies inputs ready, invokes target agent with explicit context
argument-hint: <project-name> <from-role> <to-role> [story-id]
---

# /handoff

ส่งงานระหว่าง role ตาม SDLC workflow — verify ว่าข้อมูล input ของ target ครบก่อน invoke

## Arguments

- `$1` = project name
- `$2` = from role: `po` | `ux` | `architect` | `dev` | `qa` | `security`
- `$3` = to role: เหมือนข้างบน
- `$4` = (optional) story id เช่น `STORY-001` — handoff เฉพาะ story เดียว

## Valid Handoff Paths

```
PO ──┬──→ UX ────→ Dev ────→ QA ────→ PO (review)
     ├──→ Architect ──→ Dev
     └──→ Security ─→ (architect/dev)

Dev ──→ Security (security review)
Dev ──→ Architect (arch review)
QA ───→ Dev (bug)
QA ───→ Security (vuln-suspect)
Security → Dev (finding)
Security → Architect (control gap)
```

## Steps

1. **Validate path** — ถ้า `$2 → $3` ไม่ใช่ valid path → reject + แนะนำ path ที่ใช้ได้

2. **Check inputs ready (per target role)**

   | To | ต้องมี input |
   |--|--|
   | UX | story exists + DoR ผ่าน |
   | Architect | story exists + (NFR หรือ tech complexity flag) |
   | Dev | story + wireframe (ถ้ามี UI) + ADR ที่เกี่ยวข้อง |
   | QA | branch/PR ของ story + dev-notes + AC |
   | Security | code path + data flow change OR threat-model area |
   | PO (review) | implementation + qa results + security status |

   ถ้าขาด → list สิ่งที่ขาด, ถาม user "fill ก่อน หรือ skip?"

3. **Generate handoff package**
   สร้าง `sprints/sprint-NN/handoffs/HANDOFF-<from>-to-<to>-<story>.md`:
   ```markdown
   # Handoff: $2 → $3
   
   **Story:** $4
   **Date:** YYYY-MM-DD
   **From:** $2
   **To:** $3
   
   ## Context
   <จาก agent $2: สรุปงานที่ทำ + key decision>
   
   ## Artifacts ที่ส่ง
   - link 1
   - link 2
   
   ## Open Questions / Risks
   - ...
   
   ## Acceptance (ฝั่ง target)
   - [ ] รับทราบ scope
   - [ ] ไม่มี blocker
   ```

4. **Invoke target agent**
   ส่ง handoff package + ขอให้ target agent:
   - Acknowledge ว่าเข้าใจ
   - Flag missing info ทันที (ก่อนเริ่มงาน)
   - เริ่มงานตาม role

5. **Log handoff**
   - Append เข้า `sprints/sprint-NN/handoffs/log.md`:
     ```
     YYYY-MM-DD HH:MM | STORY-001 | UX → Dev | accepted
     ```

## Examples

```
/handoff customer-portal po ux STORY-001
/handoff customer-portal dev qa STORY-001
/handoff customer-portal qa dev BUG-014
/handoff customer-portal dev security STORY-007  # security review
```

## Anti-pattern (ปฏิเสธ)

- `/handoff ... dev po` → Dev ไม่ส่งให้ PO ตรง (ผ่าน QA ก่อน)
- `/handoff ... ux qa` → UX ไม่ส่งให้ QA ตรง (เป็น read-only reference)
