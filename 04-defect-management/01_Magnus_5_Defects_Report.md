# Item 8: 5 Verified Defects on Magnus (JALA Defect Template Format)

All 5 defects below were directly observed by inspecting the live Magnus web application (`https://magnus.jalatechnologies.com/`) against `Web App Requiremnt Doc.pdf` (v1.0).

---

## Defect 1: `DEF_MAG_01` — Non-Admin ("Guest User") Login Allowed Despite Admin-Only Requirement
- **Project:** Magnus
- **Summary:** Standard user login (`training@jalaacademy.com`) succeeds as Guest User despite "Only Admin login is allowed" requirement
- **Severity:** S2 (Major)
- **Priority:** P2 (High)
- **Version No:** Live Web App (2026)
- **Components/Module:** Login / Authentication (`/`)
- **Environment:** Google Chrome (Latest), Windows 11
- **Test Case ID:** `TC_MAG_04`
- **Description:** Per `Web App Requiremnt Doc.pdf` Section 2, *"Only Admin login is allowed."* However, the default login form grants access to a non-Admin `Guest User` (`User` role) alongside a separate `/Account/AdminLogin` route.
- **Test Steps:**
  1. Open `http://magnus.jalatechnologies.com/`
  2. Enter `training@jalaacademy.com` and password `jobprogram`
  3. Click `Sign In`
- **Expected Result:** Only Admin role login should be permitted per specification `REQ-2.2`.
- **Actual Result:** Login succeeds and displays `Guest User` / `User` session on `/Home/Index`.

---

## Defect 2: `DEF_MAG_02` — `Skills` Column Missing in Employee Search Grid
- **Project:** Magnus
- **Summary:** Search Employee table omits the required `Skills` column specified in `Web App Requiremnt Doc.pdf`
- **Severity:** S3 (Moderate)
- **Priority:** P2 (High)
- **Version No:** Live Web App (2026)
- **Components/Module:** Home / Employee Search (`/Employee/Search`)
- **Environment:** Google Chrome (Latest), Windows 11
- **Test Case ID:** `TC_MAG_08`
- **Description:** Per Section 3 (*Home Page*), the grid view must display `First Name`, `Last Name`, `Skills`, `Mobile Number`, `Edit`, and `Delete`. The live `/Employee/Search` table omits `Skills`.
- **Test Steps:**
  1. Login to Magnus (`training@jalaacademy.com` / `jobprogram`)
  2. Navigate to `Employee` &rarr; `Search` (`/Employee/Search`)
  3. Inspect all table column headers (`<th>`)
- **Expected Result:** Grid displays `Skills` column alongside `First Name`, `Last Name`, `Mobile No`, and `Action`.
- **Actual Result:** Grid displays `First Name`, `Last Name`, `Mobile No`, `Email Id`, `Gender`, `Birth Date`, `Country`, `City`, `Action` — `Skills` is missing.

---

## Defect 3: `DEF_MAG_03` — Page-Size Selector (10 / 50 / 100 Records Per Page) Missing
- **Project:** Magnus
- **Summary:** Pagination bar on `/Employee/Search` does not provide a `10 / 50 / 100` records-per-page selector
- **Severity:** S3 (Moderate)
- **Priority:** P3 (Medium)
- **Version No:** Live Web App (2026)
- **Components/Module:** Employee Search / Pagination (`/Employee/Search`)
- **Environment:** Google Chrome (Latest), Windows 11
- **Test Case ID:** `TC_MAG_16`
- **Description:** Section 5 of `Web App Requiremnt Doc.pdf` specifies: *"Pagination should be implemented to display 10 or 50 or 100 records per page."*
- **Test Steps:**
  1. Login to Magnus and open `/Employee/Search`
  2. Inspect the pagination controls at the bottom of `#EmployeeGrid`
- **Expected Result:** A page-size dropdown offering `10`, `50`, and `100` records per page should be available.
- **Actual Result:** Zero `<select>` dropdowns exist on the page; only `#txtPageNumber_EmployeeGrid` is rendered.

---

## Defect 4: `DEF_MAG_04` — Missing `Qualification`, `Profile Image`, and 500-Char `Description` Fields on Create Screen
- **Project:** Magnus
- **Summary:** `/Employee/Create` omits `Qualification` dropdown, `Profile image` upload, and 500-character `Description` textarea
- **Severity:** S2 (Major)
- **Priority:** P2 (High)
- **Version No:** Live Web App (2026)
- **Components/Module:** Employee / Student Creation (`/Employee/Create`)
- **Environment:** Google Chrome (Latest), Windows 11
- **Test Case ID:** `TC_MAG_12`
- **Description:** Section 4 (*Student Creation Tab*) specifies `Qualification` (`B. Tech, MCA, Graduation, Post-Graduation, MBA, Others`), `Profile image` upload, and a 500-char `Description` textarea.
- **Test Steps:**
  1. Login to Magnus and click `Employee` &rarr; `Create` (`/Employee/Create`)
  2. Inspect all form labels, inputs, dropdowns, and textareas
- **Expected Result:** Form includes `Qualification` select, `Profile image` file upload, and `Description` textarea (max 500 chars).
- **Actual Result:** Form instead shows `Address`, `Country`, `City`, `Other City`, and 6 Skill checkboxes (`AWS`, `DevOps`, `Full Stack Developer`, `Middleware`, `QA-Automation`, `WebServices`).

---

## Defect 5: `DEF_MAG_05` — Spelling Typos on Home Dashboard Copy (`"gat"`, `"Seach"`)
- **Project:** Magnus
- **Summary:** Home page copy contains spelling mistakes `"gat"` (instead of `"get"`) and `"Seach"` (instead of `"Search"`)
- **Severity:** S4 (Minor / Cosmetic)
- **Priority:** P4 (Low)
- **Version No:** Live Web App (2026)
- **Components/Module:** Home Dashboard (`/Home/Index`)
- **Environment:** Google Chrome (Latest), Windows 11
- **Test Case ID:** `TC_MAG_20`
- **Description:** Instructional text on the main landing page after login has visible spelling errors that reduce UI polish.
- **Test Steps:**
  1. Login to Magnus and view `/Home/Index`
  2. Read the instructional paragraphs under *"Welcome to JALA Academy"*
- **Expected Result:** Words spelled accurately (`"Search on Google"`, `"to get a software job"`).
- **Actual Result:** Text reads `"Seach on Google"` and `"to gat a software job in 90 days"`.
