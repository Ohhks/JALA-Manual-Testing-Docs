# Item 14: Requirements Traceability Matrix (RTM)

Maps every requirement in `Web App Requiremnt Doc.pdf` to our Test Scenarios (`TS_MAG_01`–`TS_MAG_20`), Test Cases (`TC_MAG_01`–`TC_MAG_20`), and verified Defects (`DEF_MAG_01`–`DEF_MAG_05`).

| Req ID | Requirement Section & Description | Test Scenario ID | Test Case ID(s) | Execution Status | Linked Defect ID |
|---|---|---|---|---|---|
| **REQ-2.1** | Login Page UI fields (`Admin Login`, User Name, Password, Forgot Password, Login Button) | `TS_MAG_01`, `TS_MAG_02` | `TC_MAG_01`, `TC_MAG_02`, `TC_MAG_03` | Executed | — |
| **REQ-2.2** | Only Admin login is allowed | `TS_MAG_03` | `TC_MAG_04` | **Fail** | `DEF_MAG_01` |
| **REQ-3.1** | Home/Search Grid lists students/employees with Name & Mobile search + Search/Clear button | `TS_MAG_04`, `TS_MAG_05`, `TS_MAG_06` | `TC_MAG_05`, `TC_MAG_06`, `TC_MAG_07` | Pass | — |
| **REQ-3.2** | Grid displays First Name, Last Name, **Skills**, Mobile Number, Edit & Delete columns | `TS_MAG_07` | `TC_MAG_08` | **Fail** | `DEF_MAG_02` |
| **REQ-4.1** | Create tab displays First Name, Last Name, Mobile, Email, Gender, DOB, Qualification, Skills, Image, Description (500 chars) | `TS_MAG_08`, `TS_MAG_09`, `TS_MAG_10`, `TS_MAG_11` | `TC_MAG_09`, `TC_MAG_10`, `TC_MAG_11`, `TC_MAG_12` | **Fail** | `DEF_MAG_04` |
| **REQ-4.2** | Mandatory field validations on Create form | `TS_MAG_12` | `TC_MAG_13` | Pass | — |
| **REQ-5.1** | Edit button opens Edit view and saves updates back to Grid | `TS_MAG_13`, `TS_MAG_14` | `TC_MAG_14`, `TC_MAG_15` | Pass | — |
| **REQ-5.2** | Pagination displays **10, 50, or 100** records per page | `TS_MAG_15` | `TC_MAG_16` | **Fail** | `DEF_MAG_03` |
| **REQ-6.1** | Delete button opens confirmation popup (*Yes / Cancel*) | `TS_MAG_16`, `TS_MAG_17` | `TC_MAG_17`, `TC_MAG_18` | Pass | — |
| **REQ-UI-01** | Home & More modules (Tabs, Links, Copy/Spelling accuracy) | `TS_MAG_18`, `TS_MAG_19`, `TS_MAG_20` | `TC_MAG_19`, `TC_MAG_20` | **Fail** | `DEF_MAG_05` |
