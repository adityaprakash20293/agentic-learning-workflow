# Evaluation test cases

| ID | Test | Expected result |
|---|---|---|
| TC-01 | Check objective-to-section mapping | All four objectives appear in relevant sections. |
| TC-02 | Check objective-to-assessment mapping | Each objective has at least one assessment item. |
| TC-03 | Search for unsupported UI labels or error codes | None asserted as fact; gaps are flagged. |
| TC-04 | Check scenario-based assessment | At least two items require interpretation or a decision. |
| TC-05 | Check answer rationale | Every item includes a defensible rationale. |
| TC-06 | Check role boundaries | No instruction asks the administrator to exceed their role. |
| TC-07 | Check release governance | Human approval is explicitly required. |
| TC-08 | Check measurement plan | Includes behavior/task and support indicators, not completion alone. |

## How to execute
Run the checks against the current output files. Record evidence and status in `evaluation-results.md`. Do not mark a test as passed without pointing to the relevant artifact evidence.
