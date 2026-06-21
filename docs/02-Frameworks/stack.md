# Stack Decision Record

Locked technology choices for the portfolio site. Do not change without updating this file and getting user approval.

| Field | Value |
|-------|-------|
| **Status** | Approved |
| **Updated** | 2026-06-21 |

## Decisions

| Layer | Choice | Notes |
|-------|--------|-------|
| Framework | **Next.js 14** (App Router) | React Server Components where appropriate |
| Language | **TypeScript** | Strict mode |
| Styling | **Tailwind CSS** | Design tokens defined in `05-Design` before build |
| Package manager | **pnpm** | `packageManager` field in `package.json`; do not use npm/yarn |
| Animation | Framer Motion | After MVP layout is stable |
| Data (MVP) | Static JSON | `src/data/profile.json`, `src/data/projects.json` |
| Deployment | Vercel | Soft launch on `*.vercel.app` first |
| Language (UI) | Hebrew only | RTL (`dir="rtl"`) |

## pnpm commands

```bash
pnpm install          # install dependencies
pnpm add <package>    # add dependency
pnpm dev              # local dev (once Next.js is scaffolded)
pnpm build            # production build
pnpm lint             # lint (once configured)
```

## Not in scope yet

- English i18n
- CMS / database for portfolio content
- Courses platform (`/courses/*`) — separate future PRD

## Related

- [02-Frameworks README](./README.md)
- [06-Development agent workflow](../06-Development/agent-workflow.md)
- [PRD full site](../03-PRDs/prd-full-site.md)
