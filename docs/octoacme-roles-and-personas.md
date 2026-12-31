# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Additional Recommended Personas

The following personas may be assigned to dedicated team members or combined with existing roles, depending on project size and organizational structure. They expand accountability for quality, delivery, and operational outcomes without replacing the core personas above.

## QA Lead / Test Manager

### Role Summary
QA Leads / Test Managers own test strategy, quality risks, acceptance evidence, and readiness for release. They turn acceptance criteria into measurable quality checks.

### Responsibilities
- Define test approaches, environments, and entry/exit criteria
- Coordinate functional, integration, regression, security, and end-to-end testing
- Track defects, quality trends, and residual release risk
- Review acceptance criteria for testability and completeness
- Recommend go/no-go quality decisions within the team's agreed governance

### Goals
- Provide reliable evidence that features meet acceptance criteria
- Prevent defects from reaching production
- Improve test coverage and feedback speed

### Typical Communication
- Test planning and refinement sessions
- Quality-readiness reviews and defect triage
- Release go/no-go updates

### Interactions with Existing Roles
- With **Developers**: collaborate on testability, review defects, and plan regression coverage.
- With **Product Managers**: clarify acceptance criteria and customer impact.
- With **Project Managers**: report quality risks, schedule impacts, and readiness status.
- With **Release / Deployment Managers**: confirm smoke-test, rollback, and release-verification criteria.

---

## Release / Deployment Manager

### Role Summary
Release / Deployment Managers coordinate planned releases from readiness review through deployment, verification, and communication. They own the release plan and rollback coordination.

### Responsibilities
- Schedule deployment windows and coordinate participating teams
- Maintain release checklists, notes, rollback plans, and dependencies
- Verify that QA, security, operations, and support readiness are complete
- Coordinate deployment execution and post-deployment verification
- Communicate release status and known issues to stakeholders

### Goals
- Deliver releases safely and predictably
- Minimize production disruption and recovery time
- Keep stakeholders informed of release status

### Typical Communication
- Release readiness and change reviews
- Deployment coordination channels
- Post-release verification summaries

### Interactions with Existing Roles
- With **Developers**: confirm packaged changes, migration steps, and technical rollback actions.
- With **QA Leads**: verify smoke tests and acceptance evidence.
- With **Product Managers**: align release scope, timing, and customer communications.
- With **Project Managers**: coordinate dependencies, milestones, and stakeholder updates.
- With **Support / Operations Leads**: confirm operational readiness and handoff.

---

## UX / Design Lead

### Role Summary
UX / Design Leads represent users in discovery and delivery. They own research, interaction design, accessibility, and design validation.

### Responsibilities
- Facilitate user research and translate findings into design requirements
- Define workflows, prototypes, interaction patterns, and accessibility expectations
- Review implementations against approved designs
- Collaborate on usability and customer-impact decisions
- Maintain design decisions and reusable patterns

### Goals
- Improve usability, consistency, and accessibility
- Reduce design rework through early validation
- Ensure implemented experiences match customer needs

### Typical Communication
- Discovery and design reviews
- Prototype feedback and usability testing
- Implementation design handoffs

### Interactions with Existing Roles
- With **Product Managers**: define the problem, customer outcomes, and prioritization trade-offs.
- With **Developers**: validate feasibility, clarify component behavior, and resolve implementation issues.
- With **QA Leads**: define usability and accessibility acceptance checks.
- With **Project Managers**: identify design dependencies, review impacts, and communicate decision dates.

---

## Security Lead / Security Champion

### Role Summary
Security Leads / Security Champions embed security requirements and risk decisions throughout project delivery. They connect secure design, implementation, testing, and release.

### Responsibilities
- Identify threats, security requirements, and sensitive data concerns
- Review architecture and implementation for security risks
- Coordinate security testing and remediation
- Track risk acceptance and unresolved security findings
- Advise teams on incident and release considerations

### Goals
- Reduce exploitable vulnerabilities and security debt
- Improve security ownership across the delivery team
- Provide clear evidence for security release decisions

### Typical Communication
- Threat-model and architecture reviews
- Security defect triage
- Release-security reviews and incident escalations

### Interactions with Existing Roles
- With **Developers**: guide secure design, coding, and remediation.
- With **QA Leads**: plan and prioritize security tests and verification.
- With **Product Managers**: communicate risk trade-offs that affect scope or delivery.
- With **Project Managers**: track security milestones, dependencies, and escalations.
- With **Release / Deployment Managers**: verify security gates and rollback exposure.

---

## Data / Analytics Lead

### Role Summary
Data / Analytics Leads ensure that project outcomes are measurable and that data supports delivery decisions. They define instrumentation, analysis, and success reporting.

### Responsibilities
- Translate success metrics into events, data requirements, and dashboards
- Validate measurement quality and reporting assumptions
- Analyze experiments and post-release outcomes
- Maintain shared definitions for product metrics
- Recommend evidence-based next steps

### Goals
- Make success and impact measurable
- Prevent incorrect conclusions from incomplete or inconsistent data
- Accelerate data-informed iteration

### Typical Communication
- Metrics and instrumentation reviews
- Experiment readouts
- Milestone outcome reviews

### Interactions with Existing Roles
- With **Product Managers**: define success metrics, hypotheses, and evaluation plans.
- With **Developers**: specify events, data contracts, and dashboard requirements.
- With **QA Leads**: verify instrumentation and data-quality checks.
- With **Project Managers**: align analytics milestones with planning and decision points.

---

## Support / Operations Lead

### Role Summary
Support / Operations Leads represent operational readiness and the ongoing customer-support experience. They prepare the team to support, monitor, and resolve issues after launch.

### Responsibilities
- Review supportability, runbooks, monitoring, and escalation needs
- Define known-issue communication and customer-impact guidance
- Coordinate incident response and operational ownership
- Summarize customer feedback and recurring support problems
- Lead or contribute to post-release verification and retrospectives

### Goals
- Reduce operational risk and time to recovery
- Improve customer support readiness
- Feed production feedback into backlog and process improvements

### Typical Communication
- Operational readiness reviews
- Incident and escalation updates
- Post-release support summaries

### Interactions with Existing Roles
- With **Release / Deployment Managers**: confirm support coverage, rollback plans, and release communications.
- With **Product Managers**: prioritize customer-impact issues and feedback.
- With **Developers**: clarify diagnostics, monitoring, and known technical issues.
- With **QA Leads**: validate operational scenarios and support documentation.
- With **Project Managers**: escalate production dependencies and resourcing risks.

---

## Delivery Lead / Scrum Master

### Role Summary
Delivery Leads / Scrum Masters facilitate team flow and continuous improvement. They remove team-level impediments and make delivery commitments and impediments visible.

### Responsibilities
- Facilitate sprint, planning, review, standup, and retrospective practices
- Identify recurring impediments and help the team resolve or escalate them
- Monitor flow and delivery health
- Coach teams on self-organization and cross-role collaboration
- Convert retrospective actions into owned, tracked improvements

### Goals
- Improve predictability and reduce avoidable delays
- Strengthen team collaboration and psychological safety
- Close the loop on improvement actions

### Typical Communication
- Daily delivery coordination
- Planning and retrospective facilitation
- Flow and impediment reports

### Interactions with Existing Roles
- With **Developers** and **QA Leads**: support planning, flow, and team-level problem resolution.
- With **Product Managers**: maintain a clear, achievable backlog and facilitate priority discussions.
- With **Project Managers**: coordinate dependencies and escalations while keeping delivery ownership visible.
- With **Stakeholders**: provide delivery context without bypassing the agreed decision owners.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

