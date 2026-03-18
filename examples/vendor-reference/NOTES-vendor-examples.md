# Vendor Reference Examples — Extracted Knowledge

> **Source file:** 1 vendor kickoff PDF in this folder
> **Extracted by TARS:** 2026-03-13
> **Purpose:** Institutional memory on vendor engagement patterns + Amperity CDP pilot history

---

## File: Zumiez + Amperity Pilot Kickoff (October 11–12, 2024)

### What It Was
An exploratory Customer Data Platform (CDP) pilot with Amperity, initiated in October 2024. The purpose was to evaluate whether Amperity could unify Zumiez's first-party customer data and reduce the need for future FTE data buildout.

### Key People

**Amperity Team:**
| Person | Role | Nickname in Kickoff |
|--------|------|---------------------|
| Brian Murch | Account Executive | "The Challenge Unwinder" |
| Jessica Gonchar | Pilot Engagement Manager | "The Data Gal" |
| Sadia Anees | Solutions Consultant | "The Solutioner" |

**Zumiez Team:**
| Person | Role |
|--------|------|
| Paul Kisicki | Executive Sponsor / Champion |
| Greg Zeck | Project Lead |
| Michael [last name not captured] | IT / Data SME |
| Matthew Nguyen | IT / Data SME |

### Pilot Goals
1. **Data Ingestion at Scale** — Ingest Zumiez data via Snowflake; understand real-world performance
2. **Identity Resolution + Customer 360** — Unify customer data sources into comprehensive profiles
3. **Strategic Insights** — Consolidate profiles with behavioral data to understand customer journeys

### Pilot Timeline (4 Sprints)

| Sprint | Dates | Work |
|--------|-------|------|
| Identity Resolution | 10/16–10/22 | Ingest all data; initial stitch; QA; configure blocklist; tune & iterate |
| Customer 360 | 10/23–10/29 | Merge rules; attribute definitions; C360 + default + custom attributes |
| Platform Training | 10/31–11/5 | Tenant access; live training; query demo; 50K sample to Snowflake |
| Final Readout | 11/6–11/14 | Review success criteria; share insights; plan for full implementation |

> Note from file: "Received all PII as of 11/16" — data delivery ran slightly late

### Success Criteria
- Establish accurate, up-to-date, comprehensive unified customer view
- Richer customer profiles linking transactions, attributes, channel engagements, behaviors
- Ease of access and use for the Zumiez team

### Pilot Scorecard Structure
The kickoff doc included a scorecard framework with 3 categories (Data Sources, Data Quality & Connectivity, Strategic Insights & Metrics) — each with specific deliverables marked ✓ (committed) or ❏ (pending).

### Roles & Responsibilities Model
Vendor kickoffs at Zumiez use a clear RACI-style ownership model:

| Role | Party | Responsibilities |
|------|-------|-----------------|
| Executive Sponsor | Zumiez (Paul) | Assign team, promote project, participate in kickoff/sprints |
| Project Lead | Zumiez (Greg) | Day-to-day management, timeline, leadership alignment |
| IT/Data SMEs | Zumiez (Michael, Matthew) | Data acquisition/validation, post-ingest validation, sprint participation |
| Account Executive | Amperity (Brian) | Business impact, success realization, strategic roadmap |
| Solutions Consultant | Amperity (Sadia) | Results presentation, technical alignment, solution consulting |
| Pilot Engagement Manager | Amperity (Jessica) | Sprint management, on-time delivery, solution configuration |

### Level of Effort (Zumiez Side)
| Activity | Attendees | Time |
|----------|-----------|------|
| Data Delivery | Technical SMEs | 2–4 hours per data source |
| Sprint Meetings | All | 1–2 hours each |
| Product Training | Project lead + Tech SME | 1 hour |
| Product Exploration | All | Zumiez-dependent |

---

## Why This File Lives in PMO Examples

This vendor kickoff is here because it demonstrates the **vendor engagement pattern** Zumiez uses for exploratory technology pilots:
- Executive sponsor for business credibility
- Project lead for day-to-day coordination
- Technical SMEs for data validation
- Structured sprint cadence with a final readout
- Scorecard defined at kickoff so success criteria aren't invented at the end

This is the template for how Zumiez runs a vendor pilot — applicable to future CDPs, analytics tools, or any exploratory tech evaluation.

---

## Amperity Status Note

This file documents the **pilot kickoff** (October 2024). The pilot outcome is not captured here. Based on the examples folder, Amperity did not make it to a full implementation decision — no signed charter, no ongoing project folder in `zumiez-delivery`. If anyone needs the pilot outcome, that knowledge lives with Greg Zeck, Paul Kisicki, or Matthew Nguyen.
