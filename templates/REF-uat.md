# Template Reference: UAT (User Acceptance Testing)

> **File:** `TEMPLATE - UAT (with example).xlsx` / `.csv`
> **Format:** Excel (multi-sheet, includes example data)
> **Owner:** Natalia Nakonieczny
> **Category:** Execution & Tracking

---

## What It's For

Tracks all test scenarios during User Acceptance Testing — who tested what, what the expected result was, what actually happened, and whether it passed or failed. The source of truth for UAT sign-off. Completed during the testing phase before go-live.

---

## When to Use

- After development is complete and the feature is in a test environment
- Before go-live / production deployment
- Any project that requires stakeholder or business sign-off on functionality
- Pairs with User Stories — each User Story scenario should become a UAT scenario

---

## Template Structure

### Header Fields
| Field | What to Fill |
|-------|-------------|
| Project Name | Name of the project being tested |
| Testing Start Date | When UAT begins |
| Testing End Date | UAT deadline |

### Scenario Counters (auto-calculated)
| Counter | Meaning |
|---------|---------|
| Total Scenarios | Total number of test scenarios |
| Scenarios To Do | Not yet started |
| Scenarios In Progress | Currently being tested |
| [Passed / Failed] | Completion tracking |

### Test Row Columns
Each test scenario row captures:
- Scenario ID / name
- Test description (what are we testing?)
- Expected result (what should happen?)
- Actual result (what did happen?)
- Pass / Fail / Blocked status
- Tester name
- Date tested
- Notes / defect references

---

## Tips

- Scenarios should map 1:1 to the User Stories defined in the User Stories/User Journey template
- "Expected Result" must be written before testing starts — not after
- Every "Fail" needs a corresponding defect logged (Jira, etc.)
- "Blocked" means the tester couldn't complete the test — different from Fail
- Don't close UAT until all critical scenarios are Pass — nice-to-haves can have waivers with documented risk acceptance
- The example data in this file shows 46 scenarios — good reference for scope/format

---

## Related

- `TEMPLATE - UserStories_UserJourney (with example).docx` — scenarios here come from the User Stories defined there
- `TEMPLATE - Success Criteria Template.docx` — UAT pass/fail results feed into the Goal Actuals column at project close
