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
