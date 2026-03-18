# Jira Workflow

> **Status:** Incomplete — header only
> **Type:** Reference
> **Domain:** zumiez-pmo
> **Last Updated:** 2024-03-18
> **Source:** Confluence (IT - Documentation - Bus Apps, v18)

---

## Process Metadata

| Attribute | Value |
|-----------|-------|
| Owner | Quin Tuckman |
| Contributors | — |
| Decided | 2024-03-18 |
| Consult Before Changing | Quin Tuckman |
| Review Cadence | Quarterly |

---

**Contents**

**Overview**

> ℹ️


---

## **Diagram Overview**

## **Jira Issue Fields Tracking**

> ℹ️
this template is critical as it ensures we can do proper reporting upwards for prioritization, capacity planning, and constant improvement.


### **Story/Task**

| **Field** | **Required Y/N** | **Syntax / Structure** | **Example Values** |
|---|---|---|---|
| 1 | Business Unit | Yes | [Department] - [Team]?? | Store TeamAccounting - PayrollAccounting - A/PHuman Resources |
| 2 | Project | No | syntax?? | asdfasdfasdf |
| 3 | TBM Tower | Yes |  | asdfasdfasd |
| 4 | Platform / App | Yes | syntax?? prefixes? suffixes? | M2Infor POSReflektionsPIMCommissionsCRMPower BISMDB |
| 5 | Work Type | Yes |  | Net NewOperations (KTLO) |
| 6 | IT Service | Yes |  | ReportingIntegration / DataCustom Application |
| 7 | Time Tracking | Yes |  |  |

### **Sub Task**

don’t know if we want to do this just an idea

- subtask created types for phases? Is this how we break out time-tracking? Since we don’t have different issues for each phase? We can toss time tracking into each sub-task? This also might be a bit much and we can do inferred time tracking by a person’s role. Requirements
- Design
- Build
- Test
- Deploy


|  |  |  |
|---|---|---|
| 1 | Time Tracking |  |  |


## **Jira Issue Statuses**

> ℹ️
statuses help indicate “phases” of a story and who should be working on what. It also helps sprint planning on when something is ready to be picked up by another team. When a sprint is closed out from a previous sprint, the issue can just move back to the backlog, because that issue is now in a “new state” that is ready for the next team.


> 📝
*Requirements State is technically a “design to do”, so I think it makes sense that it’s a shared state? having an extra one is too much to manage. this is same for design done/eng ready.*


| **Status** | **Sprint Board** | **Notes** |
|---|---|---|
| 1 | **NOT STARTED** | Business Analyst |  |
| 2 | **REQ TO DO** | Business Analyst |  |
| 3 | **REQ IN PROGRESS** | Business Analyst |  |
| 4 | **REQ BLOCKED** | Business Analyst / Architecture |  |
| 5 | **REQ DONE / DESIGN TO DO** | Architecture | All proper fields have been completed by BA team. |
| 6 | **DESIGN IN PROGRESS** | Architecture |  |
| 7 | **DESIGN BLOCKED** | Architecture |  |
| 8 | **DESIGN DONE / ENG READY** | Architecture, Engineering | All proper designs & architecture have been completed and are ready for the engineering team to begin work. |
| 9 | **ENG IN PROGRES** | Engineering |  |
| 10 | **ENG BLOCKED** | Engineering |  |
| 11 | **TEST / QA** | Engineering |  |
| 12 | **DEPLOY** | Engineering |  |
| 13 | **DONE** | Engineering |  |

---

## **Sprints**

> 📝
Before sprints on any kind of design/building occur, there probably is an even higher-level vetting process that needs to happen with leadership team/architecture. This is why its really important that the BA process of getting requirements is purely understanding business requirements and not wasting too much time on designing anything regarding technical as it could be a waste of time if it doesn't follow our technical strategy.


| **Sprint** | **Cadence** | **Process** | **Notes** |
|---|---|---|---|
| 1 | **BA Sprint****[REQUIREMENTS]** | 1-week? | BAs & Product Owners/BRMS work on most pressing issues to determine requirements. This is BUSINESS requirements, not technical requirements. | grab from backlog |
| 2 | **Architecture Sprint****[DESIGN]** | 1-week | Architecture team reviews requests and begins building out feasibility and functional. requirements. | grab from req-done status |
| 3 | **Engineering Sprint****[BUILD / TEST / DEPLOY]** | 2-week | Engineering team begin work on development. | grab from design-done status |

---

each of these sprints and workflow phase, lets review…

1. actions needed
2. required phases
3. required fields that must be filled out
4. standardization of fields


---
