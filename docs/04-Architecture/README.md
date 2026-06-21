# 04 — Architecture

System design, data models, routing, and integration contracts.

## Purpose

Describe **how the system is structured** — schemas, data flow, component hierarchy, and external integrations. Consult this before changing data shapes or adding routes.

## Contents (planned)

- High-level system diagram (static site + optional API routes)
- Page routing map (Next.js App Router)
- Data schemas: `profile.json`, `projects.json` field definitions
- Component tree and shared layout structure
- Asset storage architecture (manual add → optimize → serve)
- SEO and metadata strategy
- Internationalization / RTL layout architecture

## Data Flow (current)

```
src/data/profile.json  ──┐
                         ├──► Page components ──► Rendered HTML
src/data/projects.json ──┘

Manual assets in public/assets/projects/ ──► Referenced in projects.json
```

## Related

- Requirements → [03-PRDs](../03-PRDs/)
- UI component specs → [05-Design](../05-Design/)
- Implementation rules → [06-Development](../06-Development/)

## Status

- [ ] `profile.json` schema documented
- [ ] `projects.json` schema documented
- [ ] Route map defined
- [ ] Component hierarchy diagram
