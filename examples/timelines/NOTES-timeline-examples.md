# Timeline Examples — Extracted Knowledge

> **Source files:** 2 CSV timeline files in this folder
> **Extracted by TARS:** 2026-03-13
> **Purpose:** Format reference + institutional memory on how Zumiez timelines are structured

---

## File 1: Meal and Rest Break Compliance — Timeline

**Workstream:** Meal and Rest Breaks (part of CA Wages & Hours Program)
**Date Range:** October 2025 – January 2026

### Key Milestones

| Date | Milestone |
|------|-----------|
| 10/6/25 | Systematic — DC x Payroll WFM Configuration Workshop |
| 10/10/25 | Behavior — Tool Mock-Ups Due (Stores) |
| 10/16/25 | Systematic — Initial outreach to Infor on open questions |
| 10/17/25 | Behavior — Tool updates to Infosite complete |
| 11/7/25 | Systematic — Visibility of Missed Meal/Break for DC Supervisors turned on |
| 11/10/25 | Process — Reporting Dashboard meeting with Analysts + handoff |
| 11/21/25 | Behavior — Leadership communications delivered (RM/DM/SM) |
| 12/5/25 | Behavior — Leadership comms (DC) + WFM Capabilities Workshop |
| 12/17/25 | Systematic — NOW/NEXT/LATER document delivered to Infor |
| 1/7/26 | Systematic — Infor presents findings and recommendations |

### What This Example Shows
- A compliance project timeline has multiple tracks running simultaneously: **Systematic** (technology/configuration), **Behavioral** (change management/training), and **Process** (reporting/auditing)
- Leadership communication cascade is a milestone — not a background activity
- Vendor deliverables (Infor findings) are end-of-timeline events, not mid-project

---

## File 2: Regular Rate and Wage Statements — Timeline

**Workstream:** Regular Rate + Wage Statements (Wages & Hours Program)
**Date Range:** October 2025 – January 2026

### Key Work Packages

| Task | Start | End | Duration |
|------|-------|-----|----------|
| Covalence Requirements Review | 10/3/25 | 10/8/25 | 5 days |
| SOW Review with CTO | 10/8/25 | 10/14/25 | 6 days |
| Covalence Development Work | 10/28/25 | 11/14/25 | 18 days |
| Period Close | 11/3/25 | 11/7/25 | 5 days |
| UAT of Covalence Work | 11/10/25 | 11/13/25 | 4 days |
| Bonus Code Updates and Testing | 11/12/25 | 11/19/25 | 7 days |
| UAT of UKG Updates | 11/19/25 | 11/21/25 | 3 days |
| Preparation and Jackson Lewis Review | 11/21/25 | 11/25/25 | 6 days |
| Further Paycode Testing | 11/25/25 | 12/5/25 | 10 days |
| Preparation for Production Release | 12/5/25 | 12/19/25 | 15 days |
| RROP Codes Finetuning | 12/19/25 | 1/5/26 | 15 days |

### What This Example Shows
- Compliance/payroll timelines are tightly dependent on the **payroll period close** — it's both a milestone and a constraint that affects surrounding tasks
- **Legal review (Jackson Lewis)** is a formal gate before production release — give it 6 days minimum
- CTO review is in the critical path for SOW — not something to skip
- Vendor development (Covalence, 18 days) is the longest single task — plan the timeline around it
- UAT is ~4 days per vendor integration (Covalence: 4 days; UKG: 3 days)

---

## Shared Observations Across Both Timelines

| Pattern | Note |
|---------|------|
| **CA Wages & Hours = two separate timelines** | One for Meal & Rest Breaks, one for Regular Rate/Wage Statements — two workstreams tracked separately |
| **Compliance needs behavioral + systematic milestones** | Not just "configure the system" — behavior change has its own milestone track |
| **Period close as a hard constraint** | Payroll period close is a blackout window for some tasks — it must be on the timeline |
| **Legal is a milestone, not a checkbox** | Jackson Lewis review has a duration (6 days) and is in the critical path |
| **Infor and Covalence both vendor-tracked** | External vendor deliverables are formal milestones with dates — no "TBD, whenever they're ready" |
