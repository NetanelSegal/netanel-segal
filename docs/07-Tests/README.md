# 07 — Tests

Test strategy, plans, and quality assurance checklists.

## Purpose

Define **how we verify quality** — unit, integration, E2E, visual, and accessibility testing. Every feature must map to acceptance criteria in [03-PRDs](../03-PRDs/) and a test plan here.

## Contents (planned)

- Test pyramid strategy (what to unit vs. E2E)
- Playwright E2E test plans per page
- Visual regression approach (screenshot comparison)
- Accessibility checklist (WCAG, keyboard nav, screen readers)
- Performance testing (Core Web Vitals targets)
- Release QA checklist

## Test Categories

| Type | Tool (planned) | Scope |
|------|----------------|-------|
| E2E | Playwright | Critical user flows |
| Visual | Playwright screenshots | Hero, project pages |
| A11y | axe / manual | RTL, contrast, focus order |
| Performance | Lighthouse CI | LCP, CLS, INP |

## Related

- Acceptance criteria → [03-PRDs](../03-PRDs/)
- Architecture under test → [04-Architecture](../04-Architecture/)
- Dev workflow → [06-Development](../06-Development/)

- [ ] Test strategy document
- [ ] Homepage E2E plan
- [ ] Accessibility baseline checklist
- [ ] Performance budget defined
