# Wishlist Data & Reporting — Extracted Knowledge

> **Source file:** `PROJ Wishlist Data and Reporting Business Summary.pdf`
> **PM:** Cara Morlack
> **Status at time of doc:** Completed project — post-launch retro included
> **Extracted by TARS:** 2026-03-16

---

## Project Summary

**Full name:** Wishlist Data & Reporting

**What:** Build the data infrastructure to capture, store, and report on Wishlist events across the Zumiez App and Website. Multiple Wishlists exist on both App and Web — this project captures user actions (create, update, delete, add item, remove item, share) and makes them reportable in Snowflake.

**Why:**
- Wishlist is a key customer engagement feature, but no event data was being captured
- Without data, OmniOps/analytics team couldn't measure adoption, engagement, or conversion
- Wishlist launched across App and Web — needed unified event tracking for both platforms

**How:**
- Event Capture via Adobe Commerce (Web) and mobile (App) → Zuplo API → Boomi Event Stream → Snowflake
- Three parallel workstreams running simultaneously (Web Dev, Platform, OmniOps)
- Phase 1 focused on Build and Share metrics; Phase 2 (future) targets conversion/Buy metrics

---

## Outcome

| Item | Result |
|------|--------|
| App Wishlist go-live | **2/3/2026** — launched early (original deadline was 2/2) |
| Web Wishlist go-live | Completed (concurrent with App) |
| Status | ✅ Complete — retro held post-launch |

---

## Architecture

```
Adobe Commerce (Web events)
  → Zuplo (API gateway)
    → Boomi Event Stream
      → Snowflake (reporting)
```

- **Zuplo** is the API gateway layer between Adobe Commerce and Boomi
- **Boomi Event Stream** ingests and processes events
- **Snowflake** is the final destination for reporting and analytics

---

## Events Captured

All events capture: **timestamp + App/Web label** (tagging added 1/28/2026)

| Event | Description |
|-------|-------------|
| Create Wishlist | New wishlist created |
| Update Wishlist | Wishlist details changed |
| Delete Wishlist | Wishlist removed |
| Add Item | Product added to wishlist |
| Remove Item | Product removed from wishlist |
| Share Wishlist | Wishlist shared |

---

## Three Workstreams

### Workstream 1: Event Capture / Push (Web Dev)

| Person | Role |
|--------|------|
| Cory N | Internal tech lead |
| Ryan M | Internal developer |
| Decima | External vendor — event capture development |

**Decima cost:** $33,339

---

### Workstream 2: Event Ingestion & Warehousing (Platform)

| Person | Role |
|--------|------|
| Damien A | Platform team |
| MJ (Michael Jackson) | Platform team |
| Connor S | Platform team |
| Breanna E | Platform team |

Responsible for Boomi Event Stream setup and Snowflake ingestion.

---

### Workstream 3: Event Reporting (OmniOps)

| Person | Role |
|--------|------|
| Alex E | OmniOps — reporting and analytics |

Responsible for building Snowflake reports and dashboards from ingested event data.

---

## Phase 1 Metrics (Launched)

| Metric Category | Metrics |
|----------------|---------|
| **Build** | Wishlist create count, add item count, remove item count, share count |
| **Share** | Share event counts and patterns |

**Phase 2 (Future — not yet built):**
- **Buy** metrics: conversion rate (wishlist → purchase)

---

## External Costs

| Vendor | Cost | Scope |
|--------|------|-------|
| Decima | $33,339 | Event capture development (Workstream 1) |
| Elixirr | $93,793 | Additional development scope |
| **Total** | **$127,132** | Combined external spend |

---

## Retro — What Went Well

1. **Cross-team collaboration** — Three workstreams (Web Dev, Platform, OmniOps) worked well together across functional boundaries
2. **Blended delivery model** — Internal + external (Decima/Elixirr) worked effectively as a unified team
3. **Early technical alignment** — Teams aligned on architecture early, reducing rework
4. **Psychological safety** — Team felt safe raising issues and concerns without judgment

---

## Retro — What to Improve

| Theme | Detail |
|-------|--------|
| **Environment separation** | Test data hit production — need cleaner separation between test and prod environments |
| **Capacity/volume planning** | Boomi confidence in throughput capacity needed earlier; Zuplo sizing wasn't fully validated upfront |
| **Deployment automation** | Manual deployment steps introduced risk; automation needed for repeatable deploys |
| **Preconditions / standards** | Teams should agree on entry criteria and standards before work starts, not mid-execution |
| **Effort tracking** | Didn't have good visibility into how hours were actually spent across workstreams |

---

## Fast Follows (Post-Launch)

| Item | Status |
|------|--------|
| Default "Favorites" wishlist — fix create event | ✅ COMPLETE (2/10/2026) |
| Historical data reload (backdated events) | In queue |

---

## Key People (surfaces from this doc)

| Person | Role / Context |
|--------|----------------|
| Cory N | Cory Nielson — internal tech lead, Workstream 1 |
| Ryan M | Internal developer, Workstream 1 |
| Decima | External vendor — event capture development |
| Elixirr | External vendor — additional dev scope |
| Damien A | Damien Alvarado — Platform team, Workstream 2 |
| MJ | Michael Jackson — Platform team, Workstream 2 |
| Connor S | Platform team, Workstream 2 |
| Breanna E | Platform team, Workstream 2 |
| Alex E | OmniOps — reporting, Workstream 3 |

---

## Key Context

- This is a **completed project** — unusual for examples folder, which has mostly in-flight content
- The **retro is embedded in the business summary doc** — Cara included it as the final section, not a separate artifact
- **App launched early** (2/3 vs. 2/2 deadline) — minor, but shows the team was ahead of schedule
- **Three parallel workstreams** is a delivery pattern to note — breaks a complex data project into clean functional lanes
- The **Zuplo → Boomi Event Stream → Snowflake architecture** is a reusable pattern for any event-based data capture initiative going forward
