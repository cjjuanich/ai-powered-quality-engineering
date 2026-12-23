# OrangeHRM Product Discovery

| Field | Value |
| --- | --- |
| Application | OrangeHRM Open Source Demo |
| URL | <https://opensource-demo.orangehrmlive.com/web/index.php/auth/login> |
| Discovery status | **Partially completed.** Dashboard, Admin User Management, and PIM screens reviewed from screenshots; login page reviewed from source. No behavior has been validated in a browser by this project's review yet. |
| Evidence | [Evidence Register](EVIDENCE_REGISTER.md). Screenshots are retained locally; the sanitized public evidence artifact is pending final privacy review. |
| Last updated | 2026-12-23 |

## 1. How to Read This Document

| Label | Meaning | May support a requirement? |
| --- | --- | --- |
| **Screenshot** | Verified as visible in a supplied screenshot. Shows one moment, not how the feature behaves. | Draft only, until validated in a browser |
| **Source** | Verified in the page source or response headers. Does not show what a user sees. | Draft only, until validated in a browser |
| **Browser** | Verified by performing the action in a browser. *None yet.* | Yes, after review |
| **Assumption** | Believed likely, not verified | No |
| **Unknown** | Not investigated | No |

ID prefixes: `OBS` observation, `ASM` assumption, `OQ` open question, `EV` evidence. Page numbers (p.) refer to the original evidence PDF, which is not published. `TBD` marks missing information.

Record counts, names, and dates in the screenshots are demo data that can change. They are not expected results.

## 2. Application Overview

| ID | Observation | Label | Evidence |
| --- | --- | --- | --- |
| OBS-001 | The login URL is publicly reachable and returns HTTP 200 with the page title "OrangeHRM". | Source | EV-007 |
| OBS-002 | The login page source identifies the version as "OrangeHRM OS 5.9.1". | Source | EV-007 |
| OBS-003 | The page source contains a fallback message stating that the application does not work properly without JavaScript. | Source | EV-007 |
| OBS-004 | The login component is configured with demo mode on, social media links on, and an empty list of external authenticators. The visible effect has not been checked. | Source | EV-007 |
| OBS-009 | The page footer shows "OrangeHRM OS 5.9.1", which matches OBS-002. | Screenshot | EV-001, EV-002 (p.1); EV-003 (p.2) |
| OBS-010 | Pages share a side menu with a search field, and a header with an Upgrade button, a user menu, and a help icon. | Screenshot | EV-001, EV-002 (p.1); EV-003 (p.2); EV-004, EV-005 (p.3); EV-006 (p.4) |

**ASM-001 (Assumption):** OrangeHRM is a human resource management application. The visible module and field names are consistent with this.

## 3. Business Capabilities

These are inferred from screen names and fields. They remain assumptions until the related actions are validated.

| Candidate capability | Module | Label | Basis |
| --- | --- | --- | --- |
| Manage system user accounts | Admin | Assumption | OBS-016 to OBS-018 |
| Maintain employee records | PIM | Assumption | OBS-021, OBS-022 |
| Create an employee, optionally with login details | PIM | Assumption | OBS-025 to OBS-029 |
| Capabilities of all other modules | TBD | Unknown | TBD |

## 4. Application Modules

**OBS-008 (Screenshot):** The side menu shows the 12 modules below, in this order. Evidence: EV-001, EV-002 (p.1); EV-003 (p.2); EV-004, EV-005 (p.3); EV-006 (p.4).

A visible menu item does not confirm who can access the module or that its functions work.

| Module | Visible in menu | Screens reviewed | Functionality |
| --- | --- | --- | --- |
| Admin | Yes | User Management | Partly observed, see 7.2 |
| PIM | Yes | Employee List, Add Employee | Partly observed, see 7.3 and 7.4 |
| Leave | Yes | None | Unknown |
| Time | Yes | None | Unknown |
| Recruitment | Yes | None | Unknown |
| My Info | Yes | None | Unknown |
| Performance | Yes | None | Unknown |
| Dashboard | Yes | Main screen | Partly observed, see 7.1 |
| Directory | Yes | None | Unknown |
| Maintenance | Yes | None | Unknown |
| Claim | Yes | None | Unknown |
| Buzz | Yes | None | Unknown |

*ASM-002, the unverified candidate module list from the first draft, is closed. OBS-008 confirms all 12 names.*

## 5. User Roles

| ID | Statement | Label | Evidence |
| --- | --- | --- | --- |
| OBS-018 | The System Users list shows two User Role values, "Admin" and "ESS", and two Status values, "Enabled" and "Disabled". Other values may exist. | Screenshot | EV-002 (p.1) |
| ASM-003 | Admin and ESS users have different access. | Assumption | To be tested |
| ASM-005 | The screenshots were captured with an Admin-role account. The name in the header matches the employee name on the "Admin" user record. | Assumption | EV-002 (p.1); project owner to confirm |

The meaning of "ESS" and the permissions of each role are **Unknown**.

## 6. Core Business Workflows

**No workflow has been verified.** The screenshots show individual screens, not completed actions.

| Candidate workflow | Observed so far | Still needed |
| --- | --- | --- |
| Log in | Dashboard shown after login, according to the PDF caption (EV-001, p.1) | Login screen, steps, and error paths |
| Add an employee | Form and some validation messages (EV-004, EV-005, p.3; EV-006, p.4) | Saving, confirmation, and resulting record |
| Search system users | Filters and list (EV-002, p.1) | Search execution and results |
| Search employees | Filters and list (EV-003, p.2) | Search execution and results |

For each workflow confirmed later, record: ID and name, actor, preconditions, steps, outcome, error paths, and evidence.

## 7. Observable Functionality

**OBS-005 (Source):** The login URL serves a dedicated login component (`auth-login`) that receives a token value from the server. Evidence: EV-007. The login page has not been reviewed as displayed.

### 7.1 Dashboard

| ID | Observation | Label | Evidence |
| --- | --- | --- | --- |
| OBS-011 | Seven widgets are shown: Time at Work, My Actions, Quick Launch, Buzz Latest Posts, Employees on Leave Today, Employee Distribution by Sub Unit, and Employee Distribution by Location. | Screenshot | EV-001 (p.1) |
| OBS-012 | Quick Launch shows six shortcuts: Assign Leave, Leave List, Timesheets, Apply Leave, My Leave, and My Timesheet. | Screenshot | EV-001 (p.1) |
| OBS-013 | Time at Work shows a punch status, the time recorded today, and a chart for the current week. | Screenshot | EV-001 (p.1) |
| OBS-014 | Both distribution widgets are pie charts with a legend that includes "Unassigned". | Screenshot | EV-001 (p.1) |

### 7.2 Admin: User Management

| ID | Observation | Label | Evidence |
| --- | --- | --- | --- |
| OBS-015 | The Admin top menu shows User Management, Job, Organization, Qualifications, Nationalities, Corporate Branding, and Configuration. | Screenshot | EV-002 (p.1) |
| OBS-016 | The System Users panel has filters for Username, User Role, Employee Name, and Status, with Reset and Search buttons. | Screenshot | EV-002 (p.1) |
| OBS-017 | The list shows a record count, an Add button, and columns for Username, User Role, Employee Name, Status, and Actions. All columns except Actions have sort icons. Each row has delete and edit icons. | Screenshot | EV-002 (p.1) |
| OBS-019 | The row with username "Admin" has no selection checkbox, while every other row has one. It still shows a delete icon. | Screenshot | EV-002 (p.1) |

### 7.3 PIM: Employee List

| ID | Observation | Label | Evidence |
| --- | --- | --- | --- |
| OBS-020 | The PIM top menu shows Configuration, Employee List, Add Employee, and Reports. | Screenshot | EV-003 (p.2); EV-004, EV-005 (p.3); EV-006 (p.4) |
| OBS-021 | The Employee Information panel has filters for Employee Name, Employee Id, Employment Status, Include, Supervisor Name, Job Title, and Sub Unit, with Reset and Search buttons. Include is set to "Current Employees Only". | Screenshot | EV-003 (p.2) |
| OBS-022 | The list shows a record count, an Add button, and columns for Id, First (& Middle) Name, Last Name, Job Title, Employment Status, Sub Unit, Supervisor, and Actions. Rows have edit and delete icons. Page controls are shown, with 50 rows on the first page. | Screenshot | EV-003 (p.2) |
| OBS-023 | Some Id values appear on more than one row. For example, "0303" appears on two rows with different names, and "ATPValue" appears on many. | Screenshot | EV-003 (p.2) |
| OBS-024 | Job Title, Employment Status, Sub Unit, and Supervisor are blank on every visible row. | Screenshot | EV-003 (p.2) |

### 7.4 PIM: Add Employee

| ID | Observation | Label | Evidence |
| --- | --- | --- | --- |
| OBS-025 | Employee Full Name has three input boxes under one label marked as required. Employee Id is not marked as required and contains a value. | Screenshot | EV-004, EV-005 (p.3); EV-006 (p.4) |
| OBS-026 | The photo area states: "Accepts jpg, .png, .gif up to 1MB. Recommended dimensions: 200px X 200px". | Screenshot | EV-004, EV-005 (p.3); EV-006 (p.4) |
| OBS-027 | With Create Login Details off, no login fields are shown. | Screenshot | EV-004 (p.3) |
| OBS-028 | With Create Login Details on, the form shows Username, Password, and Confirm Password, each marked as required, and a Status choice of Enabled or Disabled with Enabled selected. A hint recommends a strong password. | Screenshot | EV-005 (p.3); EV-006 (p.4) |
| OBS-029 | The form has Cancel and Save buttons. | Screenshot | EV-004, EV-005 (p.3); EV-006 (p.4) |

## 8. Validation Rules

These are messages seen on the Add Employee form with Create Login Details on. The exact limits, and when each message appears, need browser validation.

| ID | Field | State shown | Message or indicator shown | Label | Evidence |
| --- | --- | --- | --- | --- | --- |
| OBS-030 | Username | 3 characters | "Should be at least 5 characters" | Screenshot | EV-006 (p.4) |
| OBS-031 | Password | Empty | "Required" | Screenshot | EV-006 (p.4, first screenshot) |
| OBS-032 | Password | 3 masked characters | "Should have at least 7 characters" | Screenshot | EV-006 (p.4, second screenshot) |
| OBS-033 | Password | 3 masked characters | Strength indicator "Very Weak" | Screenshot | EV-006 (p.4, second screenshot) |
| OBS-034 | Confirm Password | 3 masked characters | "Passwords do not match" | Screenshot | EV-006 (p.4, second screenshot) |
| OBS-035 | Confirm Password | Empty, while Password shows "Required" | No message shown | Screenshot | EV-006 (p.4, first screenshot) |

Validation on every other field and screen is **Unknown**.

## 9. Business Rules

**No business rule has been confirmed.** Candidate rules are held as open questions, notably OQ-008 (Employee Id uniqueness) and OQ-012 (protection of the Admin account).

## 10. Dependencies

| ID | Dependency | Label | Evidence |
| --- | --- | --- | --- |
| OBS-006 | The browser must have JavaScript enabled (see OBS-003). | Source | EV-007 |
| OBS-007 | The server sets a cookie named `orangehrm` when the login page is requested. | Source | EV-007 |
| ASM-004 | The `orangehrm` cookie carries the user session after login. | Assumption | To be tested |
| ASM-007 | Creating an employee with login details also creates a user in Admin User Management. | Assumption | To be tested |
| TBD | Other dependencies between modules, and external integrations | Unknown | TBD |

## 11. Open Questions

| ID | Question | Why it matters | Status |
| --- | --- | --- | --- |
| OQ-001 | Do the demo's terms of use allow automated testing, and at what volume? | Decides whether automation can target the public demo | Open |
| OQ-002 | How often does demo data reset, and do other users change it? | Drives test data strategy and automation stability | Open |
| OQ-003 | Which modules are visible after login? | Defines test scope | Answered for the account used in the screenshots (OBS-008); open for other roles |
| OQ-004 | Which user roles are available, and can additional users be created? | Defines role-based coverage | Partly answered (OBS-018) |
| OQ-005 | Is a documented or observable API available to test? | Defines API test scope | Open |
| OQ-006 | Will the demo version change during the project? | Requirements are baselined against a version | Open |
| OQ-007 | Should a self-hosted instance be used if the demo proves unstable? | Provides control over data and version | Open |
| OQ-008 | Must Employee Id be unique? If so, how did the repeated values in OBS-023 get in? | Possible data integrity defect | Open |
| OQ-009 | Which of the three name boxes are required? | Needed for a testable requirement | Open |
| OQ-010 | When does each validation message appear, and what are the maximum lengths? | Needed for boundary tests | Open |
| OQ-011 | Are password rules enforced beyond minimum length, or is the strong password text only advice? | Security-related requirement | Open |
| OQ-012 | Is the "Admin" user protected from deletion, given OBS-019? | Possible business rule or defect | Open. Do not test by deleting it on the shared demo |
| OQ-013 | Were the two masked passwords in OBS-034 different? | Decides whether the message was correct | Open, project owner to confirm |
| OQ-014 | Is the Employee Id value generated by the application, or was it typed? | Needed for a testable requirement | Open, project owner to confirm |

**ASM-006 (Assumption):** The Dashboard screenshot was captured in the week of 21–27 December 2026. The Time at Work widget shows "Dec 21 - Dec 27" and the footer shows 2026 (EV-001, p.1). The project owner should confirm the date.

## 12. Evidence References

Sources, page numbers, redaction status, and follow-up are recorded in the [Evidence Register](EVIDENCE_REGISTER.md). The primary source, `OrangeHRM Capture Evidence.pdf`, contains personal information, so it is retained locally and will not be published. The sanitized public evidence artifact is pending final privacy review.

**Browser validation needed next**

- [ ] Login page as displayed, with messages for empty and invalid input
- [ ] Navigation menu for an ESS user
- [ ] Add Employee: required names, length limits, message timing, and the result of saving
- [ ] Employee Id uniqueness
- [ ] Search, reset, and sort on System Users and Employee List
- [ ] Main screen of each of the nine modules not yet reviewed

Record the date, application version, and user role each time. Use invented names, and keep personal data out of captures.
