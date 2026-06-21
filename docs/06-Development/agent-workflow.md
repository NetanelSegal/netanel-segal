# Agent & Contributor Workflow

Rules for AI agents and humans working in this repository.

## Before every new task

1. Run `git status`.
2. If there are uncommitted changes, run `git diff` and summarize what changed.
3. Report to the user:
   - Current branch
   - Clean vs dirty working tree
   - Untracked files that might be relevant
4. If state is unexpected, **stop and ask** — do not proceed until the user confirms.

### What “correct” git status means

| State | Action |
|-------|--------|
| Clean working tree | Proceed after plan approval |
| Intentional uncommitted work (user mentioned it) | Acknowledge and proceed carefully |
| Unexpected dirty files | Ask whether to commit, stash, or ignore before continuing |
| No commits yet (initial repo) | Note it; ask before first commit |
| Merge/rebase in progress | Stop; ask user to resolve first |

## Do not guess

- Ask when requirements, design, scope, or acceptance criteria are missing.
- Consult `docs/README.md` for which folder to read before acting.
- Prefer documented decisions in `03-PRDs`, `04-Architecture`, and `05-Design` over assumptions.
- If the user has not decided something, present options and ask — do not pick silently.

## Plan → verify → execute

Every non-trivial task follows this sequence:

```
1. Understand the request (read docs + code as needed)
2. Propose a plan (bullets: files, steps, risks)
3. Ask: "Does this plan look right?"
4. Execute only after user confirms
5. Report what changed; suggest git commit if appropriate (never commit without being asked)
```

**Trivial exceptions:** typo fixes or single-line changes the user explicitly requested in the same thread.

## Big tasks → subtasks → agents

For **large or multi-step work**, decompose before executing:

| Step | Action |
|------|--------|
| 1. Split | Break the approved goal into subtasks, each with a concrete deliverable |
| 2. Show | Present the subtask list in the plan; ask the user to verify the breakdown |
| 3. Delegate | After approval, spawn subagents for **independent** subtasks only |
| 4. Orchestrate | Parent agent merges results, handles conflicts, updates the user |
| 5. Avoid | One mega-agent for the whole task; agents before plan approval; guessing scope to split |

### When to use subagents

| Subtask type | Agent |
|--------------|-------|
| Broad codebase search / unfamiliar area | `explore` |
| Git, pnpm, terminal, CI | `shell` |
| Multi-step research + implementation mix | `generalPurpose` |
| Single-file edit or known path | Parent agent directly — no subagent |

### Example breakdown

**User asks:** "Scaffold Next.js and wire up the projects page."

**Subtasks (plan, then verify):**
1. Scaffold Next.js 14 + Tailwind + TypeScript with pnpm
2. Document route map in `04-Architecture`
3. Build `/projects` page reading `projects.json`
4. Add RTL + Hebrew layout shell

Launch agents only for steps that can run in parallel without blocking each other (e.g. explore existing data shape while scaffolding — if user approves).

## Package manager

**pnpm only.** Do not run `npm install`, `npm add`, or `yarn`.

```bash
pnpm install
pnpm add <package>
```

## Stack reference

See [../02-Frameworks/stack.md](../02-Frameworks/stack.md).

## Cursor rule

This workflow is enforced via `.cursor/rules/agent-workflow.mdc` (`alwaysApply: true`).
