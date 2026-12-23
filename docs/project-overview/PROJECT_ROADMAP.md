# Project Roadmap

| Field | Value |
| --- | --- |
| Duration | 14 working days (initial phase) |
| Start date | TBD |
| Status | Proposed, pending approval |
| Last updated | 2026-12-23 |

## 14-Day Plan

| Day | Focus | Main output | Status |
| --- | --- | --- | --- |
| 1 | Documentation foundation | Charter, strategy, templates, README | In review |
| 2 | Discovery: login, navigation, roles | Evidence, confirmed module list | In progress: module list captured; login screen and roles outstanding |
| 3 | Discovery: priority modules | Workflows, validation rules, open questions | In progress: first Admin and PIM screens captured; browser validation outstanding |
| 4 | Requirements baseline | Reviewed and approved requirements | Planned |
| 5 | Jira setup | Project structure, workflow, linked issues | In progress: project and empty Sprint 1 created; backlog and workflow outstanding |
| 6 | Risk assessment and test planning | Risk scores, test plan | Planned |
| 7 | Test design | Test cases traced to requirements | Planned |
| 8 | Manual and exploratory testing | Execution results, defects | Planned |
| 9 | Automation architecture | Design decisions, Playwright setup | Planned |
| 10 | UI automation | Smoke suite for critical paths | Planned |
| 11 | API testing | API checks, or a documented decision not to proceed | Planned |
| 12 | CI/CD | Pipeline running the smoke suite | Planned |
| 13 | AI ecosystem and governance | AI workflows, review controls, usage rules | Planned |
| 14 | Reporting and portfolio review | Final report, updated README, next-phase plan | Planned |

## Milestones

| Milestone | Day | Exit condition |
| --- | --- | --- |
| M1: Requirements baselined | 4 | Selected requirements approved with evidence |
| M2: Test design complete | 7 | All Critical requirements have test cases |
| M3: Automation in CI | 12 | Smoke suite runs in the pipeline |
| M4: Initial phase closed | 14 | Final report published and success criteria reviewed |

## Schedule Risks

| Risk | Response |
| --- | --- |
| The demo is unavailable or its data changes | Record affected work as blocked; consider a self-hosted instance |
| Too many modules for the time available | Limit the first phase to two or three high-priority modules |
| Automated testing of the demo is not permitted | Resolve OQ-001 before Day 9; use a self-hosted instance if needed |
| API access is not feasible | Document the finding and use Day 11 to extend UI coverage |
