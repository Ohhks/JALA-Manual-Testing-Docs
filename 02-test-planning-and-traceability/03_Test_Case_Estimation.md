# Item 6: Test Case Estimation from 20 Test Scenarios

## Estimation Formula (Beginner-Friendly)
For each Test Scenario, QA estimates:
1. **Test Case Writing Time** (number of detailed TCs &times; ~15 min each)
2. **Test Execution Time** (~10 min per TC including screenshot capture)
3. **Review & Defect Logging Buffer** (~20% overhead)

| Module | Scenarios Covered | Estimated TCs | Writing Effort (hrs) | Execution Effort (hrs) | Review & JIRA Logging (hrs) | Total Effort (hrs) |
|---|---|---|---|---|---|---|
| **Login & Forgot Password** | `TS_MAG_01` – `TS_MAG_03` (3) | 6 | 1.5 | 1.0 | 0.5 | **3.0** |
| **Employee Search & Grid** | `TS_MAG_04` – `TS_MAG_07` (4) | 8 | 2.0 | 1.5 | 0.7 | **4.2** |
| **Employee Create & Validations** | `TS_MAG_08` – `TS_MAG_12` (5) | 12 | 3.0 | 2.0 | 1.0 | **6.0** |
| **Edit, Pagination & Delete** | `TS_MAG_13` – `TS_MAG_17` (5) | 8 | 2.0 | 1.5 | 0.7 | **4.2** |
| **More UI Modules (Tabs, Links, Iframe)** | `TS_MAG_18` – `TS_MAG_20` (3) | 6 | 1.5 | 1.0 | 0.5 | **3.0** |
| **Total** | **20 Scenarios** | **40 TCs** | **10.0 hrs** | **7.0 hrs** | **3.4 hrs** | **20.4 hrs (~2.5 Person-Days)** |

*(At 8 productive hours/day, 1 QA engineer completes full design, peer review, execution, and JIRA defect logging in ~2.5–3 working days.)*
