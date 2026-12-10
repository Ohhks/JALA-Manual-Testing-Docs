# Item 3: 20 Test Scenarios for Magnus Web Application

Application: `http://magnus.jalatechnologies.com/` | Reference: `Web App Requiremnt Doc.pdf`

| Test Scenario ID | Req ID | Module / Feature | Test Scenario Description | Approx. TCs |
|---|---|---|---|---|
| `TS_MAG_01` | `REQ-2.1` | Login Page | Verify all UI controls on Login Page (`UserName`, `Password`, `Sign In`, `Forgot Password`, `Admin Login`) | 2 |
| `TS_MAG_02` | `REQ-2.1` | Login Page | Verify valid & invalid login error messages and Forgot Password navigation (`/Account/ForgotPassword`) | 3 |
| `TS_MAG_03` | `REQ-2.2` | Login Access Control | Verify whether non-Admin (`User`) login is restricted per "Only Admin login is allowed" spec | 2 |
| `TS_MAG_04` | `REQ-3.1` | Home / Search | Verify searching employees by exact or partial First Name / Last Name | 2 |
| `TS_MAG_05` | `REQ-3.1` | Home / Search | Verify searching employees by exact or partial Mobile Number | 2 |
| `TS_MAG_06` | `REQ-3.1` | Home / Search | Verify Clear button (`#btnClear`) resets search inputs and reloads full grid | 1 |
| `TS_MAG_07` | `REQ-3.2` | Home / Search Grid | Verify grid columns match spec (`First Name`, `Last Name`, `Skills`, `Mobile Number`, `Edit`, `Delete`) | 2 |
| `TS_MAG_08` | `REQ-4.1` | Employee Create | Verify creating an employee with valid mandatory & optional details | 2 |
| `TS_MAG_09` | `REQ-4.1` | Employee Create | Verify Email format validation using Equivalence Partitioning (valid vs invalid formats) | 3 |
| `TS_MAG_10` | `REQ-4.1` | Employee Create | Verify Mobile Number length & numeric validation using Boundary Value Analysis | 3 |
| `TS_MAG_11` | `REQ-4.1` | Employee Create | Verify Country-to-City cascading dropdown and `Other City` checkbox behavior | 2 |
| `TS_MAG_12` | `REQ-4.2` | Employee Create | Verify mandatory field error messages when submitting a blank Create form | 2 |
| `TS_MAG_13` | `REQ-5.1` | Edit Employee | Verify clicking `Edit` opens existing employee data and saves updates back to grid | 2 |
| `TS_MAG_14` | `REQ-5.1` | Edit Employee | Verify clicking Cancel / Back during Edit discards unsaved changes | 1 |
| `TS_MAG_15` | `REQ-5.2` | Pagination | Verify page-size selector (`10`, `50`, `100` records/page) and page navigation controls | 2 |
| `TS_MAG_16` | `REQ-6.1` | Delete Employee | Verify clicking `Delete` displays confirmation popup (`Yes` and `Cancel`) | 1 |
| `TS_MAG_17` | `REQ-6.1` | Delete Employee | Verify `Yes` removes record from grid while `Cancel` preserves the record | 2 |
| `TS_MAG_18` | `REQ-UI-01` | More &rarr; Multiple Tabs &amp; Popups | Verify switching tabs (`/Home/Tabs`) and popup window/alert handling (`/Home/Popup`) | 2 |
| `TS_MAG_19` | `REQ-UI-01` | More &rarr; Links &amp; iFrames | Verify Working Links, Broken Links, Status Codes (`/Home/Links`), and embedded iFrames (`/Home/Iframe`) | 2 |
| `TS_MAG_20` | `REQ-UI-01` | Home &amp; Copy | Verify Home dashboard copy accuracy, spelling, and Logout / Change Password navigation | 2 |
