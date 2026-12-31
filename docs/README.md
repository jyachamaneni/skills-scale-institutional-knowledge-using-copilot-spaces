# OctoAcme Project Management Processes

OctoAcme manages work through a lightweight lifecycle: initiation, planning, execution, release, and close or retrospective. Initiation validates the business need through a project one-pager, stakeholder list, success metrics, initial timeline, risks, and resource estimates before approval to proceed. Planning turns approved work into an actionable backlog with acceptance criteria, estimates, a Definition of Done, dependencies, a release plan, and milestones.

Execution is tracked through a GitHub Projects board or similar tool, with work moving from Backlog through Ready, In Progress, In Review, QA, and Done. Delivery uses small pull requests linked to issues and acceptance criteria. CI runs automated tests and linting before review, and merging follows the team-defined approval policy. Daily standups, weekly delivery syncs, and end-of-sprint or milestone demos keep progress visible and surface blockers early.

The process assigns clear ownership across named personas. The Project Manager coordinates schedules, risks, dependencies, meetings, and stakeholder communication; the Product Manager defines outcomes, prioritizes the backlog, makes trade-offs, and measures success. Developers implement and test features, maintain documentation, estimate work, and identify technical risks, while QA or testing validates quality and stakeholders provide inputs and approvals.

Communication emphasizes a single source of truth, regular status updates, and tiered escalation from team-level triage through the Project Manager and Product Lead to the sponsor for business-impacting issues. Quality practices include unit and integration tests, end-to-end smoke tests for critical flows, security scanning, manual acceptance testing when needed, and post-deployment verification. Releases require readiness checks, release notes, rollback or mitigation plans, staged validation, and stakeholder and support communication. Retrospectives capture lessons and convert them into owned, dated improvement actions.

## Process documentation

- [Project Management Overview](octoacme-project-management-overview.md)
- [Project Initiation](octoacme-project-initiation.md)
- [Project Planning](octoacme-project-planning.md)
- [Execution and Tracking](octoacme-execution-and-tracking.md)
- [Risk Management and Communication](octoacme-risks-and-communication.md)
- [Release and Deployment](octoacme-release-and-deployment.md)
- [Retrospective and Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
- [Roles and Personas](octoacme-roles-and-personas.md)
