# Requirements Examples — Extracted Knowledge

> **Source files:** 3 files in this folder (2 PDFs + 1 CSV)
> **Extracted by TARS:** 2026-03-13
> **Purpose:** Format reference + institutional memory on how Zumiez documents requirements

---

## File 1: DTG Data Integration Requirements

**File:** `EXAMPLE - 2.11.DTG_Data_Integration_Requirements .pdf`
**Date:** January 30, 2025
**Requestor:** Jonathan Ayre

### What It Is
A technical requirements document for automating Purchase Order intake from Snowflake into Airtable. Eliminates ~500 manually batched POs per year.

**Business Value:**
- $30,000/year in labor savings
- Reduced errors
- Real-time data availability

### Technical Specifications

| Attribute | Value |
|-----------|-------|
| Source | Snowflake (ZUMZ_US, ZUMZ_CA tables) |
| Destination | Airtable (`appHpBG0rZYoAxXUm/Production`) |
| Direction | Bi-directional |
| Max Volume | 100 records/sync/day |
| Sensitivity | Medium |
| Endpoint | `https://api.airtable.com/v0/appHpBG0rZYoAxXUm/Production` |
| Auth | API Key (stored in Postman — connect with Jonathan Ayre) |
| Rate Limits | 5 requests/second per base |
| Sync Frequency | Hourly (scheduled job) |
| Expected Latency | < 5 min per batch |
| Error Handling | Auto-retry 3x → DLQ for persistent failures |
| Monitoring | PowerBI Boomi dashboard + email alerts + daily API health checks |

**Data Mapping:** 25 fields (po_id, po_vendor, SKU sizes XS–4X, vendor instructions, dates, etc.)

**Status Filter:** `po_status NOT IN ('CAN', 'PST', 'REC')` — only active POs flow through

**Rollback Plan:** Resort to Excel manual process (`US CA Apropos PO Query.xlsb`)

### What This Example Shows
A complete technical requirements doc includes: business case upfront, data mapping table, API specs, error handling, rollback plan, and sample JSON payload. This is the format for integration requirements — not just "connect X to Y."

---

## File 2: Meal & Rest Breaks — Infor/Covalence Open Items (NOW/NEXT/LATER)

**File:** `EXAMPLE - PROJ - Meal_Rest Breaks - Infor_Covalence Open Items - NOW_NEXT_LATER.pdf`

### What It Is
A WFM Discovery Workshop output documenting requirements across 3 horizons for Meal & Rest Break compliance features. Effectively a Horizon Analysis for a single WFM workstream.

### Key Features Documented

| Feature | NOW (Current Sprint) | NEXT (Near Term) | LATER (Future Vision) |
|---------|---------------------|-----------------|----------------------|
| **Attestation** | Remove "skip" option (binary yes/no); clear legacy bypassed attestations | Stand-alone attestation action (DC-specific); clock-out attestation option | Expand Time Track to retail |
| **Meal Break Waivers** | TBD | Research WFM built-in waiver process | Store-level waiver; migrate DC waiver into WFM |
| **Scheduling** | Change default PointView to include meal breaks | Automated compliant break scheduling | Annual compliance law review integration (Bloomberg auto-update) |
| **Meal Break Management** | 30-min break clock-in restrictions with prompts | Enhanced clock actions (meal break in/out visible on Time Track) | POS prompts for which employees need breaks |
| **Rest Breaks** | N/A (open questions) | TBD | TBD |

### Infrastructure Context (Institutional Knowledge)
- **Calculation groups** are heavily blended (DC & retail mixed) — separating them requires a dedicated project and budget
- **Global vs. isolated settings:** Global impacts all calc groups; Home Office can isolate
- **DC infrastructure challenge:** 2–3 workstations for 150–200 employees, with a 5-minute clock-in window — very different from retail
- **Badge vs. sales code:** DC uses badge; retail uses sales code — affects how WFM tracks employees
- **Time Track feature:** New multi-tenant feature; customizable per location/group; currently DC-only

### What This Example Shows
- Horizon Analysis applied to a single system feature set (WFM), not just project-level requirements
- "NOW" is what we're implementing in the current sprint, not just current state
- Infrastructure constraints (blended calc groups, DC limitations) documented upfront — these directly constrain what's possible in NEXT and LATER
- Open questions captured explicitly (Rest Breaks column = "N/A" until more is known)

---

## File 3: Meal & Rest Breaks — Horizon Analysis (Requirements)

**File:** `EXAMPLE - Template - Meal & Rest Breaks - Requirements - Horizons Analysis copy.csv`

### What It Is
A comprehensive requirements matrix for the Meal & Rest Break Compliance project. Uses the Horizon Analysis template with real project data filled in across 9 functional areas and multiple personas.

### Functional Areas Covered
1. Clocking In/Out (register + mobile)
2. Review Time Cards (DM and SM views, compliance checking)
3. Managing Meal/Rest Breaks (scheduling, operations balance)
4. Communicating Breaks (schedule publishing, real-time communication)
5. Scheduling (WFM generation + manual adjustments)
6. Reporting Missed Breaks (employee attestation, manager notification)
7. Waiving Breaks (voluntary waiver processes)
8. Paying Premiums (payroll processing for missed break penalties)
9. Internal Auditing (compliance review processes)

### Personas Documented
- Sales Associates
- Assistant Store Managers (ASMs)
- Store Managers (SMs)
- District Managers (DMs)

### Technologies Mapped
- Register (POS)
- Mobile Phone
- WFM (Workforce Management)
- MAP Sheet / TAP Sheet
- Snowflake
- Power BI / Reporting

### Three Horizons Summary
| Horizon | Characterization for This Project |
|---------|----------------------------------|
| **H1 (Current State)** | Mixed usage, manual processes, inconsistent compliance — what actually happens in stores today |
| **H2 (Near Future / This Project)** | Better visibility, increased automation, improved defaults — what this project delivers |
| **H3 (Ideal World)** | AI-driven, real-time, fully integrated, potentially biometric-enabled — no constraints |

### What This Example Shows
- How the Horizon Analysis template looks when fully populated with real data
- A compliance-driven project requires documenting every persona's experience separately — what works for a Sales Associate ≠ what works for a DM
- H3 should be genuinely aspirational ("biometric-enabled") — not just "a little better than H2"
- The "MUST" column for this project was heavily influenced by CA legal requirements — compliance requirements always become Must-Haves

---

## Cross-File Patterns: Requirements Documentation

| Pattern | Observation |
|---------|-------------|
| **Business case first** | Both documents (DTG integration + Horizon Analysis) lead with why — business value, savings, compliance need |
| **Horizon Analysis for WFM** | Used twice (Infor/Covalence NOW/NEXT/LATER + the full CSV) — WFM is complex enough that it always needs horizon thinking |
| **Rollback plan** | DTG integration doc includes explicit rollback (Excel file) — good practice for any integration |
| **Open questions captured** | Rest Breaks column = "N/A / open questions" — don't fill in what you don't know, just mark it |
| **Infrastructure constraints as requirements** | DC blended calc groups, badge vs. sales code — these aren't just gotchas; they shape what's possible and belong in the requirements |
| **Jonathan Ayre** | Requestor and Airtable API contact for DTG integration (January 2025) |
