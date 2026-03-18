# DSAR Project — Extracted Knowledge

> **Source file:** `PROJ CC - DSAR Kickoff.pdf`
> **PM:** Cara Morlack
> **Status at time of doc:** Phase 1 in progress — kickoff presentation (2026)
> **Extracted by TARS:** 2026-03-16

---

## Project Summary

**Full name:** DSAR (Data Subject Access Request) — Customer Consent Project

**What:** Implement the infrastructure and processes for Zumiez to handle formal data privacy requests from customers under GDPR and CCPA. Customers can submit requests across 6 categories:

| Request Type | Definition |
|---|---|
| **Access** | Customer wants to know what personal data Zumiez holds and how it's used |
| **Delete** | Customer requests their data be erased from Zumiez systems |
| **Update/Correct** | Customer wants inaccurate/incomplete data corrected |
| **Opt Out of Sharing/Selling** | Customer requests data not be sold/shared with third parties |
| **Limit Use** | Customer asks Zumiez to restrict how sensitive data is processed (gender, ethnicity) |
| **Appeal** | Customer challenges a previous DSAR decision |

**Why:**
- Regulatory requirement — consumers must be able to exercise rights through a simple, non-burdensome process
- Current processes are inconsistent, manual, and difficult to audit
- Risk of SLA non-compliance, legal exposure, and reputational damage if not addressed

**How:**
- Leverage a vendor-hosted compliant DSAR intake form and identity verification portal (OneTrust)
- Create internal manual processing workflows across all in-scope systems
- Learn from Phase 1 volume and complexity before expanding to automation (Phase 2)

---

## Two-Phase Approach

### Phase 1 — Get Compliant (Jan–Aug 2026)

| Activity | Who | Timing |
|----------|-----|--------|
| Rules & Design for DSAR intake form | Cara + Protiviti | Jan–Feb |
| Manual Processing Workflows development | Internal teams | March–June |
| Legal Review & Edits | Legal | April–May |
| Launch & Hypercare | All | June–July |

**System prioritization for workflow development:**
- Priority 1: Emarsys, Magento, CrowdTwist
- Priority 2: Firebase, Twilio, Zumz.io, Uxcam
- Priority 3: Snowflake, Epsilon, Infor, Fluent, SQL Servers
- Priority 4: HRIS

**Phase 2 — Review & Optimize** (launches after Phase 1 Hypercare)
- Evaluate request volume, types, and patterns from Phase 1
- Expand or refine workflows based on real data
- Introduce automation for resource-intensive request types

---

## Status at Kickoff

**Current:**
- Customer-facing web form design: **(Almost) Ready for Stakeholder Approval**
- Internal workflow material: In development
- Budget: ~562 hours allotted for Customer Consent overall
  - **~80 hours remaining for DSAR**
  - Puts total project in **$135K–$140K range**
- Kick off with internal project teams: scheduled post-ZHot

**Upcoming:**
- Legal review of customer-facing web form
- Kick off with internal teams to develop and execute manual workflows

---

## Decisions Made

### 1. Unified Standard Across All States (not state-by-state)
After evaluating state-specific rules vs. a unified standard, decided on **one standard across all states** that also aligns with Canadian privacy requirements. **Exception: California** — CCPA-specific requirements apply exclusively to CA residents. Pending final opinion from Protiviti.

### 2. Cancellation Flow for Unverified Requests
To reduce abandoned submissions and keep the queue clean:
- Requestor doesn't verify email within 7 days → automatic reminder sent
- No response within 5 days → request is **cancelled**
- Only active, verified requests remain in the queue

---

## Open Questions (at time of kickoff)

- What does legal review entail exactly?
- Plan for **12,000+ existing customer requests** — do we go back and fully delete customers from CrowdTwist and other systems?
- Is there a hard deadline for completion?

---

## Known Risks

- Internal resource capacity
- *(Deck asks: "What other risks are there?" — was an open discussion point)*

---

## RACI

| Resource | Role |
|----------|------|
| Michelle Eten (Executive Sponsor) | I — Informed |
| Chris V (Business Leader) | C — Consulted |
| Jesse Higgins (Delivery Leader) | I — Informed |
| Cory Nielson (Program Manager) | A — Accountable |
| Bobbi Cacatian (Product Manager) | R — Responsible |
| Cara Morlack (Project Management) | R — Responsible |
| Rob Kessler (Security) | C — Consulted |

**Team (all Responsible):** Bobbi Cacatian, Cory Nielson, Vanessa Priddy, Derek Heath, Kate Y, Greg Zeck, Nate P, Matthew Nguyen, Damien Alvarado, MJ (Michael Jackson), Aimee Guerin, Lauren Hammer, Charles Blair, Jazz F (Jasmine Flores)

---

## Key Context

- **OneTrust** is the vendor platform for the intake form and identity verification portal
- **Protiviti** is the external partner co-designing the intake form and rules
- This project lives under **Customer Consent** as a broader initiative — DSAR consumed ~80 of the ~562 total allotted hours
- The 12,000+ existing customer requests question is significant — this isn't just about new requests going forward, it implies a backlog cleanup decision
- **ZHot** is referenced as a scheduling constraint — internal kickoffs deferred until post-ZHot

---

## Key People (new names surfaced in this doc)

| Person | Role / Context |
|--------|---------------|
| Chris V | Business Leader for DSAR |
| Kate Y | Team member |
| Nate P | Team member |
| Jazz F | Team member — likely Jasmine Flores |
