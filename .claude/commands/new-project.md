---
description: Scaffold new squad project from template — creates folder structure with all SDLC phases ready for the agentic Scrum workflow
argument-hint: <project-name> <web-app|mobile|general>
---

# /new-project

สร้าง project ใหม่ใต้ `projects/` โดยใช้ `squad-template` เป็น base และ overlay ตาม tech type

## Arguments

- `$1` = project name (kebab-case, no spaces) เช่น `customer-portal`
- `$2` = tech type: `web-app` | `mobile` | `general`

## Steps to execute

1. **Validate arguments**
   - ถ้า `$1` ว่าง → ถาม user: "ชื่อ project?"
   - ถ้า `$2` ไม่อยู่ใน {web-app, mobile, general} → ถาม user: "ประเภท project?"
   - ถ้า `projects/$1/` มีอยู่แล้ว → ถาม "เขียนทับ หรือเปลี่ยนชื่อ?"

2. **Copy template**
   ```bash
   cp -r templates/squad-template projects/$1
   ```

3. **Apply tech overlay**
   - อ่าน `templates/$2/overlay-notes.md`
   - เพิ่ม section "Tech Overlay" เข้าไปใน `projects/$1/00-charter/project-charter.md`
   - บันทึก type ลงใน `projects/$1/.squad-meta.yml`

4. **Initialize files**
   - `00-charter/project-charter.md` — fill `{{PROJECT_NAME}}` = `$1`, `{{TECH_TYPE}}` = `$2`, `{{CREATED_DATE}}` = today
   - สร้าง `sprints/sprint-01/` จาก `sprints/sprint-template/`
   - ลบ `sprints/sprint-template/` ออกจาก project copy (เก็บไว้แค่ที่ template ต้นทาง)

5. **Squad meta file** — สร้าง `projects/$1/.squad-meta.yml`:
   ```yaml
   project: $1
   type: $2
   created: <YYYY-MM-DD>
   current_sprint: 1
   agents:
     product_owner: enabled
     ux_designer: enabled
     architect: enabled
     developer: enabled
     qa_engineer: enabled
     security_engineer: enabled
   ```

6. **Bootstrap sequence — invoke agents**
   เรียก agent ตามลำดับ (sequential):
   - `product-owner` agent → ช่วย user fill project charter + initial backlog (top 5-10 stories)
   - `architect` agent → ร่าง initial system design + tech-stack.md
   - `ux-designer` agent → ร่าง initial user flow (top 1-2 epic)
   - `security-engineer` agent → initial threat model based on charter

   **ลำดับสำคัญ:** PO ก่อน (เพราะอื่นอ้างจาก story), แล้ว Architect + UX ทำ parallel ได้, Security ตามหลัง

7. **รายงานสรุปให้ user**
   - path ของ project ที่สร้าง
   - ไฟล์สำคัญที่ต้อง fill
   - command ถัดไป: `/sprint-plan $1 1`

## Example Usage

```
/new-project customer-portal web-app
```

จะสร้าง:
```
projects/customer-portal/
├── .squad-meta.yml
├── 00-charter/project-charter.md  (filled with name + web-app overlay)
├── 01-product/...                  (PO agent will populate)
├── 02-design/...                   (UX + Arch agents)
├── 03-development/
├── 04-qa/
├── 05-security/                    (Security agent)
├── sprints/sprint-01/
└── README.md
```
