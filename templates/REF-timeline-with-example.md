# Template Reference: Timeline (with example)

> **File:** `TEMPLATE - Timeline (with example).xlsx` / `.csv`
> **Format:** Excel (includes real SMS project data as example)
> **Owner:** Natalia Nakonieczny
> **Category:** Planning & Governance
> **Note:** This file contains a real example from the SMS/POS project — use as a format reference.

---

## What It's For

A visual Gantt-style timeline for project planning. Data-driven — you enter task data (start date, end date, label) and the chart renders the visual bars automatically in Excel. Includes milestone markers. Lighter-weight than the Timeline + Resource Tracker — use this when you need a clean visual without sprint/daily tracking.

---

## When to Use

- Stakeholder presentations where you need a clean timeline visual
- Projects that don't need daily granularity (use Timeline + Resource Tracker for that)
- When you want a shareable at-a-glance view of phases and milestones
- Input for Slide 3 of the Weekly Project Updates deck

---

## Template Structure

Two data sections that drive the chart:

### Tasks Section
| Column | What to Fill |
|--------|-------------|
| Start | Task start date |
| End | Task end date |
| Duration | Number of days |
| Label | Task name (shows on the chart) |
| Vert. Position | Vertical placement on chart (negative = above baseline) |
| Vert. Line | Vertical offset for label line |

### Milestones Section
| Column | What to Fill |
|--------|-------------|
| Date | Milestone date |
| Label | Milestone name (shows as a marker on the chart) |
| Position | Vertical position on chart |

---

## Real-World Example: SMS Project (Apr–Aug 2025)

The example in this file is from the SMS/POS integration project. Tasks and milestones captured:

**Phases:**
- Apr 7–18: Link solution, app store setup, phone # validation
- Apr 21–May 2: SMS service data, re-engagement messaging, Braze Channel/Campaign IDs
- May 5–Jun 13: Twilio config, SMS API build, opt-out testing, has-app flag deploy
- Jun 16–Aug 8: Back-fill customer data, store QR code workflow, SMS admin console, Business Service Owner

**Milestones:**
| Date | Milestone |
|------|-----------|
| Apr 18, 2025 | SMS Service Requirements Defined |
| May 2, 2025 | SMS Service Architecture Defined |
| May 16, 2025 | SMS Service Development |
| May 30, 2025 | SMS Service Testing |
| Jun 13, 2025 | SMS Service Deploy & Handoff |
| Jul 14, 2025 | Store Piloting Begins |

---

## Tips

- Add new task rows above the "Insert new rows above this one" placeholder row — this keeps the chart data range intact
- Same rule for milestones
- Vertical Position values control spacing on the chart — keep them negative and spread apart to avoid label overlap
- Duration is cosmetic in the CSV but used for chart width in Excel

---

## Related

- `TEMPLATE - Timeline + Resource Tracker.xltx` — the heavy-duty sprint version of this, with daily tracking and resource assignment
- `TEMPLATE - Weekly Project Updates.pptx` — Slide 3 is a snapshot of this timeline
