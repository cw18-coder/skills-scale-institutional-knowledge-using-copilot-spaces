# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

Project Manager (PM) refers to delivery coordination; Product Manager (PdM) refers to product vision and prioritization. Identify the project's Product Lead explicitly for escalation, whether that responsibility is held by the PdM or another named person.

These personas describe responsibilities, not mandatory new positions. Smaller teams may combine roles, but each applicable responsibility, approval, and handoff must have a named owner. Record owners and agreed decision authority in the Project Charter / One-pager and release plan. Confirm boundaries with stakeholders; contributing readiness evidence does not automatically grant release approval authority.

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

## Product Managers (PdM)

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

## Project Managers (PM)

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

## QA / Testing Lead

### Role Summary
The QA / Testing Lead coordinates quality validation and provides evidence that a change meets acceptance criteria and the Definition of Done.

### Responsibilities
- Plan regression, exploratory, and acceptance testing
- Track defects and report quality risks and readiness evidence
- Coordinate test coverage across functional and user-facing requirements

### Goals
- Discover defects before release
- Make quality and acceptance validation transparent

### Typical Communication
- Test plans, defect reports, and readiness summaries
- Planning discussions and release checklist reviews

### Collaboration and Handoffs
- Work with Developers on testability and defect resolution; Developers retain ownership of their tests and fixes
- Clarify acceptance criteria with the PdM and report quality risks and dependencies to the PM
- Coordinate smoke tests with the DevOps / Release Engineer and usability and accessibility checks with the UX / Design Representative
- Supply validation evidence to the named release decision owner rather than independently authorizing release

---

## Stakeholder / Business Representative

### Role Summary
Stakeholders represent affected business groups and provide requirements, feedback, and approvals within agreed authority.

### Responsibilities
- Supply business needs, constraints, and adoption requirements
- Review milestone outcomes and provide timely feedback
- Make decisions or approvals assigned in the project charter

### Goals
- Align delivery with business needs
- Reduce late requirement changes and approval delays

### Typical Communication
- Kickoff discussions, milestone reviews, and PM-led status updates
- Documented feedback and approval decisions

### Collaboration and Handoffs
- Partner with the PdM on customer needs and success measures; the PdM retains backlog prioritization
- Raise dependencies and decision requests through the PM
- Clarify requirements with Developers through the agreed delivery process, rather than assigning unplanned work directly
- Escalate decisions outside assigned authority through the documented escalation path

---

## Executive Sponsor

### Role Summary
The Executive Sponsor champions project outcomes and resolves funding, resource, and strategic decisions beyond the delivery team's authority.

### Responsibilities
- Secure resources and organizational support
- Resolve escalated cross-team conflicts
- Decide funding and strategic scope changes within agreed authority

### Goals
- Keep projects aligned with organizational priorities
- Unblock decisions that the delivery team cannot resolve

### Typical Communication
- Milestone briefings and escalated decision requests
- Recorded resource, funding, and strategic decisions

### Collaboration and Handoffs
- Receive escalations through Team-level -> PM -> Product Lead -> Sponsor, as defined in the risk and communication process
- Work with the PM on resource constraints and with the PdM / Product Lead on strategic trade-offs
- Return decisions to the PM for documentation and coordination; the PdM retains backlog prioritization and the PM retains daily delivery coordination

---

## Technical Lead

### Role Summary
The Technical Lead coordinates technical design and engineering decisions so implementation is coherent, maintainable, and feasible.

### Responsibilities
- Guide architecture, integration design, and engineering standards
- Coordinate technical reviews and dependency resolution
- Identify technical risks and guide mitigation work

### Goals
- Reduce integration surprises and technical rework
- Enable reliable, maintainable delivery

### Typical Communication
- Technical design documents and code reviews
- Estimates, dependency updates, and technical-risk reports

### Collaboration and Handoffs
- Support Developers with architecture and estimates without replacing their implementation ownership
- Advise the PdM on feasibility and technical trade-offs
- Give the PM visibility into technical risks and dependencies; the PM retains schedule and coordination ownership
- Coordinate operational requirements with DevOps and mitigations with the Security / Compliance Representative

---

## DevOps / Release Engineer

### Role Summary
The DevOps / Release Engineer coordinates deployment execution and operational readiness, including verification and recovery.

### Responsibilities
- Maintain build and deployment automation
- Prepare monitoring, rollback procedures, and operational handoffs
- Execute planned deployments and capture post-deployment verification evidence

### Goals
- Make releases repeatable and observable
- Reduce deployment failures and recovery time

### Typical Communication
- Release checklists, deployment status, and verification results
- On-call handoff notes and incident updates

### Collaboration and Handoffs
- Work with Developers on build and operational readiness and with QA on staging and production smoke tests
- Coordinate release windows and incident communication with the PM and release scope with the PdM
- Supply readiness evidence to the named release decision owner; execute deployment after the agreed authorization
- Hand monitoring, known issues, and rollback procedures to named on-call responders; follow the release guide to trigger incident response and notify on-call when deployment fails

---

## Security / Compliance Representative

### Role Summary
The Security / Compliance Representative helps the team address security risks and applicable compliance requirements throughout delivery.

### Responsibilities
- Identify security and applicable compliance requirements
- Coordinate review of scan findings and security risks
- Advise on remediation, required evidence, and security-incident escalation

### Goals
- Discover and mitigate risks early
- Make applicable requirements and unresolved findings visible

### Typical Communication
- Security review findings and remediation tracking
- Risk-register updates and security readiness evidence

### Collaboration and Handoffs
- Work with Developers and the Technical Lead on mitigations, while implementation remains with Developers
- Give the PM risks to track with named mitigation owners and agree requirement priority with the PdM
- Provide findings and required review evidence to the named decision owner; record unresolved risks rather than implying that passing scans alone authorizes release
- For security incidents, follow the existing security incident runbook and notify Security on-call; this advisory persona does not replace the on-call responder

---

## UX / Design Representative

### Role Summary
The UX / Design Representative translates user research into usable, accessible interaction designs and validates user-facing solutions.

### Responsibilities
- Develop designs informed by user research
- Identify usability and accessibility requirements
- Validate designs and delivered experiences with users

### Goals
- Improve usability and accessibility
- Reduce design ambiguity and user-facing rework

### Typical Communication
- Research findings, design specifications, and prototypes
- Design reviews and usability validation results

### Collaboration and Handoffs
- Partner with the PdM on research and success measures; the PdM retains product vision and prioritization
- Work with Developers on feasible designs and hand off specifications before implementation
- Coordinate usability and accessibility validation with QA and report design dependencies to the PM

---

## Customer Support / Customer Success Representative

### Role Summary
The Customer Support / Customer Success Representative prepares customers and support teams for changes and brings post-release feedback into delivery planning.

### Responsibilities
- Prepare support and adoption guidance
- Surface customer-impact risks and communicate known issues through agreed channels
- Triage post-release feedback and provide reproducible issue reports

### Goals
- Improve adoption and reduce customer disruption
- Turn customer feedback into actionable product improvements

### Typical Communication
- Release guidance, support briefings, and known-issue updates
- Customer feedback summaries and defect reports

### Collaboration and Handoffs
- Coordinate release notes and support readiness with the PM and named release owner
- Give the PdM customer feedback for outcome measurement and backlog prioritization
- Supply Developers and QA with reproducible defects and customer impact
- Route urgent operational issues to the named on-call responders and coordinate customer updates with the PM through agreed incident communication channels

---

## Ownership and Handoff Examples

Confirm the named owners and authority for these activities during planning. The examples clarify collaboration without adding approval gates or changing the existing release and escalation processes.

| Activity | Ownership and handoff | Project outcome |
| --- | --- | --- |
| Acceptance validation | The PdM clarifies acceptance criteria with stakeholders; Developers implement and test; QA coordinates validation and records evidence. UX contributes usability and accessibility results. The PM tracks blockers and QA hands findings to Developers for fixes and to the named decision owner for readiness review. | Shared criteria and visible evidence reduce rework and escaped defects. |
| Risk escalation | The person identifying a risk informs the PM, who ensures the risk register names a mitigation owner. The Technical Lead or Security Representative advises as appropriate. Unresolved decisions follow Team-level -> PM -> Product Lead -> Sponsor; security incidents follow the security incident runbook and notify Security on-call. | Explicit ownership and preserved escalation paths enable earlier mitigation and faster decisions. |
| Release readiness | Developers provide merged changes and passing CI; QA supplies acceptance and smoke-test evidence; Security supplies applicable review findings; DevOps prepares monitoring and rollback readiness; Support prepares guidance. The PM coordinates the checklist, the agreed release decision owner authorizes release, and DevOps deploys, verifies, and hands off to on-call. | Clear operational handoffs reduce release surprises and improve recovery readiness. |
| Post-release feedback | Support sends reproducible defects to Developers and QA and customer feedback to the PdM. The PdM prioritizes improvements and measures outcomes; the PM coordinates follow-up owners and captures retrospective actions. Urgent incidents go to on-call through the existing incident process. | Customer evidence informs prioritization, improves adoption, and supports continuous improvement. |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

