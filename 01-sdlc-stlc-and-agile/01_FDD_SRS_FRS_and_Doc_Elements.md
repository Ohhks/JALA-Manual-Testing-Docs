# Items 1 & 2: Requirement Documents (FDD, RD, FD, SRS, FRS) & Key Document Elements

## 1. What Are FDD / RD / FD / SRS / FRS?

In software projects, business requirements are translated into clear documents before coding or testing begins:

| Acronym | Full Name | Who Writes It? | Primary Purpose |
|---|---|---|---|
| **RD / BRD** | Requirement Document / Business Requirement Document | Business Analyst (BA) / Client | High-level business goals, *what* problem the product solves |
| **SRS** | Software Requirement Specification | BA / Systems Analyst | Complete functional + non-functional behavior of the software system |
| **FRS / FSD** | Functional Requirement Specification / Functional Specification Document | BA / Product Manager | Step-by-step screen behaviors, user actions, inputs, validations, and rules |
| **FD / FDD** | Functional Design / Functional Design Document | Solution Architect / Lead BA | Detailed UI/feature flow, field mappings, error messages, and screen interactions |

*(In JALA's `Web App Requiremnt Doc.pdf`, Satish — Product Manager — authored a Functional Specification covering Login, Home Search Grid, Student Creation, Edit/Pagination, and Delete Confirmation.)*

---

## 2. Key Things Inside an FDD / FSD

1. **Title Page & Sign-Off Table:** Document title, version (`1.0`), Prepared By, Reviewed By, Approved By, and date.
2. **Introduction & Scope:** Purpose of the system, target users/roles (e.g., Admin only), and technology stack.
3. **Screen-by-Screen Functional Rules:** Exact fields, data types, dropdown values, max lengths, search rules, and button actions.
4. **Business Validations & Error Handling:** Mandatory fields, confirmation popups (e.g., *"Do you want to delete <<Student Name>>?"*), and access rules.
5. **Non-Functional Expectations:** Pagination counts (`10 / 50 / 100`), performance, security, and browser support.

---

## 3. Essential Supporting Elements (Item 2)

| Element | Beginner Explanation |
|---|---|
| **Version History** | Table tracking every document release (`v1.0`, `v1.1`, `v2.0`), author, date, and approval status so QA always tests against the latest signed-off baseline. |
| **Change Log** | Line-by-line summary of *what changed* between versions (e.g., "Added Super Admin role scenarios in v1.3"). |
| **Wireframes** | Low-fidelity skeleton sketches showing where buttons, search boxes, and tables sit on a page before visual styling. |
| **Flowcharts** | Step-by-step decision diagrams (`Login -> Valid? -> Yes: Home / No: Error`) showing every path a user can take. |
| **Use Cases** | Structured stories describing an **Actor** (Admin), **Preconditions**, **Main Flow**, **Alternate/Error Flows**, and **Postconditions** (e.g., *Use Case: Delete Student Record*). |
| **Prerequisites** | Conditions that must be true *before* testing or using a feature (e.g., valid Admin account exists, test server is running, seed data is loaded). |
