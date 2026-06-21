# Project Documentation — Navigation Map

> **Entry point for humans and AI agents.** All project documentation lives under [`docs/`](./docs/). Start here, then follow the lifecycle folders in order when context is missing.

## Project Snapshot

| Item | Detail |
|------|--------|
| **Project** | Personal brand / portfolio website (נתנאל סגל) |
| **Stack** | Next.js 14, TypeScript, Tailwind CSS, **pnpm** |
| **Data layer** | `src/data/profile.json`, `src/data/projects.json` |
| **Media** | `public/assets/projects/` — images added manually; see `ASSET_GENERATION_GUIDE.md` |
| **AI skills** | `.cursor/skills/` (brand, copy, design, architecture) |

## Documentation Tree

```
docs/
├── README.md                 ← Central hub + strict AI access rules
├── 01-Discovery/             ← Research, audience, competitive analysis
├── 02-Frameworks/            ← Tech stack decisions, conventions, tooling
├── 03-PRDs/                  ← Product requirements, features, acceptance criteria
├── 04-Architecture/          ← System design, data flow, schemas, API contracts
├── 05-Design/                ← Visual identity, design system, UI specs
├── 06-Development/             ← Coding standards, workflows, implementation guides
├── 07-Tests/                 ← Test strategy, E2E plans, QA checklists
├── 08-Feedback/              ← User feedback, reviews, iteration notes
├── 09-Analytics/             ← Metrics, events, performance baselines
└── 99-Archive/               ← Superseded docs (read-only reference)
```

## Quick Links by Task

| I need to… | Go to |
|------------|-------|
| Understand the audience and brand positioning | [01-Discovery](./docs/01-Discovery/) |
| Confirm stack, dependencies, or repo conventions | [02-Frameworks](./docs/02-Frameworks/) — [stack.md](./docs/02-Frameworks/stack.md) |
| Know *what* to build and acceptance criteria | [03-PRDs](./docs/03-PRDs/) — start with [prd-full-site.md](./docs/03-PRDs/prd-full-site.md) |
| Understand data models, routing, or integrations | [04-Architecture](./docs/04-Architecture/) |
| Match visual design, tokens, or component specs | [05-Design](./docs/05-Design/) |
| Implement or refactor code | [06-Development](./docs/06-Development/) |
| Agent workflow (git check, plan, verify) | [06-Development/agent-workflow.md](./docs/06-Development/agent-workflow.md) |
| Write or run tests | [07-Tests](./docs/07-Tests/) |
| Review user/stakeholder feedback | [08-Feedback](./docs/08-Feedback/) |
| Track traffic, conversions, or Core Web Vitals | [09-Analytics](./docs/09-Analytics/) |
| Find old versions of any doc above | [99-Archive](./docs/99-Archive/) |

## AI Agent — Mandatory Read Order

Before acting on a task, consult the folders below. **Do not skip gates.**

1. **Any new feature or page** → `03-PRDs` → `04-Architecture` → `05-Design` → `06-Development`
2. **UI or styling work** → `05-Design` + `02-Frameworks` (Tailwind/Next conventions)
3. **Data or content changes** → `04-Architecture` (schema) + `src/data/*.json`
4. **Project media / assets** → `ASSET_GENERATION_GUIDE.md` + `public/assets/projects/`
5. **Tests** → `07-Tests` + relevant PRD acceptance criteria in `03-PRDs`
6. **Post-launch changes** → `08-Feedback` + `09-Analytics` before prioritizing

Full rules and folder purposes: **[docs/README.md](./docs/README.md)**

## Related Root Files (outside `docs/`)

| File | Purpose |
|------|---------|
| `ASSET_GENERATION_GUIDE.md` | Manual visual asset workflow (screenshots, mockups, WebP standards) |
| `public/assets/projects/` | Project images and media |
| `src/data/profile.json` | Author profile, skills, summaries |
| `src/data/projects.json` | Portfolio case-study content |
| `.cursor/skills/` | AI skill workflows (brand story, copy, UI, master architect) |

---

*Last updated: 2026-06-21*
