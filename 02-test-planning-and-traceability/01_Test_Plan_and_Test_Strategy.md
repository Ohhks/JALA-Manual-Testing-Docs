# Item 15: Test Plan & Test Strategy — Magnus Web Application

## 1. Test Plan Overview
- **Project:** JALA Technologies Student Skills / Magnus Web Application (`http://magnus.jalatechnologies.com/`)
- **Reference Specification:** `Web App Requiremnt Doc.pdf` (v1.0) & live Magnus UI
- **Test Author:** Jadi Siidhartha Raam (`siidhartha12@gmail.com`)

---

## 2. Test Strategy (How We Test)
| Dimension | Approach |
|---|---|
| **Test Levels** | Smoke Testing, Functional Testing, Integration Testing (Create &rarr; Search &rarr; Edit &rarr; Delete), System Testing, UAT Readiness |
| **Test Design Techniques** | Equivalence Partitioning (valid/invalid email, mobile), Boundary Value Analysis (description 500-char limit, mobile 10 digits), Error Guessing (blank fields, duplicate submissions, SQL/XSS strings) |
| **Test Types** | Black Box Manual Testing + Regression via Selenium/TestNG POM |
| **Defect Tracking** | Drafted using JALA `Defect Template.doc` and logged in **JIRA** (`DEF_MAG_01`–`DEF_MAG_05`) |

---

## 3. Scope of Testing
### In Scope
1. **Login Page (`/`, `/Account/AdminLogin`, `/Account/ForgotPassword`):** Admin login validation, User login, Forgot Password flow, UI elements.
2. **Home & Employee Search (`/Home/Index`, `/Employee/Search`):** Grid columns, search by Name & Mobile Number, Clear button, Edit/Delete actions, Pagination.
3. **Employee / Student Creation (`/Employee/Create`):** All input fields, dropdowns, gender radios, skill checkboxes, mandatory validations.
4. **Edit & Delete Flows:** Update persistence, confirmation popup (*Yes / Cancel*), pagination behavior.
5. **More Modules (`/Home/Tabs`, `/Home/Menu`, `/Home/Popup`, `/Home/Links`, `/Home/Iframe`, `/Home/Slider`, etc.):** Interactive UI components.

### Out of Scope
- Load/stress benchmarking (10,000+ concurrent users)
- Penetration/security auditing on production hosting infrastructure

---

## 4. Test Environment & Entry / Exit Criteria
- **Environment:** Chrome / Edge (latest), `https://magnus.jalatechnologies.com/`, Account: `training@jalaacademy.com` / `jobprogram`.
- **Entry Criteria:** Application URL is accessible (HTTP 200), test credentials active, signed-off Requirement Doc reviewed, Test Scenarios & Test Cases peer-reviewed.
- **Exit Criteria:** 100% of planned Test Cases executed, zero open S1/S2 blockers, all defects logged in JIRA and verified via retesting, Test Summary Report signed off.

---

## 5. Risks & Mitigation
| Risk | Impact | Mitigation |
|---|---|---|
| Live Magnus UI differs from `Web App Requiremnt Doc.pdf` (v1.0) | Requirement mismatch defects | Log spec-vs-UI discrepancies clearly in JIRA for BA confirmation |
| Shared training account data modified by other learners | Flaky search/pagination counts | Use unique test prefixes (e.g., `QA_Auto_`) and avoid deleting shared records |
