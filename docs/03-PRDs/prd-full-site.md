# PRD: Personal Brand Portfolio — Full Site

| Field | Value |
|-------|-------|
| **Status** | Approved v1.1 |
| **Author** | נתנאל סגל |
| **Created** | 2026-06-21 |
| **Updated** | 2026-06-21 |
| **Audience** | Mixed — recruiters, freelance clients, students/mentees |
| **Language** | Hebrew only |
| **Launch** | Vercel soft launch (preview URL; no custom domain) |

---

## Overview

Build a premium **portfolio-first** personal brand website for **נתנאל סגל** — a Full Stack developer with strong Frontend/UI expertise, mentoring experience (250+ students), and a hybrid skill set spanning code, Figma implementation, and brand design.

The **primary product is the portfolio**: curated project case studies, professional story, and a contact path for recruiters and clients. A separate **courses area** (learn → practice → submit answers) is a documented future initiative — not part of MVP, but the information architecture should not block it.

The site is **Hebrew only** (`dir="rtl"`). It must serve three visitor types equally well without feeling generic: convert hiring interest, inspire client trust, and demonstrate teaching credibility.

**Delivery approach:** **Design first.** Visual direction, tokens, and page layouts are finalized in `05-Design` before implementation begins in `06-Development`.

**Content sources (existing):**

- `src/data/profile.json` — contact, summaries, skills, experience, education
- `src/data/projects.json` — 6 portfolio projects (technical, hybrid, design)
- `public/assets/projects/` — project media (added manually)
- `ASSET_GENERATION_GUIDE.md` — manual visual asset workflow

**Stack:** Next.js 14 (App Router), React, TypeScript, Tailwind CSS, **pnpm**. Static JSON data at launch; no CMS in MVP.

---

## Problem / Opportunity

### Problem

Visitors evaluating נתנאל today must piece together credibility from scattered sources — LinkedIn, GitHub, PDF resume, and individual project repos. There is no single destination that:

1. Tells a cohesive story across **code, design, and mentoring**
2. Showcases **6 diverse projects** with appropriate depth per type (technical vs. hybrid vs. design-only)
3. Offers a clear next step depending on visitor intent (hire, commission work, learn more)

### Opportunity

A purpose-built portfolio site can:

- Position נתנאל as a **product-oriented Full Stack developer** who ships pixel-perfect UI — not just another dev with a project grid
- Use case-study depth (problem → solution → outcome) to win **client and recruiter trust**
- Surface the **250+ mentees** narrative as differentiated social proof
- Demonstrate craft through the site itself (performance, motion, RTL typography, visual quality)

---

## Goals & Success Metrics

| Goal | Metric | Target (90 days post-launch) |
|------|--------|------------------------------|
| Hiring pipeline | Inbound recruiter/contact form messages citing the site | ≥ 3/month |
| Client leads | Contact submissions mentioning a specific project | ≥ 2/month |
| Credibility | Avg. time on case-study pages | ≥ 90 seconds |
| Craft signal | Lighthouse Performance (mobile) | ≥ 90 |
| Craft signal | LCP | < 2.5s |
| Accessibility | axe critical violations | 0 |
| Discoverability | Indexed pages + structured data valid | 100% core pages |

---

## Audience Personas

### 1. Recruiter / Hiring Manager (Rina)

- **Needs:** Quick scan of skills, seniority signals, notable projects, contact path
- **Behavior:** 30–90 seconds on homepage; may open 1–2 case studies; checks LinkedIn/GitHub
- **Success action:** Sends message, schedules call, or forwards profile internally

### 2. Potential Client (David)

- **Needs:** Proof of end-to-end delivery (design + code), relevant case studies (Fast Struct, Shirans), professionalism
- **Behavior:** Reads hybrid project narratives; evaluates visual quality and outcomes
- **Success action:** Submits contact form or emails directly

### 3. Student / Peer (Yael)

- **Needs:** Mentoring credibility, teaching experience, approachable tone
- **Behavior:** Reads about section, experience as lecturer; may browse technical projects for learning
- **Success action:** Connects on LinkedIn; refers others

**Design implication:** Homepage must offer parallel entry paths — not optimize for only one persona.

---

## Site Map

### MVP — Portfolio (Phase 1)

```
/                          Home (portfolio landing)
/projects                  Projects index (all 6)
/projects/[slug]           Case study (per project id)
/about                     About, experience, education, skills
/contact                   Contact form + direct links
/api/contact               POST — form submission → email service
```

**MVP pages:** All five public routes above + contact API route.

### Future — Courses (Phase 3+, not MVP)

```
/courses                   Course catalog (student entry point)
/courses/[slug]            Course overview + modules
/courses/[slug]/[lesson]   Lesson content + practice
/courses/[slug]/submit     Answer submission (authenticated students)
```

**Future intent:** A dedicated area where students learn material, complete exercises, and submit answers — replacing ad-hoc links and external tools. Requires auth, content model, and submission storage; scoped separately when portfolio MVP is live.

**Nav implication:** MVP navigation is portfolio-only. Reserve a nav slot or footer pattern that can accommodate "קורסים" later without restructuring the layout.

### Project inventory (from `projects.json`)

| Slug | Type | Priority |
|------|------|----------|
| `trip-track` | technical | P0 |
| `miryam` | technical | P0 |
| `fast-struct` | hybrid | P0 |
| `shirans-portfolio` | hybrid | P0 |
| `pokebar` | design | P1 |
| `timeless-electronix` | technical | P1 |

P0 = must ship at launch with complete case-study template. P1 = must be listed; case study may use simplified layout if media is incomplete.

---

## Page Requirements

### Home (`/`)

**Purpose:** Establish positioning, build trust in < 10 seconds, route visitors to projects or contact.

| Section | Requirement |
|---------|-------------|
| Hero | Name, rotating/alternate title from `profile.contact.titles`, one-liner from `summaries.general`, primary CTA ("צור קשר") + secondary CTA ("הפרויקטים שלי") |
| Social proof strip | Mentoring stat (250+), years experience, key stack badges |
| Featured projects | 3–4 cards (Trip Track, Miryam, Fast Struct, Shirans) with hero image, type badge, tagline |
| Skills highlight | Condensed grid from `profile.skills` — not a full dump |
| About teaser | 2–3 sentences + link to `/about` |
| Contact CTA | Repeated at page bottom |

**RTL:** Default layout direction `rtl`. Typography must handle Hebrew gracefully.

### Projects Index (`/projects`)

**Purpose:** Browse all work; filter by project type.

| Feature | Requirement |
|---------|-------------|
| Project grid | Card per project: hero image, name, tagline, type badge, year |
| Filter tabs | All · Technical · Hybrid · Design |
| Sort | Default: curated order (not alphabetical); year as secondary |
| Empty state | N/A at launch (6 projects) |
| Navigation | Click card → `/projects/[slug]` |

### Case Study (`/projects/[slug]`)

**Purpose:** Deep narrative per project; template adapts by `type`.

**Shared sections (all types):**

1. Hero — project name, tagline, hero image, role, year
2. Overview — summary + description
3. Narrative — problem → solution → outcome
4. Media gallery — hero + gallery images where available
5. CTA — "רוצה משהו דומה? צור קשר" → `/contact`
6. Prev/Next project navigation

**Type-specific sections:**

| Type | Additional content |
|------|-------------------|
| `technical` | Tech stack grid (`techStack`), feature list |
| `hybrid` | Design spec (tools, branding concept, colors) + technical spec |
| `design` | Design spec only; no tech stack section |

**Media fallback:** If `heroImage` asset is missing, show branded placeholder — never broken image.

### About (`/about`)

**Purpose:** Full professional story for visitors who want depth.

| Section | Source |
|---------|--------|
| Bio | `summaries.general` (+ optional variant toggles for frontend/backend emphasis — future) |
| Experience | `profile.experience[]` — title, period, bullets |
| Education | `profile.education[]` |
| Skills | Full categorized skills from `profile.skills` |
| Languages | `profile.contact.languages` |
| Download resume | Link/button (PDF — **out of scope for MVP** unless file exists) |

### Contact (`/contact`)

**Purpose:** Lowest-friction path to start a conversation.

| Element | Requirement |
|---------|-------------|
| Contact form | Name, email, message (Hebrew labels); client-side validation |
| Form submission | **API route** (`POST /api/contact`) → email service (Resend recommended); env vars for API key and recipient |
| Success / error states | Inline Hebrew feedback; no full page reload |
| Rate limiting | Basic protection against spam (e.g. honeypot field + server-side validation) |
| Direct links | Email, phone (click-to-call on mobile), LinkedIn, GitHub |
| Location | `profile.contact.location` |
| Response expectation | Copy: "אחזור אליך תוך 24–48 שעות" |

---

## User Stories

### Recruiter

- As a recruiter, I want to see core skills and standout projects on the homepage so I can decide within 60 seconds whether to reach out.
- As a recruiter, I want to open a technical case study and see stack + outcome so I can assess fit for a role.

### Client

- As a potential client, I want to view hybrid projects that show brand + code so I trust end-to-end delivery.
- As a potential client, I want a simple contact form so I can describe my project without hunting for an email.

### Student / Peer

- As a student, I want to read about mentoring experience so I understand נתנאל's background as a lecturer.
- As a peer developer, I want project narratives with problem/solution framing so I can learn from real decisions.

### Owner (נתנאל)

- As the site owner, I want to add or update projects by editing JSON and placing media in `public/assets/` — no CMS required at launch.
- As the site owner, I want the site to reflect premium craft (motion, typography, performance) as a living portfolio piece.
- As the site owner, I want contact form submissions delivered to my inbox reliably via an API — not `mailto:` links.

### Future — Course Student (Phase 3+)

- As a student, I want a single place on the site to access course material, practice exercises, and submit answers.
- As the site owner, I want to direct students to `/courses` instead of scattered external links.

---

## Acceptance Criteria

### Global

- [ ] All five MVP routes render without error in production build
- [ ] Default language: Hebrew; `dir="rtl"` on `<html>`
- [ ] Responsive: usable at 375px, 768px, 1280px, 1920px widths
- [ ] All images use Next.js `Image` with WebP where possible; lazy-load below fold
- [ ] Lighthouse Performance ≥ 90 on mobile (homepage)
- [ ] Lighthouse Accessibility ≥ 95
- [ ] Zero critical axe violations on all MVP pages
- [ ] Unique `<title>` and meta description per page
- [ ] Open Graph tags on homepage and case studies (image, title, description)
- [ ] `profile.json` and `projects.json` are the single source of truth — no hardcoded duplicate content in components

### Homepage

- [ ] Hero displays name, title, summary, and both CTAs
- [ ] Featured projects section shows ≥ 3 projects with working links
- [ ] Mentoring social proof (250+) is visible above the fold or in first scroll

### Projects index

- [ ] All 6 projects render as cards
- [ ] Filter by type works client-side without page reload
- [ ] Filter state reflected in URL query (`?type=technical`) for shareability

### Case study

- [ ] All 6 slugs resolve (`/projects/trip-track`, etc.)
- [ ] Template renders correct sections per `type` (technical / hybrid / design)
- [ ] Narrative block shows problem, solution, outcome
- [ ] Prev/Next navigation cycles through project list
- [ ] Missing media shows placeholder, not broken layout

### About

- [ ] All experience entries and education entries from JSON render
- [ ] Skills grouped by category matching JSON structure

### Contact

- [ ] Form validates required fields before submit
- [ ] `POST /api/contact` sends email via configured service (Resend or equivalent)
- [ ] Success state shown in Hebrew after successful submission
- [ ] Error state shown in Hebrew on failure (network, validation, server)
- [ ] API key stored in env vars only — never exposed to client
- [ ] Direct links open correctly (email `mailto:`, LinkedIn/GitHub in new tab)

---

## Content Requirements

| Area | Language | Notes |
|------|----------|-------|
| UI chrome (nav, buttons, labels) | Hebrew | Only language at launch and foreseeable future |
| Project content | Hebrew | Already in `projects.json` |
| Profile content | Hebrew | Already in `profile.json` |
| Meta/SEO | Hebrew | No English `hreflang` in MVP |
| Code/tech terms | English | React, Next.js, etc. stay in English |
| Error / form messages | Hebrew | Including API success and failure copy |

**Tone:** Confident, precise, product-oriented. Avoid generic filler ("passionate developer"). Lead with outcomes and craft.

**No English site version** in MVP or near-term roadmap. If international recruiters need context, LinkedIn/GitHub serve that role externally.

---

## Technical Constraints

- **Package manager:** pnpm only
- **Framework:** Next.js 14 App Router, TypeScript strict
- **Styling:** Tailwind CSS; design tokens to be defined in `05-Design`
- **Animation:** Framer Motion — respect `prefers-reduced-motion`
- **Data:** Static import of JSON at build time; no database in MVP
- **Assets:** `public/assets/projects/` — images and media added manually per `ASSET_GENERATION_GUIDE.md`
- **Deployment:** Vercel soft launch on `*.vercel.app` preview URL; custom domain deferred
- **Contact API:** Next.js Route Handler + Resend (or equivalent transactional email)
- **Analytics:** Instrumentation defined in `09-Analytics` before launch

---

## Phased Delivery

### Phase 0 — Design (current priority)

**Gate:** No production code until design artifacts are approved.

- Visual direction and mood references in `05-Design`
- Design tokens (color, type, spacing, motion)
- Wireframes or high-fidelity mocks for all 5 MVP pages
- Component specs (nav, hero, project card, case-study sections, contact form)
- RTL / Hebrew typography rules
- Responsive breakpoints validated in design before build

### Phase 1 — Portfolio MVP (Vercel soft launch)

- All 5 portfolio routes
- 6 projects listed; P0 case studies fully polished
- Contact form via `POST /api/contact` + email service
- Core SEO + OG tags (Hebrew)
- Mobile-first responsive
- Deploy to Vercel preview URL (no custom domain)

### Phase 2 — Portfolio polish

- Resume PDF download
- Visual regression tests (Playwright)
- Analytics events (project clicks, CTA clicks, form submits)
- Custom domain + production SEO hardening
- All project media added for P0/P1 projects

### Phase 3 — Courses platform (future)

Separate PRD required before build. High-level vision:

| Capability | Description |
|------------|-------------|
| Course catalog | List of courses students can access |
| Lessons | Structured content (text, code examples, exercises) |
| Practice | In-lesson exercises and challenges |
| Submission | Students submit answers for review/grading |
| Access control | Student authentication (login, enrollment) |

**Not in portfolio MVP.** Architecture should use a clear route prefix (`/courses/*`) and avoid coupling portfolio JSON data with course data models.

### Phase 4 — Growth (optional)

- Blog or writing section
- Testimonials section
- CMS or MDX for easier portfolio content updates
- A/B testing on hero CTA copy

---

## Out of Scope (Portfolio MVP)

- **Courses section** (`/courses/*`) — future Phase 3; separate PRD
- Student authentication and answer submission
- Blog / articles
- English version of the site
- CMS admin panel
- Database (beyond email API — no Postgres/Prisma for portfolio MVP)
- Live chat widget
- Client login / dashboard
- Comments or social feed embed
- Automated resume PDF generation
- Custom domain (deferred to Phase 2)

---

## Dependencies

| Dependency | Owner | Status |
|------------|-------|--------|
| `profile.json` content finalized | נתנאל | ✅ Exists |
| `projects.json` content finalized | נתנאל | ✅ Exists |
| Hero/media assets in `public/assets/` | נתנאל | 🟡 Partial — add manually per guide |
| **Design tokens + page mocks** | `05-Design` | 🔴 **Next priority — blocks dev** |
| Architecture doc (routes, schemas) | `04-Architecture` | ❌ After design gate |
| Discovery personas finalized | `01-Discovery` | 🟡 Informed by this PRD |
| Contact form: API + email service | נתנאל | ✅ Decided — Resend (or equivalent) |
| Resend API key + env setup | נתנאל | ❌ Not started |
| Vercel project (soft launch) | נתנאל | ✅ Decided — preview URL only |
| Custom domain | נתנאל | ⏸ Deferred to Phase 2 |

---

## Decisions Log

| # | Decision | Resolution |
|---|----------|------------|
| 1 | Contact form delivery | **API route + email service** (Resend recommended) |
| 2 | Launch hosting | **Vercel soft launch** on `*.vercel.app`; no custom domain at MVP |
| 3 | Language | **Hebrew only** — no English site version in near term |
| 4 | Primary site purpose | **Portfolio first**; courses are a future separate product area |
| 5 | Build order | **Design first** — finalize `05-Design` before `06-Development` |
| 6 | Featured projects on homepage | Fixed P0 list: Trip Track, Miryam, Fast Struct, Shirans |
| 7 | Phone number on contact page | Show with click-to-call (per `profile.json`) |
| 8 | Dark mode at launch | TBD in `05-Design`; default assumption light mode |

## Open Questions

| # | Question | Impact |
|---|----------|--------|
| 1 | Curated project order on index — manual array or `metadata.year` sort? | Projects page |
| 2 | Resend vs. alternative email provider (Formspree, SendGrid)? | Contact API implementation |
| 3 | Dark mode at launch? | Design scope — resolve in `05-Design` |
| 4 | Courses: auth provider (NextAuth, Clerk, magic link)? | Phase 3 only — separate PRD |

---

## Related Documents

- [03-PRDs README](./README.md)
- [04-Architecture](../04-Architecture/) — route map + JSON schemas (to be written)
- [05-Design](../05-Design/) — tokens, typography, component specs (to be written)
- [07-Tests](../07-Tests/) — E2E plans per page (to be written)
- `ASSET_GENERATION_GUIDE.md` — visual asset standards
- `ASSET_GENERATION_GUIDE.md` — manual asset workflow

---

*Next step: **Phase 0 — Design.** Start `05-Design` (tokens, mocks, component specs). Architecture (`04-Architecture`) follows after design approval.*
