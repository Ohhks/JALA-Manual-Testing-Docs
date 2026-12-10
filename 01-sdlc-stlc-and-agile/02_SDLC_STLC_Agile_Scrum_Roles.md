# Items 17, 18 & 19: SDLC, STLC, Agile, Scrum & Team Roles

## 1. SDLC vs STLC (Item 17)

- **SDLC (Software Development Life Cycle):** The end-to-end process of building software:
  1. **Requirement Gathering & Analysis** (BRD/SRS/FSD)
  2. **Design** (UI wireframes, database schema, system architecture)
  3. **Development / Coding** (Front-end & Back-end implementation)
  4. **Testing** (Verifying software matches requirements)
  5. **Deployment** (Releasing to Production)
  6. **Maintenance** (Bug fixes & enhancements)

- **STLC (Software Testing Life Cycle):** The structured process followed specifically by the QA team inside SDLC:
  1. **Requirement Analysis** (Review FDD/SRS, identify testable requirements & ambiguities)
  2. **Test Planning** (Scope, test strategy, schedule, tools, effort estimation)
  3. **Test Case Design** (Write Test Scenarios, Test Cases, Test Data, and RTM)
  4. **Test Environment Setup** (Verify URL `http://magnus.jalatechnologies.com/`, credentials, browsers)
  5. **Test Execution** (Run test cases, record Actual Results, log defects in JIRA, retest fixes)
  6. **Test Closure** (Test Summary Report, Defect Status Report, lessons learned)

---

## 2. Agile, Sprint & Scrum Meetings (Item 18)

- **Agile:** An iterative approach where software is built and tested in small, usable increments instead of waiting months for one giant release.
- **Sprint:** A fixed, short timebox (usually **1–2 weeks** or **2–4 weeks**) during which the team commits to delivering tested, working features.
- **Core Scrum Ceremonies (Meetings):**
  1. **Sprint Planning:** Product Owner, Dev, and QA pick User Stories from the Product Backlog for the upcoming Sprint and estimate effort.
  2. **Daily Stand-up (Scrum):** Short 15-minute daily sync answering three questions: *What did I do yesterday? What will I do today? Any blockers?*
  3. **Sprint Review (Demo):** At Sprint end, the team demonstrates completed working software to stakeholders/PO for feedback.
  4. **Sprint Retrospective:** Internal team reflection on *what went well, what didn't, and what to improve* in the next Sprint.

---

## 3. Roles & Responsibilities of Each Team Member (Item 19)

| Role | Key Responsibilities |
|---|---|
| **Product Owner (PO) / BA** | Defines product vision, prioritizes Product Backlog, writes User Stories & FDD/SRS, clarifies requirements, accepts completed work. |
| **Scrum Master** | Facilitates Scrum ceremonies, removes blockers/impediments, protects the team from mid-sprint scope creep. |
| **Developer (Frontend / Backend)** | Designs & writes application code, writes unit tests, fixes bugs logged in JIRA, participates in code reviews. |
| **QA / Test Engineer** | Reviews requirements, creates Test Scenarios & Test Cases, executes manual/automated tests, logs clear defects in JIRA, verifies fixes (Retesting & Regression). |
| **QA Lead / Test Manager** | Creates Test Plan & Test Strategy, reviews peer test cases, tracks DSR/WSR metrics, manages release sign-off. |
| **DevOps / Release Engineer** | Manages CI/CD pipelines, test/staging environments, deployments, and server monitoring. |
