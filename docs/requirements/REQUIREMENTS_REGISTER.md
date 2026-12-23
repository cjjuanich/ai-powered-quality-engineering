# Requirements Register

| Field | Value |
| --- | --- |
| Status | Empty. No requirements have been identified, documented, and reviewed yet. |
| AUT version baseline | TBD, to be set when the first requirement is approved |
| Last updated | 2026-12-23 |

This register is the source of truth for product requirements derived from [product discovery](../product-discovery/ORANGEHRM_PRODUCT_DISCOVERY.md). They are reverse-engineered by this project and are not official OrangeHRM requirements.

## Register

| Requirement ID | Title | Description | Business Priority | Source / Evidence | Status | Jira Issue | Test Cases |
| --- | --- | --- | --- | --- | --- | --- | --- |

*No entries yet.*

## Field Definitions

| Field | Guidance |
| --- | --- |
| Requirement ID | `REQ-<MODULE>-<NNN>`, for example `REQ-LOGIN-001`. IDs are never reused. |
| Title | Short name for the behavior |
| Description | One testable statement: "The system shall…" |
| Business Priority | Critical, High, Medium, or Low, as defined below |
| Source / Evidence | At least one `OBS` or `EV` reference from product discovery |
| Status | One of the statuses below |
| Jira Issue | Jira key, or `TBD` until created |
| Test Cases | Test case IDs, or `TBD` until designed |

## Business Priority

| Priority | Meaning |
| --- | --- |
| Critical | Failure blocks a core workflow or exposes sensitive data |
| High | Failure seriously impairs an important workflow and has no reasonable workaround |
| Medium | Failure affects a secondary workflow, or a workaround exists |
| Low | Minor or cosmetic impact |

## Requirement Status

| Status | Meaning |
| --- | --- |
| Draft | Written, not yet reviewed |
| In Review | Evidence and wording are being checked |
| Approved | Accepted by the acting Product Owner; may be used for test design |
| Rejected | Not accepted; kept for history |
| Deprecated | No longer applies, for example after a version change |

## Entry Rules

1. Only observations labelled Screenshot, Source, or Browser in product discovery may support a requirement. Assumptions and unknowns may not. Screenshot and Source observations support a Draft; validate the behavior in a browser before approval.
2. AI may draft requirements, but only a human may approve them.
3. If observed behavior looks wrong, log an open question in product discovery before writing a requirement.
4. If a requirement changes after approval, return it to In Review and check its linked tests.
