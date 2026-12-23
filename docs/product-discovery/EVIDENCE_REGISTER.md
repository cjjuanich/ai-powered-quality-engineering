# Evidence Register

| Field | Value |
| --- | --- |
| Primary source | `OrangeHRM Capture Evidence.pdf` (4 pages), retained locally and not published |
| Public evidence | **None yet.** The sanitized public evidence artifact is pending final privacy review. |
| Inspected | 2026-12-23, all 4 pages and all 7 embedded screenshots |
| SHA-256 of primary source | `c097fff6b8c387e08417c9b90aea1f6db73f9e3fbdb43504bbaf0229972f9941` |
| Last updated | 2026-12-23 |

This register lists the evidence behind [OrangeHRM Product Discovery](ORANGEHRM_PRODUCT_DISCOVERY.md). `OBS` IDs refer to that document.

## Publication Status

Evidence is either retained locally or approved for publication. A file moves to the second group only after the project owner approves it.

| Artifact | Classification | Status |
| --- | --- | --- |
| Original evidence PDF | **Retained locally** | Source for EV-001 to EV-006. Contains personal information. Excluded from Git and never published. |
| Sanitized evidence PDF, first draft (`- Redacted`) | **Retained locally** | Rejected. Identifiers remain, and some interface content differs from the original. Not to be published. |
| Sanitized evidence PDF, version 2 (`- Redacted v2`) | **Retained locally**, candidate for publication | Pending final privacy review by the project owner. A technical check on 2026-12-23 found no remaining names, usernames, employee IDs, or profile photographs, and no changes outside the redacted areas. |
| *None* | **Approved for public publication** | No evidence file is approved yet |

Until a sanitized file is approved, readers of the public repository can see the recorded observations but cannot check them against the screenshots. All observations and PDF page numbers refer to the original PDF. Version 2 keeps the same page numbers, but its redactions hide the values behind some details, notably the repeated employee IDs in OBS-023.

## Register

| Evidence ID | Description | Original source | PDF page | Module | Observations supported | Evidence status | Redaction status | Publication status | Follow-up validation required |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| EV-001 | Dashboard after successful login | Evidence PDF | 1 | Dashboard | OBS-008 to OBS-014 | Inspected | In progress | Local only | Confirm the navigation menu for each role; check that shortcuts and widgets work |
| EV-002 | Admin User Management main screen | Evidence PDF | 1 | Admin | OBS-008 to OBS-010, OBS-015 to OBS-019 | Inspected | In progress | Local only | Check search, sort, add, edit, and delete; list all role options |
| EV-003 | PIM Employee List screen | Evidence PDF | 2 | PIM | OBS-008 to OBS-010, OBS-020 to OBS-024 | Inspected | In progress | Local only | Check search, sort, and paging; check the Employee Id uniqueness rule |
| EV-004 | PIM Add Employee, Create Login Details disabled | Evidence PDF | 3 | PIM | OBS-008, OBS-010, OBS-020, OBS-025 to OBS-027, OBS-029 | Inspected | In progress | Local only | Check required name fields, Employee Id default, photo limits, and the result of saving |
| EV-005 | PIM Add Employee, Create Login Details enabled | Evidence PDF | 3 | PIM | OBS-008, OBS-010, OBS-020, OBS-025, OBS-026, OBS-028, OBS-029 | Inspected | In progress | Local only | Check default status and the result of saving with login details |
| EV-006 | PIM Add Employee, field validations (two screenshots) | Evidence PDF | 4 | PIM | OBS-008, OBS-010, OBS-020, OBS-025, OBS-026, OBS-028 to OBS-035 | Inspected | In progress | Local only | Check boundary values, when messages appear, and password matching |
| EV-007 | Login page source and response headers, from one unauthenticated request on 2026-12-23 at 01:40 UTC | Direct HTTP request; response not archived | N/A | Login | OBS-001 to OBS-007 | Reviewed, not reproducible from a stored file | Not applicable | No file to publish | Capture the login page as displayed |

**Notes**

- The caption for EV-006 is at the bottom of PDF page 3. Its two screenshots are on page 4.
- EV-007 was recorded as EV-001 in the first draft of the discovery document. It was renumbered so that EV-001 to EV-006 match the evidence PDF.
- The capture date is not stated in the PDF. See ASM-006 in the discovery document.

## Status Values

| Column | Values |
| --- | --- |
| Evidence status | Pending, Inspected, Reviewed, Superseded |
| Redaction status | Not applicable, Required (not started), In progress, Complete and approved |
| Publication status | No file to publish, Local only, Approved for publication, Published |

## Redaction Before Publication

This repository is public. The original PDF must not be committed, and a sanitized copy must not be committed until it is approved. The table lists what must be removed from the original.

| Information visible | Evidence |
| --- | --- |
| Names or usernames belonging to demo accounts and other demo users | EV-001, EV-002, EV-003 |
| Profile photographs | EV-001 to EV-006 |
| Personal post content and leave information | EV-001 |
| Names entered in the Add Employee form | EV-004, EV-005, EV-006 |

The passwords in EV-006 are masked, and no readable password was found.

1. Keep the original PDF unchanged and outside version control.
2. Redact a copy. Remove the underlying image content; a shape drawn on top can be lifted off. Change nothing outside the redacted areas, so that the copy remains valid evidence.
3. Compare the copy with the original, then have the project owner complete the final privacy review and approve it.
4. Commit only the approved copy, then add its link and hash and update the redaction and publication statuses above.
