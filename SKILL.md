---
name: zumiez-pmo
description: |
  Project Management Office — project governance, portfolio management, and delivery standards.
  Use when: (1) Project intake or approval processes, (2) Portfolio prioritization or resource allocation,
  (3) Project governance standards (status reporting, stage gates, escalation),
  (4) Cross-project dependency tracking, (5) Capacity planning,
  (6) PMO templates (charters, status reports, business cases),
  (7) Program-level coordination across delivery teams,
  (8) "How do we decide what to work on?" questions,
  (9) Project health or portfolio health assessments,
  (10) Quin Tuckman or PMO team questions.
  NOTE: Execution of individual projects lives in zumiez-delivery. PMO governs HOW projects are run.
---

# Zumiez PMO

The Project Management Office governs how projects are selected, prioritized, tracked, and delivered across Zumiez IT. PMO doesn't execute projects — that's delivery. PMO sets the rules of the game.

**PMO Lead:** Quin Tuckman

## PMO vs. Delivery

This is the most important boundary in the skill:

| PMO Owns | Delivery Owns |
|----------|--------------|
| Project intake & approval process | Executing approved projects |
| Portfolio prioritization framework | Individual project plans and timelines |
| Status reporting standards | Actual status reports for each project |
| Stage gate definitions | Passing through stage gates |
| Resource allocation framework | Day-to-day resource management |
| Cross-project dependency tracking | Resolving dependencies within a project |
| Governance standards (how projects run) | Delivery patterns (how work ships) |
| Portfolio health view | Project-level health |

**Rule of thumb:** If it's about *which* projects and *how they're governed* → PMO. If it's about *shipping the work* → Delivery.

## PMO Intake Standard (Tier: Standard)

**Before adding new PMO content, TARS asks a quick gut check.**

### The Questions

1. **What are we adding?** — A governance standard, a portfolio artifact, a process, a template?
2. **Does this cross all projects or is it project-specific?** — Project-specific goes in `zumiez-delivery/active/{project}/`.
3. **Who needs to know?** — Quin Tuckman + affected delivery managers.

### Where Answers Go

Context captured in the doc's header or Process Metadata block.

## Document Structure

```
references/
├── standards/                     # HOW PROJECTS ARE GOVERNED
│   ├── project-intake.md            # How projects get proposed and approved
│   ├── status-reporting.md          # What status reports look like, cadence
│   ├── stage-gates.md               # Stage gate definitions and criteria
│   ├── escalation.md                # When and how to escalate
│   └── resource-allocation.md       # How resources are allocated across projects
├── portfolio/                     # THE BIG PICTURE
│   ├── portfolio-view.md            # Current portfolio — all active projects, status, priority
│   ├── prioritization-framework.md  # How we decide what to work on
│   └── capacity-planning.md         # Team capacity and allocation
├── processes/                     # PMO WORKFLOWS
│   ├── project-lifecycle.md         # End-to-end project lifecycle
│   ├── dependency-management.md     # Cross-project dependency tracking
│   └── lessons-learned.md           # How retros feed back into PMO standards
├── takes/                         # Perspectives & analyses (TAKE- prefix)
└── views/                         # Dynamic views assembled on-demand (VIEW- files)
```

## When to Load What

| Question | Where to Look |
|----------|---------------|
| "How do we propose a new project?" | HERE → `standards/project-intake.md` |
| "What's the status reporting standard?" | HERE → `standards/status-reporting.md` |
| "What are our stage gates?" | HERE → `standards/stage-gates.md` |
| "How do we prioritize projects?" | HERE → `portfolio/prioritization-framework.md` |
| "What's the current portfolio look like?" | HERE → `portfolio/portfolio-view.md` |
| "Who's working on what?" | HERE → `portfolio/capacity-planning.md` |
| "How do we handle cross-project dependencies?" | HERE → `processes/dependency-management.md` |
| "What's the project lifecycle?" | HERE → `processes/project-lifecycle.md` |
| "How do we escalate blockers?" | HERE → `standards/escalation.md` |
| "What are the Jira standards?" | HERE → `standards/jira-standards.md` |
| "What custom fields do we use in Jira?" | HERE → `standards/jira-custom-fields.md` |
| "What's the Jira workflow / issue types?" | HERE → `standards/jira-workflow.md` |
| "What did we learn from past projects?" | `zumiez-delivery/references/lessons-learned/` (delivery owns retros) |
| "What's the status of Project X?" | `zumiez-delivery/active/{project}/` (delivery owns execution) |
| Reviewing perspectives on PMO topics | `takes/` folder — check for active TAKE- files |
| Generating a dynamic status view or health check | `views/` — read the VIEW- recipe and assemble from live data |

## This Skill vs. Other Skills

| PMO Owns | Other Skill Owns |
|----------|-----------------|
| Project intake process | Project execution → `zumiez-delivery` |
| Portfolio prioritization | Strategic direction → `zumiez-strategy` |
| Governance standards for projects | Domain-specific standards → each domain skill |
| Cross-project dependency tracking | Within-project task tracking → `zumiez-delivery/active/{project}/` |
| Resource allocation framework | Hiring and team structure → `zumiez-people` |
| Lessons learned process | Actual lessons learned content → `zumiez-delivery` |

**Rule of thumb:** PMO is the *framework*. Delivery is the *execution*. Strategy is the *direction*.

## Decision Routing — Who to Involve

**Every PMO governance change must check domain ownership.** Before finalizing, load `zumiez-people/references/domain-ownership.md`.

Quick reference:
- **PMO standards changes** → Quin Tuckman
- **Portfolio prioritization** → Quin Tuckman + Jesse Higgins (Delivery) + Paul Kisicki (IT Strategy)
- **Resource allocation** → Quin Tuckman + affected delivery managers (Cory, Greg, Bobbi, Dylan)
- **Cross-project dependencies** → Quin Tuckman + all affected project owners

## Cross-References

- Project execution & active workspaces → `zumiez-delivery/`
- Strategic direction & priorities → `zumiez-strategy/`
- Team structure & domain ownership → `zumiez-people/`
- Architecture decisions affecting projects → `zumiez-governance/`
