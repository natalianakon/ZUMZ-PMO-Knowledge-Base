# App Store Project — Extracted Knowledge

> **Source file:** `App Store Deck - WIP.pdf`
> **PM:** Cara Morlack
> **Status at time of doc:** Work in Progress — active planning (2026)
> **Extracted by TARS:** 2026-03-16

---

## Project Summary

**Full name:** PROJ App Store — Digital: App & Web Project Sequencing & Plan

**What:** Establish the mobile app as a distinct, measurable sales channel and enable app-exclusive product experiences, with the **Sprayground partnership (May 2026)** as the primary business driver.

**Why:**
- Enables accurate measurement of app ROI and channel contribution
- Improves conversion and customer experience with native checkout
- Unlocks vendor partnerships and app-driven growth strategies

**3 Sub-Projects:**
1. **App Store Configuration & Sales Tracking (P1)** — Configure Adobe Commerce App Store, pass App identifier through Fluent to EDW, new PowerBI report by sales channel (Stores / Web / App)
2. **Native App Checkout (P2)** — iOS & Android native checkout + payment integration via Aurus + PCI + SOX sign-offs
3. **App Exclusive Products (P3)** — Channel-specific visibility/purchase controls in Adobe Commerce, App, Web (PLP, PDP, Wishlist, Cart, Checkout), and Sitecore

**Key constraint:** Sprayground launch (early May 2026) is the hard deadline — everything sequences around it.

**Critical dependencies:** Fluent readiness, Aurus, Data/BI resourcing, App Checkout completion (P1 and P3 both dependent on P2)

---

## Milestone Status (as of doc date)

| Milestone | Owner | Target | Status |
|-----------|-------|--------|--------|
| P1M1: Configure Adobe Commerce App Store | WebDev, Adobe | Early March | Ready for Testing — delayed by Adobe Support |
| P3M1: Channel-specific visibility controls in Adobe | WebDev/Decima | Early March | In Progress — controls in Staging |
| P2: Technical/UI Design for App Checkout + App Exclusives | App, WebDev, UI/UX, Leadership | Early March | In Progress — NO business approval yet |
| P2: Native App Checkout Dev (iOS & Android) | App/Elixirr | March | In Progress — **15% complete**, estimating mid-April or later |
| P2 MILESTONE: App Checkout LIVE | App/Elixirr, Accounting, Security, Aurus | April | In Progress — dependent on P1M1, design, Aurus, financial/security |
| P1M2: Adobe/Fluent connector passes App Store identifier | Vanessa/Decima | April | Not Started — Fluent dependent |
| P1M2: Fluent accepts App Store identifier | Greg/OMS Dev | April | Not Started |
| P1M2: EDW captures app channel attributes in sales files | Greg/Lauren | April | Not Started |
| P1M2: Validate app order flow (Adobe → Fluent → Apropos as Web Orders) | WebDev, OMS Dev, Data Eng, BizApps | April | Not Started |
| P1M2: Update Real Time Stash — new Sales Channel ID (App = 5) | TBD (?) | April | Not Started |
| P1M3: PowerBI report — sales by channel (Stores, Web, App) | Platform Team / PowerBI | April | Not Started — Fluent + App Checkout dependent |
| P3M2: App & Web leverage channel controls (web side) | WebDev | Early April | In Progress for Web |
| P3M2: App leverage channel controls (app side) | App/Elixirr | Early April | Not Started — needs designs |
| P3M3: Sitecore integration (product feed, ingestion, pages, widgets) | WebDev, App/Elixirr, Merch, Commerce IT, Sitecore | April | Research |
| **App Exclusive Products LIVE** | All | **Early May** | In Progress — Fluent dependent |

---

## Monthly Risk Flags

### February — Foundation & Design Completion
- **Design drag risk:** If design slips past early March, planning can't firm up — cascades into April/May
- **Hidden dependency risk:** Adobe → Fluent handoff assumptions may mask downstream constraints
- **Ownership ambiguity:** Reporting and EDW ownership gaps (called out in meeting) could delay P1M2 readiness

### March — Planning & Dependency Alignment
- **Capacity risk:** Platform / Sitecore / Data teams operate sprint-to-sprint; need to reserve capacity now
- **Planning compression:** Late design = rushed planning = unreliable estimates
- **Fluent timing uncertainty:** Reporting milestones can't firm up until Fluent stability confirmed

### April — Checkout Completion & Tracking Expansion
- **Critical-path risk:** Any slip in App Checkout delays channel sales tracking AND App Exclusive validation
- **Integration risk:** Payment, accounting, and security validation may surface late-stage blockers
- **Testing load risk:** QA effort may exceed assumptions at end-to-end

### May — App Exclusives & Sprayground Delivery
- **Single-date risk:** May deadline has minimal buffer for Sitecore or merchandising issues
- **Experience risk:** "Special" app-exclusive UX expectations may expand scope late
- **Stabilization risk:** Limited space for post-launch fixes before partner exposure

---

## Proposed Sequencing

1. **App Checkout (foundational)** — native checkout + payment integration
2. **Parallel prep** — data mapping, UX decisions, Sitecore analysis
3. **App Channel Sales Tracking** — channel attribution → EDW → PowerBI
4. **App Exclusive Products** — commerce rules → App/Web → Sitecore → Sprayground launch

---

## Team & RACI

**Executive Sponsor:** Michelle Eten
**Project Manager:** Cara Morlack

| Department | Leadership | Resources | Sub-Projects |
|------------|-----------|-----------|-------------|
| Stakeholders | Michelle Eten, Paul Kisicki, Stuart Martin, Craig Mumford, Jesse Higgins, Jimbob Hume, Brayman Seipak | Cycle 2 team | 1–3 |
| IT (Downstairs) | Rory Hudson, Rob Kessler, Bobbi Cacatian, Greg Zeck | Sean (P1), Rob/Rory (P2), Bobbi (P1–3) | P1 (Greg), P2 (Rob/Rory), P1-3 (Bobbi) |
| Digital/App/UX (Upstairs) | Cory Nielson, Derek Heath, Vanessa Priddy, Greg | Casey Bennett (P2&3), Ryan McFarlane (P1–3), Shane Swezey (P1,~3), Melissa (P1–3), TBD Reporting resource | 1–3 |
| External — Decima | Cory Nielson | Weis, BSA, PM | P1 & P3, support P2 |
| External — Elixirr | Derek Heath | Full team | P1–3 |
| External — Aurus | Derek Heath | Support team | P2 |
| Engineering (Downstairs) | Damien Alvarado | Matthew Nguyen, MJ, Damien | All |
| Finance | Craig Mumford | Nyco | P2 (SOX/financial sign-off) |

---

## Open Items (in deck)

- Business approval for Technical/UI Design still pending as of doc date
- Budget for all sub-projects listed as TBD
- Reporting/EDW resource owner not yet identified
- Real Time Stash Sales Channel ID update owner listed as "?"
- Several slides labeled "Based on OLD Deadline" — sequencing was still being revised

---

## Key People (new names surfaced in this doc)

| Person | Role / Context |
|--------|---------------|
| Jimbob Hume | Stakeholder — Sub-Project 3 |
| Brayman Seipak | Stakeholder — Sub-Project 3 |
| Casey Bennett | Digital/App/UX team — Sub-Projects 2 & 3 |
| Vanessa Priddy | Digital/App/UX — Sub-Projects 1 & 3 |
| Melissa [last name not captured] | Digital team — Sub-Projects 1–3 |
| Nyco [last name not captured] | Finance — P2 financial/SOX testing |
| Weis [last name not captured] | Decima (external partner) |
