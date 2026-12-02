# 07. Go / No-Go Criteria and Sign-off
| Criterion | Threshold | Result | Status |
|---|---|---|---|
| Must-have scenarios (U-01 to U-07) | 100% run, 100% passed | 5 of 7 passed (U-05, U-06 failed) | Not met |
| Open Critical or High defects | Zero | 2 open (D-01, D-02) | Not met |
| Fee date test (U-06, U-07) | Both pass | U-06 failed (D-01) | Not met |
| Requirement coverage | All scenarios of each REQ pass | REQ-05, REQ-06 have failures | Not met |
| Medium/Low defects | Owner and due date assigned | Assigned | Met |
| Compliance review | Signed by compliance | Awaiting | Pending |

**Decision for this cycle (sample): NO-GO.** Fix D-01 and D-02, then retest U-05, U-06 and U-07. Conditional GO is allowed only when no Critical or High defect is open and Medium/Low defects have owners, dates and a workaround. Any Critical defect or a failed fee test is always NO-GO.

## UAT Sign-off Form (illustrative)
| Field | Entry |
|---|---|
| Project / release | Aadhaar App: Email Add/Update (practice case) |
| UAT cycle and period | Cycle 1, 5 working days |
| Environment | Pre-production, 2 Android + 2 iOS devices |
| Execution summary | 9 scenarios run, 7 passed, 2 failed (sample) |
| Open defects | 1 Critical, 1 High, 1 Medium, 1 Low (sample) |
| Residual risks | Fee boundary at 31 Dec; face auth on low-light devices |
| Decision | [ ] Approved  [ ] Approved with conditions  [X] Rejected (sample) |

| Role | Confirms | Name / date / signature |
|---|---|---|
| Product owner | Meets business need | ________ |
| Finance | Fee logic correct | ________ |
| Compliance | Data and consent rules met | ________ |
| UAT lead | Execution complete | ________ |
