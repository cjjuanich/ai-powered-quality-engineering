# AI-Powered Quality Engineering Ecosystem

A personal AI-powered quality engineering project demonstrating AI-assisted QA analysis, Playwright automation, API testing, and CI/CD using OrangeHRM.

> **Status: documentation and product discovery.** The project is in its first phase. Test automation, API tests, and CI/CD are planned and do not exist yet. See [Project Status](#project-status).

## Introduction

Many teams inherit working software with no requirements, user stories, acceptance criteria, or QA process. This project shows how an AI-augmented Senior QA Engineer can build a Quality Engineering function from that starting point.

The approach is to observe the application, record evidence, derive requirements from it, and then design tests that trace back to those requirements.

## Vision

Build a traceable, evidence-based QE practice in which AI speeds up analysis and authoring, and a human remains accountable for every requirement, test, and quality decision.

## Application Under Test

[OrangeHRM Open Source Demo](https://opensource-demo.orangehrmlive.com/web/index.php/auth/login), a publicly hosted demo that this project does not control.

This project is independent and is not affiliated with or endorsed by OrangeHRM, Inc. Its requirements are reverse-engineered from observed behavior and are not official product requirements.

## Objectives

- Document observable behavior with evidence, keeping facts separate from assumptions.
- Establish an approved requirements baseline.
- Prioritize testing by business risk.
- Maintain traceability from evidence to requirement, Jira issue, and test.
- Automate high-value UI and API checks and run them in CI/CD.
- Define clear rules for using and reviewing AI output.

## Technology Stack (Planned)

| Area | Technology | Status |
| --- | --- | --- |
| UI automation | Playwright | Planned |
| Automation language | TypeScript | Proposed |
| API testing | Playwright request API | Proposed |
| CI/CD | GitHub Actions | Proposed |
| Requirement and defect tracking | Jira | Project created; configuration pending |
| AI assistance | Claude Code | In use for documentation |

## AI-Powered QE Ecosystem

The table shows the intended role of AI at each stage. Apart from documentation drafting, these workflows are planned.

| Stage | AI assists with | Human decides |
| --- | --- | --- |
| Discovery | Organizing observations and spotting gaps | What counts as verified |
| Requirements | Drafting testable statements | Approval and priority |
| Test design | Suggesting scenarios and edge cases | Coverage and relevance |
| Automation | Drafting and refactoring test code | Review and merge |
| Analysis | Summarizing results and grouping failures | Defect and release decisions |

## Repository Structure

```text
.
├── docs/
│   ├── project-overview/    Charter and roadmap
│   ├── product-discovery/   Observations, evidence register, open questions
│   ├── requirements/        Requirements register
│   ├── qa-strategy/         QA strategy
│   ├── jira-management/     (empty) Jira structure and workflow
│   ├── test-plans/          (empty) Test plans
│   ├── test-design/         (empty) Test cases and scenarios
│   ├── architecture/        (empty) Automation architecture and decisions
│   ├── ai-ecosystem/        (empty) AI workflows
│   ├── governance/          (empty) Review controls and standards
│   └── reports/             (empty) Test and milestone reports
├── .gitignore
├── LICENSE
└── README.md
```

**Key documents**

- [Project Charter](docs/project-overview/PROJECT_CHARTER.md)
- [Project Roadmap](docs/project-overview/PROJECT_ROADMAP.md)
- [OrangeHRM Product Discovery](docs/product-discovery/ORANGEHRM_PRODUCT_DISCOVERY.md)
- [Evidence Register](docs/product-discovery/EVIDENCE_REGISTER.md)
- [Requirements Register](docs/requirements/REQUIREMENTS_REGISTER.md)
- [QA Strategy](docs/qa-strategy/QA_STRATEGY.md)

## Implementation Roadmap

| Days | Phase |
| --- | --- |
| 1 | Documentation foundation |
| 2–4 | Product discovery and requirements baseline |
| 5–7 | Jira setup, risk assessment, and test design |
| 8 | Manual and exploratory testing |
| 9–12 | UI automation, API testing, and CI/CD |
| 13–14 | AI governance, reporting, and review |

See the [full 14-day roadmap](docs/project-overview/PROJECT_ROADMAP.md).

## Project Status

| Area | Status |
| --- | --- |
| Documentation structure | Drafted, in review |
| Product discovery | Partially completed: Dashboard, Admin, and PIM screenshots reviewed; browser validation pending |
| Requirements | None recorded; baseline pending approval |
| Jira | Project created; backlog configuration pending |
| Test design and execution | Not started |
| Playwright UI and API automation | Not yet implemented |
| CI/CD | Not started |
| AI agent ecosystem | Planned; AI currently assists with documentation only |

## License

Released under the [MIT License](LICENSE).
