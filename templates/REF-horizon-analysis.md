# Template Reference: Horizon Analysis Requirements

> **File:** `TEMPLATE - Horizon Analysis- Requirements.xlsx` / `.csv`
> **Format:** Excel (wide spreadsheet — 11 active columns)
> **Owner:** Natalia Nakonieczny
> **Category:** Discovery & Requirements
> **Pairs With:** `takes/TAKE-horizon-analysis.md` (the framework behind this template)
> **Note:** Contains example data from a store ops / workforce management project (Register, Mobile Phone, WFM, MAP/TAP, UKG, Snowflake).

---

## What It's For

Structured requirements gathering template that separates current state (H1), near-future improvements (H2), and ideal-future vision (H3) — preventing the common mistake of collapsing all three into a single conversation. Forces the team to be honest about what's achievable now vs. later, and captures scope decisions (Must vs. Nice to Have) alongside the analysis.

---

## When to Use

- Early in the Discovery phase, before requirements are written
- When multiple stakeholders have different ideas of "what we're building"
- Any project touching multiple systems or personas
- Works best running two sessions: stakeholders define H3 independently, then project team documents H1/H2, then reconvene to validate

---

## Template Structure

### Header
- `*PROJECT NAME* REQUIREMENTS` — replace with actual project name

### Column Layout (11 active columns)

| Column | Label | Description |
|--------|-------|-------------|
| B | **FEATURE** | The high-level feature area |
| C | **FUNCTION** | What is being done (the specific function) |
| D | **TECHNOLOGY** | What tool/system is used today |
| E | **SALARY VS. HOURLY** | Applicability by employee type (N/A if not relevant) |
| F | **PROCESS** | How it's being done today |
| G | **PERSONA** | Who is doing it (the user type/role) |
| H | **HORIZON 1** | Current State — how it works today in practice |
| I | **HORIZON 2** | Gap / Near Future — realistic improvements in scope |
| J | **HORIZON 3** | Ideal World — best-in-class without constraints |
| K | **MUST** | Is this a must-have for the current project? |
| L | **NICE TO HAVE** | Or is this a nice-to-have / future roadmap item? |

### Horizon Definitions
| Horizon | Meaning |
|---------|---------|
| **H1** | How things work TODAY — actual practice, workarounds, pain points |
| **H2** | What THIS PROJECT will improve — achievable within timeline + resources |
| **H3** | The ultimate vision — no constraints, best-in-class |

---

## Example Technologies from Existing Data
The template contains pre-populated technology rows from a store ops / workforce project:
- Register (POS)
- Mobile Phone
- WFM (Workforce Management)
- MAP Sheet / MAP / TAP (scheduling/time tools)
- WFM & UKG
- Snowflake + Power BI

These represent the "D: Technology" column — replace with your project's systems.

---

## Tips

- Fill H1 from observation, not documentation — what people actually do vs. what the process says they should do
- H3 should be aspirational with no constraints — don't self-edit based on what you think is possible
- H2 is the hardest column — it requires honest prioritization. If everything ends up in H2, you need to scope harder
- The MUST/NICE TO HAVE columns feed directly into your project scope decisions
- Don't skip H1 because "everyone knows how it works today" — write it down. Disagreements happen.

---

## Related

- `takes/TAKE-horizon-analysis.md` — the full framework, methodology, and success criteria behind this template
- `visuals/horizon-analysis.png` — visual What/Why/How guide for this framework
- `TEMPLATE - UserStories_UserJourney (with example).docx` — H2 scope decisions here become the User Stories there
