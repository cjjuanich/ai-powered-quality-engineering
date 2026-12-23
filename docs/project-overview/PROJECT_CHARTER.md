# Project Charter

| Field | Value |
| --- | --- |
| Project | AI-Powered Quality Engineering Ecosystem |
| Application Under Test (AUT) | [OrangeHRM Open Source Demo](https://opensource-demo.orangehrmlive.com/web/index.php/auth/login) |
| Document status | Draft, pending review |
| Project status | Documentation and discovery in progress; see [section 11](#11-current-project-status) |
| Last updated | 2026-12-23 |

## 1. Project Background

This is a personal portfolio project. It shows how an AI-augmented Senior QA Engineer can establish a structured Quality Engineering (QE) function for an existing application that has no Business Requirements Document, user stories, acceptance criteria, or QA process available to the team.

OrangeHRM's public demo serves as the existing application. The project is independent and is not affiliated with or endorsed by OrangeHRM, Inc.

## 2. Business Problem

Teams often inherit working software without documentation of what it is supposed to do. In that situation:

- Testers have no agreed basis for deciding whether behavior is correct.
- Coverage cannot be measured, because there is nothing to measure it against.
- Test effort follows habit rather than business risk.
- Automation tends to encode whatever the application does today, defects included.

## 3. Project Vision

Build a traceable, evidence-based QE practice in which AI speeds up analysis and authoring, and a human remains accountable for every requirement, test, and quality decision.

## 4. Objectives

1. Document the observable behavior of the application, with evidence.
2. Derive and approve a baseline of product requirements from that evidence.
3. Manage requirements and defects through Jira.
4. Prioritize testing by business risk.
5. Design manual, exploratory, UI automation, and API tests that trace to requirements.
6. Run automated checks in a CI/CD pipeline with defined quality gates.
7. Define where AI is used, how its output is reviewed, and what it may not decide.

## 5. Scope

- Functional behavior observable through the public demo's user interface.
- API behavior that supports in-scope functionality, subject to feasibility review.
- Requirements, test design, automation, reporting, and governance artifacts.
- AI-assisted QA workflows and their review controls.

Which modules are in scope will be decided after product discovery. See [OrangeHRM Product Discovery](../product-discovery/ORANGEHRM_PRODUCT_DISCOVERY.md).

## 6. Out of Scope

- Changes to OrangeHRM source code.
- Load, stress, or intrusive security testing against the public demo, which is a shared third-party environment.
- OrangeHRM commercial editions and mobile applications.
- Payroll, legal, or regulatory compliance certification.
- Use of real employee or personal data.

## 7. Stakeholders and Responsibilities

One person fills all human roles. They are listed separately so that each decision is made from a clear perspective.

| Role | Held by | Responsibilities |
| --- | --- | --- |
| Product Owner (acting) | Project owner | Approves requirements, priorities, and module scope |
| QE Architect / Lead | Project owner | Owns strategy, architecture, quality gates, and governance |
| QA Engineer | Project owner | Performs discovery, test design, execution, and defect reporting |
| AI assistant | AI tooling | Drafts and analyzes under human review; holds no approval authority |
| Portfolio reviewers | Hiring managers, peers | Read the project as evidence of QE practice |

## 8. Technology Direction

Only the items marked otherwise have been started. The Playwright framework has not been initialized.

| Area | Direction | Status |
| --- | --- | --- |
| UI automation | Playwright | Planned |
| Automation language | TypeScript | Proposed, to be confirmed |
| API testing | Playwright request API | Proposed, to be confirmed |
| CI/CD | GitHub Actions | Proposed, to be confirmed |
| Requirement and defect tracking | Jira | Project created; backlog and workflow configuration pending |
| AI assistance | Claude Code (Desktop and VS Code); further tools to be decided | In use for documentation |
| Development environment | Windows, VS Code, GitHub | In use |

## 9. Success Criteria

Targets are proposed and need project owner approval.

| Criterion | Proposed target |
| --- | --- |
| Requirements backed by evidence | 100% of approved requirements cite at least one evidence reference |
| Traceability | 100% of approved requirements link to a Jira issue and at least one test case |
| Risk coverage | All Critical-priority requirements have executed tests |
| Automation reliability | Smoke suite passes in CI on 5 consecutive runs with no unexplained failures |
| AI accountability | All AI-drafted artifacts are human-reviewed before approval |

## 10. Constraints and Assumptions

**Constraints**

- The project has no control over the demo's availability, version, data, or configuration.
- There is no access to OrangeHRM product owners or internal requirements.
- One person delivers the work within a 14-day initial roadmap.

**Assumptions**

- The demo permits low-volume functional testing. *Terms of use have not been reviewed.*
- Demo data is shared with other users and may change or reset without notice. *To be confirmed during discovery.*
- Observed behavior is a reasonable starting point for requirements, but it is not proof of intended behavior. Suspicious behavior is raised as an open question rather than recorded as a requirement.

## 11. Current Project Status

As of 2026-12-23:

| Area | Status |
| --- | --- |
| Documentation | AI-assisted drafting started; human review pending |
| Product discovery | Partially completed from screenshots and login page source; browser validation pending |
| Requirements | None recorded; baseline not started |
| Jira | "AI-Powered Quality Engineering" project created. The backlog is empty, Sprint 1 has no work items, and workflows are not configured. |
| Playwright framework | Not initialized |
| Automated tests | None implemented |
| CI/CD | Not started |
