# Template Reference: Timeline + Resource Tracker

> **File:** `TEMPLATE - Timeline + Resource Tracker.xltx` / `.csv`
> **Format:** Excel Template (.xltx — creates a new file each use)
> **Owner:** Natalia Nakonieczny
> **Category:** Planning & Governance

---

## What It's For

A sprint-based implementation tracker that combines a Gantt-style timeline with task-level status tracking and resource assignment. Tracks planned vs. actual dates, flags delays, and visualizes progress across 9 weeks of daily columns. This is the heavy-duty tracker — use it for active, sprint-based delivery projects.

---

## When to Use

- Active delivery projects with sprint structure
- When you need to track planned vs. actual dates at the task level
- When the PM is managing multiple people's work simultaneously
- Ongoing — update weekly throughout the project

---

## Template Structure

### Header Section
| Field | Purpose |
|-------|---------|
| Today's Date | Auto-calculated reference point |
| Projected Finish | Current estimated completion date |
| Original Goal | The baseline target date set at kickoff |
| Days Remaining | Calculated days until projected finish |
| +/- Days | How many days ahead or behind schedule |

### Task Columns
| Column | What to Fill |
|--------|-------------|
| Item | Sprint header or task name (indent tasks under sprint headers) |
| Link | Link to Jira, Confluence, or other source |
| Last Notes | Latest status note |
| Lead | Person responsible for this task |
| Status | IN PROGRESS / COMPLETE / BLOCKED / NOT STARTED |
| Planned Start / End | Original target dates |
| Actual Start / End | Real dates as they happen |
| Days +/- | Calculated variance |
| Pace | ON-TIME / DELAYED (auto-calculated) |

### Daily Gantt Columns
- 9 weeks of daily Mon–Fri columns
- Visual bars (colored cells in Excel) show planned duration and actuals
- Red bars = actuals overrunning planned (purple) — indicates delay visually

### Sprint Structure
Tasks are organized into sprint headers: Sprint 0 → Sprint 6 (7 sprints total)

---

## Status Values

| Status | Meaning |
|--------|---------|
| NOT STARTED | Not yet begun |
| IN PROGRESS | Actively being worked |
| COMPLETE | Done |
| BLOCKED | Stalled — needs a blocker note in Last Notes |

---

## Tips

- The .xltx format means opening it creates a fresh copy — don't edit the template itself
- Update Actual Start/End dates as work happens — don't wait until the end
- BLOCKED status should always have a note in "Last Notes" explaining what the blocker is
- The daily columns are the visual story — the task list is the detail
- Red bars in Excel will only show if you maintain the conditional formatting — don't mess with the cell formatting when adding rows

---

## Related

- `TEMPLATE - Timeline (with example).xlsx` — simpler version, good for less complex projects
- `TEMPLATE - Weekly Project Updates.pptx` — the Gantt on slide 3 pulls from this tracker
