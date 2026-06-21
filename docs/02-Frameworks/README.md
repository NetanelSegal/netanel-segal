# 02 — Frameworks

Technology choices, tooling, and repository conventions.

## Purpose

Document **with what** we build and the rules every contributor (human or AI) must follow when adding dependencies or structuring code.

## Locked stack

**[stack.md](./stack.md)** — approved decisions: Next.js 14, TypeScript, Tailwind CSS, **pnpm**.

## Contents (planned)

- Linting, formatting, and TypeScript configuration
- Directory structure conventions (`src/`, `public/`, `docs/`)
- Environment variables and secrets policy
- RTL layout decisions (Hebrew only)
- Asset tooling (WebP, image optimization)

## Current Stack Snapshot

| Layer | Choice |
|-------|--------|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Package manager | **pnpm** |
| Animation | Framer Motion (post-MVP layout) |
| Data | Static JSON (`src/data/`) |
| Media | Manual assets in `public/assets/projects/` |

## Related

- Implementation details → [06-Development](../06-Development/)
- Agent workflow → [06-Development/agent-workflow.md](../06-Development/agent-workflow.md)
- System structure → [04-Architecture](../04-Architecture/)

## Status

- [x] Stack decision record → [stack.md](./stack.md)
- [ ] Folder conventions documented
- [ ] Env var reference complete
