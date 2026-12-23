# QA Strategy

| Field | Value |
| --- | --- |
| Status | Initial draft. Describes intended practice; no testing has been performed yet. |
| Last updated | 2026-12-23 |

## 1. Testing Principles

1. **Evidence before requirements, requirements before tests.** Every scripted test traces to an approved requirement.
2. **Observed is not the same as correct.** Requirements here are reverse-engineered, so tests based on them detect change and inconsistency. They cannot prove that the original behavior was intended. Judging that takes human review.
3. **Risk decides effort.** High-risk areas are tested first and most deeply.
4. **Test at the lowest practical level.** Prefer API checks where they give the same confidence as UI checks.
5. **AI assists, humans decide.** AI output is a draft until reviewed.
6. **Respect the shared environment.** Keep traffic low, and never alter or remove data created by others.

## 2. Risk-Based Testing

Score each approved requirement for impact and likelihood, from 1 (low) to 3 (high). Risk score = impact × likelihood.

| Score | Risk | Planned test depth |
| --- | --- | --- |
| 6–9 | High | Positive, negative, boundary, and role-based tests; first choice for automation |
| 3–4 | Medium | Main positive and negative paths; automate where stable |
| 1–2 | Low | Basic check or exploratory coverage |

Impact reflects business priority. Likelihood reflects complexity, defects found, and uncertainty in the requirement. Scores will be assigned after discovery.

## 3. Manual Testing

- Used for discovery, new functionality, usability, and scenarios not worth automating.
- Behavior seen only in screenshots or page source must be validated in a browser before its requirement is approved. See the [Evidence Register](../product-discovery/EVIDENCE_REGISTER.md).
- Test cases state the requirement ID, preconditions, data, steps, and expected result.
- Each execution records the date, application version, browser, result, and evidence.

## 4. Automation Testing

- **Planned tool:** Playwright. It has not been set up.
- Automate stable, repeatable, high-risk scenarios. Do not automate a test until it has passed manually and its requirement is approved.
- Tests must be independent, create their own data where possible, and clean up only what they created.
- Give test records unique, invented values. The demo employee list contains repeated Employee Ids (OBS-023), so do not assume an Id identifies one record.
- Avoid fixed waits. Investigate flaky tests rather than hiding them behind retries.
- Keep credentials in environment variables, never in source code.

## 5. API Testing

- Scope depends on open question OQ-005 in [product discovery](../product-discovery/ORANGEHRM_PRODUCT_DISCOVERY.md).
- If feasible, cover status codes, response structure, validation, authorization, and consistency with the UI.
- Endpoints will be documented from observation. None are assumed.

## 6. Regression Testing

| Suite | Content | Intended trigger |
| --- | --- | --- |
| Smoke | Critical paths only | Every pull request |
| Regression | All approved automated tests | Scheduled, and before a milestone |
| Targeted | Tests linked to a changed requirement or detected version change | On demand |

A pull request here changes the test code, not OrangeHRM. A new failure may therefore come from the test, the demo environment, or an application update. Check the application version first when triaging.

## 7. Exploratory Testing

- Run time-boxed sessions of 45–60 minutes, each with a written charter.
- Record the area covered, observations, questions, and possible defects.
- Feed verified findings back into product discovery.

## 8. Defect Management

Defects will be tracked in the existing Jira project, once its workflow is configured, using this proposed flow: **New → Triaged → Confirmed → Closed**.

This project cannot fix OrangeHRM, so closure means the defect was documented, rejected, a duplicate, or no longer reproducible.

| Severity | Meaning |
| --- | --- |
| Critical | Core workflow blocked, data loss, or exposure of sensitive data |
| Major | Important function fails with no reasonable workaround |
| Minor | Limited impact, or a workaround exists |
| Trivial | Cosmetic |

Each report includes the requirement ID, steps to reproduce, expected and actual results, evidence, version, and severity. State why the expected result is expected. If there is no approved requirement or clear standard behind it, log a question instead. Remove personal data from evidence before publishing it. Report suspected security vulnerabilities privately to the vendor, not in this repository.

## 9. Test Reporting

| Report | Content | Timing |
| --- | --- | --- |
| Execution summary | Passed, failed, blocked, and not run | Each test cycle |
| Coverage | Requirements with and without tests, by priority | Each milestone |
| Defect summary | Open and closed defects by severity | Each milestone |
| Automation health | Pass rate, duration, and flaky tests | Once CI is running |

Reports will be stored in `docs/reports/`. Blocked and unexecuted tests are always shown, never left out.

## 10. Quality Gates

Thresholds are proposed and not yet enforced.

| Gate | Criteria |
| --- | --- |
| Requirement ready for test design | Approved, has evidence, and is testable |
| Test ready for automation | Passed manually, repeatable, and data needs are understood |
| Pull request ready to merge | Smoke suite passes, change is reviewed, and no secrets are committed |
| Milestone complete | All Critical requirements tested, no untriaged failures, and report published |

An environment outage does not count as a pass. Record the run as blocked and repeat it.
