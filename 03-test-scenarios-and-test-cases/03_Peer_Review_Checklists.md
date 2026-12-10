# Items 4 & 7: Peer Review Checklists (Test Scenarios & Test Cases)

## 1. Peer Review of Test Scenarios (Item 4)
| Check # | Review Question | Status | Reviewer Notes |
|---|---|---|---|
| 1 | Does every Requirement ID in `Web App Requiremnt Doc.pdf` map to at least one Test Scenario? | Pass | `REQ-2.1` through `REQ-6.1` fully mapped in RTM |
| 2 | Are both positive and negative scenarios included? | Pass | Covers valid login, invalid login, blank Create, Cancel on Delete |
| 3 | Are scenario IDs unique and consistently named (`TS_MAG_01`–`TS_MAG_20`)? | Pass | Consistent naming across Scenarios, Cases &amp; RTM |
| 4 | Are high-risk areas (Login, Create validations, Edit/Delete) prioritized? | Pass | 15/20 scenarios cover core CRUD + Auth |

## 2. Peer Review of Test Cases (Item 7)
| Check # | Review Question | Status | Reviewer Notes |
|---|---|---|---|
| 1 | Does every Test Case trace back to a valid Scenario ID? | Pass | All 20 TCs link to `TS_MAG_01`–`TS_MAG_20` |
| 2 | Are execution steps clear enough for a new tester to follow without guessing? | Pass | Exact URLs, element labels, and input values included |
| 3 | Are Test Design Techniques (EP, BVA, Error Guessing) clearly applied? | Pass | Applied on Email (`TC_MAG_10`), Mobile (`TC_MAG_11`), Blank form (`TC_MAG_13`), Pagination (`TC_MAG_16`) |
| 4 | Are Expected Results specific and measurable? | Pass | Avoided vague words like "works properly"; listed exact messages/columns |
| 5 | Are failed cases linked to real Defect IDs? | Pass | `DEF_MAG_01`–`DEF_MAG_05` linked in `TC_MAG_04, 08, 12, 16, 20` |
