# 06 — Development

Implementation standards, workflows, and developer guides.

## Purpose

Define **how we write code** — local setup, branching, coding conventions, and step-by-step implementation playbooks. All code changes must align with rules documented here.

## Documents

| Document | Status |
|----------|--------|
| [agent-workflow.md](./agent-workflow.md) | Approved — git check, ask, plan, verify |
| [../02-Frameworks/stack.md](../02-Frameworks/stack.md) | Approved — Next.js, Tailwind, pnpm |

## Planned guides

- Local development setup (Node, **pnpm**, env files)
- Branching and PR workflow
- Code style (TypeScript, React, Tailwind conventions)
- File and component naming rules
- Data editing guide (`profile.json`, `projects.json`)
- Manual asset workflow (`ASSET_GENERATION_GUIDE.md`, `public/assets/`)
- Deployment and build process
- Common tasks cookbook (add project, update hero, add media)

## Asset Workflow Quick Reference

| Step | Resource |
|------|----------|
| Visual standards | `ASSET_GENERATION_GUIDE.md` |
| Storage | `public/assets/projects/<project-id>/` |
| Content paths | `src/data/projects.json` → `media` fields |

## Related

- Stack choices → [02-Frameworks](../02-Frameworks/)
- System design → [04-Architecture](../04-Architecture/)
- Design specs → [05-Design](../05-Design/)
- Tests → [07-Tests](../07-Tests/)

## Status

- [x] Agent workflow → [agent-workflow.md](./agent-workflow.md)
- [ ] Local setup guide
- [ ] "Add a new project" playbook
- [ ] "Add project media" guide
- [ ] Deployment checklist
