# Template Reference: User Stories & User Journey

> **File:** `TEMPLATE - UserStories_UserJourney (with example).docx` / `.pdf`
> **Format:** Word (table format, multi-page)
> **Owner:** Natalia Nakonieczny
> **Category:** Discovery & Requirements
> **Note:** This file contains a completed real-world example (Estimated Delivery Date project) — not a blank template. Use it as a reference for format and level of detail.

---

## What It's For

Captures requirements from the *user's perspective* — what they need to accomplish and how the system should respond step by step. Forces the team to think through every scenario before development starts, surface edge cases, and align on expected behavior. Used during requirements gathering before work is handed to engineering.

---

## When to Use

- During the Discovery phase, after the Project Charter is approved
- Before technical requirements / specs are written
- When multiple user types interact with a feature differently (guest vs. logged-in, desktop vs. mobile, etc.)
- Input for UI/UX Creative Brief — User Stories become Functional Requirements

---

## Template Structure

4 columns per row:

| Column | What to Fill |
|--------|-------------|
| **Scenario** | Name of the user state or situation (e.g., "Logged-In User w/ Default Address") |
| **User Story** | Written in the standard format: *"As a [user type], I want [goal] so that [outcome]"* |
| **User Journey** | Step-by-step numbered list of exactly what happens in the system |
| **Notes** | Assumptions, open questions, decisions made, scope clarifications |

---

## Real-World Example: Estimated Delivery Date Project

This file contains 8 fully documented scenarios from the EDD project — excellent reference for the expected level of detail:

| Scenario | Key User Story Theme |
|----------|---------------------|
| Logged-In User w/ Default Address | Auto-populate delivery estimate from saved address |
| Guest User w/ Browser Location Detection | Use browser geolocation for delivery estimate |
| Guest User using IP Geo-Location | Fall back to IP location when browser denied |
| Guest User Unsuccessful Geo-Location w/ Manual Zip Entry | Manual zip entry when all auto-detection fails |
| Manual Zip Code Entry | Any user manually overrides delivery zip |
| Package Deal PDP | Show most conservative date for bundled items |
| Multiple Items in Cart | Most conservative date across all cart items |
| Upgrade Shipping Options | Display shipping options with dates, cut-offs, and costs |
| Fallback Delivery Display (Unsupported Zip / API Timeout) | Graceful fallback message when system can't estimate |

The example also includes a **Questions** section at the end — open items the team worked through during the session. This is great practice: capture open questions in the doc as you write stories, then resolve and note the decision.

---

## Tips

- Write one row per distinct scenario — resist combining multiple user types into one row
- The User Journey is the most valuable column — step-by-step forces you to find the gaps
- Notes = the memory of decisions made during requirements. Don't skip it.
- "What is the EDD experience for a Package Deal?" in the example shows how open questions get captured and resolved — use the same pattern

---

## Related

- `TEMPLATE - UI_UX Creative Brief Request Form.docx` — User Stories become Functional Requirements in the brief
- `TEMPLATE - UAT (with example).xlsx` — UAT test cases should map 1:1 to User Scenarios defined here
- `TEMPLATE - Horizon Analysis- Requirements.xlsx` — horizon analysis feeds into which scenarios are H2 vs. H3
