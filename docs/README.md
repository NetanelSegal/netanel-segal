# Documentation Hub

Central navigation and **strict access rules** for the personal brand portfolio website. Every AI agent working in this repo must treat this file as the source of truth for *when* and *where* to read documentation.

## Lifecycle Folder Map

| Folder | Purpose | Primary Contents |
|--------|---------|------------------|
| [01-Discovery](./01-Discovery/) | **Why** we are building this and **for whom** | Audience personas, brand positioning, competitive analysis, discovery notes |
| [02-Frameworks](./02-Frameworks/) | **With what** we build | Stack choices (Next.js 14, Tailwind), tooling, linting, folder conventions, dependency policy |
| [03-PRDs](./03-PRDs/) | **What** we build | Product requirements, user stories, acceptance criteria, scope boundaries |
| [04-Architecture](./04-Architecture/) | **How** the system is structured | Data schemas (`profile.json`, `projects.json`), routing, component hierarchy, integrations, data flow diagrams |
| [05-Design](./05-Design/) | **How** it looks and feels | Visual identity, design tokens, typography, motion, Figma links, component specs, RTL/Hebrew guidelines |
| [06-Development](./06-Development/) | **How** we implement | Branching, coding standards, env setup, asset pipeline, implementation playbooks |
| [07-Tests](./07-Tests/) | **How** we verify quality | Test strategy, Playwright E2E plans, visual regression, accessibility checklists |
| [08-Feedback](./08-Feedback/) | **What** users and stakeholders say | Review notes, usability findings, iteration backlog |
| [09-Analytics](./09-Analytics/) | **How** we measure success | Event taxonomy, conversion goals, Core Web Vitals baselines, dashboard links |
| [99-Archive](./99-Archive/) | **Historical** reference only | Superseded PRDs, old designs, deprecated architecture — never edit in place |

## Strict AI Access Rules

### Global Rules

1. **Git status first.** Before any new task, run `git status`. If the working tree is unexpected, stop and ask. See [06-Development/agent-workflow.md](./06-Development/agent-workflow.md).
2. **Do not guess.** Ask clarifying questions when requirements or design are unclear.
3. **Plan → verify → execute.** Propose a plan and get user approval before non-trivial implementation. Break large tasks into subtasks; spawn subagents only after approval.
4. **Read before write.** Never implement, refactor, or delete without consulting the relevant lifecycle folder(s) below.
5. **Upstream wins.** If `03-PRDs` conflicts with code, flag the conflict — do not silently override the PRD.
6. **Archive is read-only.** Never update files in `99-Archive/`; move superseded docs there and create new versions in the active folder.
7. **Cross-link changes.** When you change architecture, update `04-Architecture`. When behavior changes, update `03-PRDs` acceptance criteria and `07-Tests` as needed.
8. **pnpm only.** Use pnpm for all package operations. See [02-Frameworks/stack.md](./02-Frameworks/stack.md).

### Rule Matrix — When You MUST Read Each Folder

| Trigger | Required reads (in order) |
|---------|---------------------------|
| New page, section, or feature | `03-PRDs` → `04-Architecture` → `05-Design` → `06-Development` |
| New backend feature or API route | `06-Development` → `04-Architecture` → `03-PRDs` |
| UI component or layout change | `05-Design` → `04-Architecture` (component tree) → `06-Development` |
| Content/data schema change | `04-Architecture` → `03-PRDs` → update `src/data/*.json` |
| Adding a portfolio project | `03-PRDs` → `04-Architecture` → `05-Design` → `ASSET_GENERATION_GUIDE.md` → `06-Development` |
| Project media / assets | `ASSET_GENERATION_GUIDE.md` + `public/assets/projects/` |
| Brand voice or copy rewrite | `01-Discovery` → `03-PRDs` → `.cursor/skills/brand-story-architect` |
| Visual identity or design system | `01-Discovery` → `05-Design` → `.cursor/skills/aesthetic-ui-architect` |
| Writing or updating tests | `07-Tests` → `03-PRDs` (acceptance criteria) → `04-Architecture` |
| Bug fix | `04-Architecture` → `06-Development` → `07-Tests` (add regression coverage if applicable) |
| Performance optimization | `09-Analytics` (baseline) → `04-Architecture` → `06-Development` |
| Post-launch iteration | `08-Feedback` → `09-Analytics` → `03-PRDs` (reprioritize) |
| Onboarding / "how does this repo work?" | `02-Frameworks` → `04-Architecture` → `06-Development` |
| Unclear requirements | **Stop.** Read `01-Discovery` and `03-PRDs` before proposing solutions |

### Folder-Specific Gates

#### 01-Discovery
- **Access when:** Starting a new initiative, rewriting positioning, or copy feels off-brand.
- **Do not use for:** Implementation details, API specs, or component code.

#### 02-Frameworks
- **Access when:** Choosing libraries, adding dependencies, or unsure of repo conventions.
- **Gate:** New dependencies must be justified here before adding to `package.json`.

#### 03-PRDs
- **Access when:** Any work that changes user-visible behavior or scope.
- **Gate:** No feature is "done" until acceptance criteria in the relevant PRD are met.

#### 04-Architecture
- **Access when:** Touching data models, routing, state, external services, or folder structure.
- **Contains:** JSON schemas, page map, data flow, integration contracts.
- **Gate:** Before writing a new backend feature, read `06-Development` rules **and** check API/data architecture here.

#### 05-Design
- **Access when:** Building or changing UI — colors, spacing, typography, motion, responsive breakpoints, RTL.
- **Gate:** No pixel implementation without checking tokens and component specs here.

#### 06-Development
- **Access when:** Writing code, running scripts, setting up env, or capturing assets.
- **Gate:** All contributors follow standards defined here (naming, commits, local setup).

#### 07-Tests
- **Access when:** Adding test coverage, configuring Playwright, or validating releases.
- **Gate:** New features require a corresponding test plan entry before merge.

#### 08-Feedback
- **Access when:** Prioritizing backlog after launch or incorporating review comments.
- **Gate:** Do not override PRD scope based on feedback without documenting the decision.

#### 09-Analytics
- **Access when:** Defining success metrics, adding tracking, or investigating performance regressions.
- **Gate:** Performance work must reference baselines documented here.

#### 99-Archive
- **Access when:** Historical context only — understanding why a decision was reversed.
- **Never:** Treat archived docs as current truth.

## Document Naming Convention

```
docs/<phase-folder>/<topic>-<short-description>.md

Examples:
  docs/03-PRDs/prd-homepage-hero.md
  docs/04-Architecture/data-profile-schema.md
  docs/05-Design/design-tokens.md
```

Each folder's `README.md` is the index for that phase. Add new docs alongside it, and link them from the folder README.

## Current Project Context

- **Owner:** נתנאל סגל — Full Stack / Frontend developer, portfolio & personal brand site
- **Content source:** `src/data/profile.json`, `src/data/projects.json`
- **Media:** `public/assets/projects/` + `ASSET_GENERATION_GUIDE.md`
- **Stack:** Next.js 14, TypeScript, Tailwind CSS, pnpm — [02-Frameworks/stack.md](./02-Frameworks/stack.md)
- **Agent workflow:** Git check → ask → plan → verify — [06-Development/agent-workflow.md](./06-Development/agent-workflow.md)
- **Languages:** Hebrew (RTL primary), English

---

*Parent navigation: [DOCS.md](../DOCS.md) (repo root)*
