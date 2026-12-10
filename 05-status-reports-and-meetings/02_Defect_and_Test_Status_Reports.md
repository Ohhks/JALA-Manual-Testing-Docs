# Items 11 & 12: Defect Status Report & Test Status Report

## 1. Defect Status Report (Item 11)
| Defect ID | Summary | Severity | Priority | Module | Current Status | Linked TC |
|---|---|---|---|---|---|---|
| `DEF_MAG_01` | Standard user login allowed despite Admin-only spec | S2 (Major) | P2 | Login (`/`) | Open / New | `TC_MAG_04` |
| `DEF_MAG_02` | `Skills` column missing in Employee Search Grid | S3 (Moderate) | P2 | Search (`/Employee/Search`) | Open / New | `TC_MAG_08` |
| `DEF_MAG_03` | `10 / 50 / 100` page-size dropdown missing | S3 (Moderate) | P3 | Pagination | Open / New | `TC_MAG_16` |
| `DEF_MAG_04` | `Qualification`, `Profile image` &amp; 500-char `Description` absent on Create | S2 (Major) | P2 | Create (`/Employee/Create`) | Open / New | `TC_MAG_12` |
| `DEF_MAG_05` | Home page copy typos (`"gat"`, `"Seach"`) | S4 (Minor) | P4 | Home (`/Home/Index`) | Open / New | `TC_MAG_20` |

**Totals:** 5 Open (`0` S1 Critical, `2` S2 Major, `2` S3 Moderate, `1` S4 Minor).

---

## 2. Test Status Report (Item 12)
| Module | Total TCs | Executed | Passed | Failed | Pass % |
|---|---|---|---|---|---|
| Login &amp; Access Control | 4 | 4 | 3 | 1 | 75% |
| Home &amp; Employee Search | 4 | 4 | 3 | 1 | 75% |
| Employee Create | 5 | 5 | 4 | 1 | 80% |
| Edit, Pagination &amp; Delete | 5 | 5 | 4 | 1 | 80% |
| More Modules &amp; UI Copy | 2 | 2 | 1 | 1 | 50% |
| **Overall** | **20** | **20** | **15** | **5** | **75%** |
