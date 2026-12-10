# Item 9: Beginner Guide to Logging the 5 Defects in JIRA

## 1. JIRA Defect Lifecycle (What Happens After You Log a Bug)
`New / Open` &rarr; `In Progress` (Assigned to Developer) &rarr; `Fixed / Resolved` &rarr; `Ready for QA` &rarr; **QA Retests**:
- If fixed &rarr; **`Closed`**
- If still failing &rarr; **`Reopened`**

## 2. Severity vs Priority (Interview Must-Know!)
- **Severity** (How badly does it break the system? Set by **QA**):
  - `S1 Blocker/Critical`: App crashes, login impossible
  - `S2 Major`: Core requirement broken/missing (`DEF_MAG_01`, `DEF_MAG_04`)
  - `S3 Moderate`: Feature works partially or deviates (`DEF_MAG_02`, `DEF_MAG_03`)
  - `S4 Minor/Cosmetic`: Typo, alignment (`DEF_MAG_05`)
- **Priority** (How urgently must it be fixed for business? Set by **PM/Lead**):
  - `P1 High/Urgent` &bull; `P2 High` &bull; `P3 Medium` &bull; `P4 Low`

## 3. Step-by-Step: Creating Each Issue in JIRA
1. Click **Create** button in JIRA top navbar.
2. **Project:** Select `Magnus`.
3. **Issue Type:** Select `Bug`.
4. **Summary:** Paste exact 1-line Summary from [01_Magnus_5_Defects_Report.md](01_Magnus_5_Defects_Report.md).
5. **Description:** Copy **Description + Test Steps + Expected Result + Actual Result + Test Case ID**.
6. **Priority & Severity:** Set per the defect table (`S2/P2`, `S3/P2`, `S3/P3`, `S4/P4`).
7. **Environment:** `Chrome Latest / Windows 11 / https://magnus.jalatechnologies.com/`.
8. **Attachment:** Attach screenshot highlighting the missing field/column/typo, then click **Create**.
