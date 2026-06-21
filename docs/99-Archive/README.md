# 99 — Archive

Historical documentation — superseded versions kept for reference only.

## Purpose

Store **outdated** PRDs, designs, architecture decisions, and notes that are no longer active. This folder is **read-only** for AI agents — never edit archived files; move them here and create new versions in the active lifecycle folder.

## Contents

- Superseded PRDs replaced by newer versions in `03-PRDs/`
- Old design explorations replaced by current specs in `05-Design/`
- Deprecated architecture decisions reversed in `04-Architecture/`
- Abandoned feature specs and experiment notes

## Archive Procedure

1. Copy or move the outdated doc into `99-Archive/` with a date prefix: `YYYY-MM-DD-original-name.md`
2. Add a header note: `> Archived on YYYY-MM-DD. Superseded by: [link]`
3. Update the active folder with the new version
4. Remove stale links from active README indexes

## Related

- Active docs → all other `docs/0X-*` folders
- Navigation → [docs/README.md](../README.md)

## Status

_No archived documents yet._
