# Charter Examples — Extracted Knowledge

> **Source file:** 1 charter PDF in this folder
> **Extracted by TARS:** 2026-03-13
> **Purpose:** Format reference + institutional memory on how Zumiez project charters are structured

---

## File: POS/SMS Project Charter (SMS Invite Implementation)

**Date:** April 2025
**Status at time of upload:** Draft / In Review / Approved

---

## Project Summary

**What it was:** Redesign of in-store loyalty sign-up — shift from email-first to SMS/mobile-first. Instead of the cashier manually entering customer info at the register, the new flow sends a sign-up link via SMS at checkout. Customer completes it on their phone.

**Why it mattered:**
- 74% iOS, 51% Android reviews mentioned login issues
- Login success rate: 68–70% (FY2024) — low
- POS sign-ups had 29% bounce rate from undeliverable emails
- Only 13% click-through on email — customers weren't checking email
- Root cause: bad data entered at POS + customers not using email for this kind of engagement

---

## Charter Structure (The Full Template)

This charter demonstrates all sections of the Zumiez Project Charter template, fully populated:

### TL;DR
One paragraph — the problem, the solution, and the expected outcomes. This is the section stakeholders read if they only read one thing.

### Project Goals (5 goals)
1. Faster access to Zumiez experience via app
2. Increase quality customer accounts
3. Improve transparency around app downloads + account creation
4. Decrease customer care inquiries
5. Customer data alignment across POS, Adobe Commerce, CrowdTwist

### Guiding Principles (5 principles)
1. Meet Them Where They Are — SMS, mobile, in the moment
2. Keep It Effortless — for customers AND cashiers
3. Let the Customer Take the Lead — self-entered data via SMS
4. Compliance Isn't Optional — TCPA, data privacy, proactive not reactive
5. Reporting Must Work — actionable and integrated, not vanity metrics

### Deliverables (5 major deliverables)

| Deliverable | What It Includes |
|-------------|-----------------|
| **POS Changes** | New phone number prompt, customer status display (No Account / Stash / Has App), basic validation, backend transaction+Stash data logic |
| **SMS Service (Twilio)** | Real-time personalized SMS with sign-up link; dynamic deep link (iOS vs. Android); tracking (CTR, conversions by store/region/device); TCPA/CAN-SPAM/CPRA compliance |
| **Reporting Dashboards** | Phone # collected, SMS delivery/open/CTR, app installs, account creations, point activations, breakdowns by store/region/device/source, exception reports |
| **Store Ops / Training** | Updated playbook, one-pagers, FAQ; change management (rollout timeline, pilot stores, feedback loop); DMs/Retail Trainers per region |
| **Data Clean-Up** | De-duplicate phone numbers; link legacy transactions post-signup; email-to-phone linking logic; define system of record across CrowdTwist/Adobe Commerce/POS |

### Costs & Budget

| Line Item | Type | Amount |
|-----------|------|--------|
| POS Engineering | CapEx (one-time) | $70K |
| SMS Engineering | CapEx FY2025 (one-time) | $50K |
| Twilio | OpEx FY2025 (variable) | $10.2K |
| Cloud Hosting, Snowflake, Boomi | OpEx | TBD |

### Scope, Exclusions & Risks

**In Scope:**
- POS customer create/search screens
- Customer account create process
- New SMS service (Twilio)
- Expanded reporting + Store Team Dashboard updates
- Store team training
- Data clean-up

**Out of Scope (Explicitly):**
- Additional SMS marketing
- SMS paperless receipts
- POS screen design changes beyond fields/colors/fonts

**Risks:**
- SMS legislative changes
- Pre-holiday POS build delays
- Variable cost OPEX changes
- Increased Solutions Desk contacts around new process

**Additional Considerations:**
- TZS/Points system impact
- Email new-to-file impact

### Project Team

| Role | Person |
|------|--------|
| **Sponsor** | Stuart Martin |
| **Project Lead** | Cory Nielsen |
| **Manager** | Natalia Nakonieczny |
| **Business Partner** | Josh Meyers |
| **Team** | Bobbi Cacatian, Derek Heath, Elixirr (external dev), Damien Alvarado |
| **Stakeholders** | Brayman Siepak, Michelle Eten, Paul Kisicki |

---

## What This Example Shows

| Observation | Detail |
|-------------|--------|
| **Guiding Principles prevent scope creep debates** | "SMS paperless receipts = out of scope" is easier to enforce when a Guiding Principle says "Keep It Effortless for cashiers." The principle is the reasoning. |
| **Deliverables are detailed** | Each of the 5 deliverables includes sub-items — not just "build the SMS service" but what's inside it (tracking, compliance, deep link logic) |
| **Budget split CapEx vs. OpEx** | Engineering costs are CapEx (one-time build); Twilio is OpEx (ongoing, variable) — the charter captures both clearly |
| **Risks are honest** | Legislative changes, holiday timing pressure, SD contact spike — not generic risks, but project-specific |
| **Out-of-scope is explicit** | Three bullet points that say what this project is NOT building — this prevents scope creep and "can we just add..." conversations |
| **Sponsor ≠ Lead ≠ Manager** | Three distinct roles: Stuart (strategic authority), Cory (owns execution), Natalia (PM governance). Classic PMO structure. |
| **External dev is on the team** | Elixirr listed as a team member with the rest — external partners aren't separate from the team |
