# Weekly Update Examples — Extracted Knowledge

> **Source files:** 3 weekly update PDFs in this folder
> **Extracted by TARS:** 2026-03-13
> **Purpose:** Format reference + institutional memory from 3 active projects

---

## Format: What a Zumiez PMO Weekly Update Looks Like

Based on all 3 examples, the standard structure is:

| Section | Content |
|---------|---------|
| **Header** | Project name, update number (#11, etc.), date |
| **Workstream Summary Table** | One row per workstream — name, launch target, RAG status |
| **Overall Project Status Grid** | Scope / Schedule / Budget — each Green/Orange/Red |
| **Latest Updates Table** | What was completed this week, what's in progress |
| **Upcoming Milestones** | Target dates with notes/dependencies |
| **Visual Timeline / Gantt** | Date range showing task bars (usually matches the Template Timeline with example) |

The POS/SMS update also included a **pilot deployment schedule by region** (store-by-store rollout). Use this when tracking phased go-live.

---

## Example 1: POS/SMS Weekly Updates

**Date:** July 11, 2025 | Update #11

**Workstreams:** POS, SMS, Reporting, Store Ops, Data Clean-Up

**Status at Update #11:**
- POS: Ready for Go-Live ✅
- SMS: Ready for Go-Live ✅
- Reporting: Interim (data warehoused EOM August; manual reporting in the meantime)
- Store Ops: Go-live prep in progress
- Data Clean-Up: Deferred to post-production

**Key Decisions / Context:**
- All Doors target deployment: August 12
- Phased rollout: Pilot 7/14 → 25 US + 6 CA stores by 7/23 → remaining by 7/31
- SMS app account backfill: 385K done, 340K remaining (est. complete 7/13)
- Stash phone # formatting issue: Resolved
- Timeline span: 6/12/25 – 9/20/25

**What This Example Shows:**
- Parallel workstreams with different go-live statuses
- Data clean-up explicitly scoped out to post-production (good scope decision — documented in the update)
- Phased store rollout visible in the milestone section

---

## Example 2: DTG Weekly Updates

**Date:** June 20, 2025 | Update #11

**Project:** DTG (Direct-to-Garment) Process Improvements

**Workstreams:** Integrations, Extensiv

**Status at Update #11:**
- Integrations: Complete ✅ (target was 1st week of May — delivered)
- Extensiv: In Engineering Development 🔶 (target mid-July)

**Key Decisions / Context:**
- 6/13 dev completion milestone missed — new estimate 7/3
- UAT scheduled: 7/7–7/11
- Team trip to Corona 6/24–6/26 (change management / on-site)
- Rob (security) engaged for Okta/tablet permissions
- Technical: Boomi connection setup in progress; Snowflake tables for Extensiv APIs in dev; PBS data clean-up pending

**Timeline:**
| Milestone | Date |
|-----------|------|
| Extensiv requirements complete | 5/23 |
| Extensiv dev complete | 7/3 (revised) |
| UAT | 7/7–7/11 |
| Extensiv go-live | 7/22 |

**What This Example Shows:**
- A missed milestone documented and re-baselined cleanly (6/13 → 7/3) — no drama, just re-set
- Cross-functional dependency (security/Okta) visible in the update
- Boomi and Snowflake both in scope for a DTG process improvement project (not just operational)

---

## Example 3: CA Wages and Hours Program Updates

**Date:** November 7, 2025 | Update #7

**Workstreams:**
1. Wage Statements & Regular Rate
2. Meal & Rest Breaks (3 sub-tracks: Systematic / Behavioral / Process)

**Status at Update #7:**
- Roadmap: Green ✅ (work date confirmed, timeline set)
- Resources: Green ✅ (period close will require payroll resources — flagged)
- Budget: Green ✅ (cost center identified)

**Key Context:**
- Covalence delivering review and implementation steps (10/30 delivery)
- Jackson Lewis (legal counsel) review required before go-live
- Period close 11/3–11/7 (payroll processing window — a real dependency)
- Deliverable testing file estimated mid-week 11/5

**Upcoming Milestones:**
- Test file delivery: ~11/5
- Period close: 11/3–11/7
- Full implementation: Post-pilot

**What This Example Shows:**
- Compliance projects have legal review as a formal gate (Jackson Lewis) — not optional
- Period close is a hard dependency for payroll projects — must be scheduled around it
- "Budget: Green" with a cost center documented = a clean budget status, not hand-waving

---

## Cross-Project Observations

| Pattern | What Was Seen |
|---------|---------------|
| **Update numbering** | All 3 were "Update #11" — purely coincidental, but all were mid-execution |
| **RAG status** | Used consistently across all 3 — Scope / Schedule / Budget each get their own RAG |
| **Deferred scope** | Data Clean-Up on POS/SMS scoped to post-production — documented in the update, not hidden |
| **Missed milestones** | DTG showed a clean re-baseline — no panic, just update the date and document why |
| **Legal dependencies** | CA Wages & Hours shows Jackson Lewis review as a gate — compliance projects need legal in the milestone list |
| **Vendor dependencies** | Covalence (CA), Boomi connection (DTG) — vendor work is milestone-tracked, not just assumed |
| **Phased rollout** | POS/SMS showed a store-by-store pilot → wave rollout in the milestone section — good for change management visibility |
