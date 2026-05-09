# Web App Overlay

> Apply ทับ squad-template เมื่อ project type = `web-app`

## UX-specific guidance

- **Wireframe** ระบุ breakpoint: mobile (< 640) / tablet (640–1024) / desktop (≥ 1024)
- **State** ทุก component ต้อง spec: idle / hover / focus / active / disabled / loading / error / empty
- **Form** ต้อง spec: validation rule, error message, autocomplete attr
- **a11y** baseline: WCAG 2.1 AA — keyboard nav, ARIA, contrast 4.5:1, focus ring visible
- **Dark mode** decision: support / not — ระบุใน wireframe

## Architecture defaults (suggest)

| Area | Common choice (พิจารณา) | When |
|--|--|--|
| Framework | Next.js (App Router) / Remix / Vite + React | SPA + SEO |
| State | React Query (server) + Zustand/Jotai (client) | data-heavy |
| Form | React Hook Form + zod | typed validation |
| Style | Tailwind / CSS Modules | utility / scoped |
| Testing | Vitest + Testing Library + Playwright (E2E) | — |
| API style | tRPC / REST + OpenAPI / GraphQL | — |

ทั้งหมดเป็น *suggestion* — Architect ควรเขียน ADR ตัดสินใจตาม context จริง

## QA-specific

- E2E tool: Playwright (ค่าเริ่มต้น) — รัน chromium + webkit + firefox
- Visual regression: optional (Percy / Chromatic) ถ้ามี budget
- a11y: axe-core integration ใน CI

## Security-specific

- CSP header: nonce-based, ไม่ใช้ `unsafe-inline`
- Cookie: HttpOnly + Secure + SameSite
- CSRF: SameSite=Lax + token (ถ้า cross-site form)
- Subresource Integrity (SRI) สำหรับ external script
- Dependency: ระวัง supply chain (lockfile + audit)

## Deployment defaults

- Static / SSR — Vercel, Netlify, Cloudflare Pages, S3+CDN
- Container — Docker → ECS / Cloud Run / Kubernetes
- Edge — Cloudflare Workers, Vercel Edge

## Performance budgets (suggest)

| Metric | Target |
|--|--|
| First Contentful Paint | < 1.8s |
| Largest Contentful Paint | < 2.5s |
| Total Blocking Time | < 200ms |
| Cumulative Layout Shift | < 0.1 |
| JS bundle (initial) | < 200KB gz |
