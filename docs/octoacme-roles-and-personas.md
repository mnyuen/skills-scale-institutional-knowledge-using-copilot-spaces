# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. A person may hold more than one role in a small project; the responsibilities and decision boundaries still apply. Teams should identify who is covering each role during initiation or planning.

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

### Interactions
- Work with the Product Manager to clarify requirements and acceptance criteria.
- Coordinate scope, estimates, blockers, and dependencies with the Project Manager.
- Partner with the Technical/Engineering Lead on implementation decisions and with the QA/Test Lead on testability and defect resolution.
- Consult UX/Design, Security, and SRE/Operations Leads when implementation affects their areas.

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

### Interactions
- Agree with the Project Manager on scope priorities, milestones, and decisions that affect delivery.
- Collaborate with UX/Design and Customer Support Leads to understand customer needs and validate usability.
- Set acceptance criteria with Developers and the QA/Test Lead; use Data/Analytics results to assess outcomes.
- Resolve product trade-offs with stakeholders, consulting Security and SRE/Operations Leads about relevant constraints.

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

### Interactions
- Coordinate plans and dependency tracking with the Technical/Engineering Lead and all functional leads.
- Keep the Product Manager and stakeholders informed about schedule, risks, decisions, and changes; the Product Manager owns product priority decisions.
- Facilitate escalation and cross-team coordination without replacing the accountable functional lead's technical or operational decisions.
- Track readiness and handoffs with the Release Manager, QA/Test Lead, and SRE/Operations Lead.

---

## QA/Test Lead

### Role Summary
The QA/Test Lead coordinates the team's approach to verifying that deliverables meet acceptance criteria and quality expectations.

### Responsibilities
- Define a risk-based test approach with Developers and relevant functional leads
- Identify test coverage, environments, data, and automation needs
- Coordinate integration, regression, acceptance, and manual testing as appropriate
- Report test results, defects, and quality risks; verify fixes

### Goals
- Find important defects early and provide transparent evidence of release quality
- Ensure verification is proportionate to project risk and acceptance criteria

### Typical Communication
- Test plans, test results, and defect reports
- Quality risks and release-readiness updates
- Planning and triage discussions with Developers and product/delivery leads

### Interactions
- Partner with the Product Manager to clarify acceptance criteria and communicate whether they have been verified; the Product Manager accepts product outcomes.
- Work with Developers and the Technical/Engineering Lead to design for testability and resolve defects.
- Coordinate with the Release Manager on test completion and with the Security and SRE/Operations Leads on their validation needs.
- Report quality risks to the Project Manager for tracking; testing informs readiness but does not independently approve product scope.

---

## UX/Design Lead

### Role Summary
The UX/Design Lead guides user research and interaction design so that delivered experiences are usable, accessible, and aligned with customer needs.

### Responsibilities
- Plan and synthesize user research and usability feedback
- Create and maintain user flows, prototypes, and design specifications
- Identify accessibility and usability considerations
- Validate designs and implemented experiences with users or appropriate proxies

### Goals
- Make product experiences clear, inclusive, and usable
- Reduce avoidable rework by validating assumptions early

### Typical Communication
- Research findings, design artifacts, and usability reports
- Design reviews with product, engineering, and stakeholder groups
- Accessibility and usability issues in backlog or project tracking

### Interactions
- Work with the Product Manager to connect user needs and research findings to product priorities and requirements.
- Collaborate with Developers and the Technical/Engineering Lead on feasible implementation and review the built experience.
- Share user feedback and design dependencies with the Project Manager for planning.
- Coordinate with Customer Support Lead to incorporate recurring customer issues and with QA/Test Lead on usability and accessibility checks.

---

## Data/Analytics Lead

### Role Summary
The Data/Analytics Lead helps teams define measurable outcomes, collect trustworthy product data, and interpret results.

### Responsibilities
- Define metric definitions and measurement plans with product stakeholders
- Identify instrumentation, data-quality, privacy, and reporting requirements
- Coordinate implementation and validation of analytics with Developers
- Analyze results and communicate limitations and findings

### Goals
- Ensure project outcomes can be measured with reliable, relevant evidence
- Help teams learn from launches and make informed product decisions

### Typical Communication
- Metric definitions, instrumentation plans, and dashboards
- Data-quality checks and analysis summaries
- Outcome reviews with product and stakeholder groups

### Interactions
- Partner with the Product Manager to define success measures and interpret results against product goals.
- Coordinate required instrumentation with Developers and the Technical/Engineering Lead, and align event and data needs with the UX/Design Lead.
- Help the Project Manager incorporate measurement work and dependencies into the delivery plan.
- Share post-release insights with Customer Support and other stakeholders; consult Security Lead on appropriate data handling.

---

## Security Lead

### Role Summary
The Security Lead advises the project on security requirements, risk reduction, and readiness to handle security issues.

### Responsibilities
- Identify security and privacy risks and applicable requirements
- Advise on secure design, access controls, and security testing
- Review significant security findings and coordinate remediation or escalation
- Confirm security-related release prerequisites and incident contacts are understood

### Goals
- Reduce security risk while enabling delivery
- Make security ownership, exceptions, and unresolved risks visible

### Typical Communication
- Security requirements and risk-register entries
- Review findings, remediation tracking, and escalation notices
- Security input to design and release-readiness reviews

### Interactions
- Advise the Product Manager on security implications of product choices and requirements.
- Work with Developers and the Technical/Engineering Lead to address security in design and implementation.
- Coordinate with QA/Test and SRE/Operations Leads on verification and incident readiness.
- Make risks and required actions visible to the Project Manager and Release Manager; follow the security incident runbook and notify Security on-call for incidents.

---

## SRE/Operations Lead

### Role Summary
The SRE/Operations Lead defines operational requirements and helps ensure services can be deployed, observed, and supported reliably.

### Responsibilities
- Define reliability, availability, monitoring, and recovery requirements
- Establish operational readiness needs, including runbooks and alerting
- Review capacity, dependencies, and deployment or rollback considerations
- Coordinate response and learning for service incidents

### Goals
- Deliver services that meet agreed reliability needs
- Make operational ownership and production risks clear before launch

### Typical Communication
- Service-level objectives, dashboards, and readiness checklists
- Runbooks, incident updates, and post-incident actions
- Deployment coordination with engineering and release roles

### Interactions
- Work with Developers and the Technical/Engineering Lead on observability, reliability, and operability by design.
- Advise the Product Manager on reliability trade-offs and the Project Manager on operational dependencies and risks.
- Partner with the Release Manager to confirm production readiness, deployment monitoring, and rollback plans.
- Coordinate with Customer Support Lead on customer-impact communications and with Security Lead on incident response and controls.

---

## Release Manager

### Role Summary
The Release Manager coordinates release planning and execution, ensuring required approvals, readiness information, and communications are in place.

### Responsibilities
- Coordinate release scope, schedule, and cross-team dependencies
- Track completion of acceptance criteria, CI, security checks, and smoke-test preparation
- Confirm deployment, verification, communication, and rollback plans are documented
- Coordinate deployment status and escalate release blockers to accountable leads

### Goals
- Make releases predictable, traceable, and appropriately risk-managed
- Ensure teams know their responsibilities before, during, and after deployment

### Typical Communication
- Release plans, checklists, and release notes
- Go/no-go readiness summaries and deployment updates
- Post-deployment verification and rollback communications

### Interactions
- Coordinate release timing and scope with the Project Manager; the Product Manager confirms product scope and acceptance.
- Collect readiness evidence from QA/Test, Security, SRE/Operations, and engineering leads.
- Work with Developers and SRE/Operations Lead during deployment and verification, and coordinate stakeholder notices with the Project Manager and Customer Support Lead.
- Escalate unresolved risks to the accountable leads and follow the agreed release and incident processes; the Release Manager coordinates the process rather than substituting for specialist approvals.

---

## Customer Support Lead

### Role Summary
The Customer Support Lead represents support and customer-service needs in project planning and prepares support teams for changes that affect customers.

### Responsibilities
- Surface recurring customer issues and support requirements
- Identify support documentation, training, and launch-readiness needs
- Coordinate support feedback and customer-impact information during releases or incidents
- Summarize post-launch questions and trends for continuous improvement

### Goals
- Help customers and support teams navigate product changes effectively
- Ensure customer feedback informs prioritization and follow-up work

### Typical Communication
- Support readiness plans, knowledge-base updates, and FAQs
- Customer issue trends and launch feedback
- Incident and release communications with support teams

### Interactions
- Share customer problems and feedback with the Product Manager to inform priorities and with the UX/Design Lead to inform research and usability work.
- Coordinate launch schedules and customer-facing messaging with the Project Manager and Release Manager.
- Relay production issues to the SRE/Operations Lead and Developers through agreed incident channels.
- Contribute post-release feedback and recurring issues to the Data/Analytics Lead and project retrospectives.

---

## Technical/Engineering Lead

### Role Summary
The Technical/Engineering Lead provides technical direction and coordinates engineering decisions and dependencies across the delivery team.

### Responsibilities
- Guide architecture and implementation decisions
- Identify technical risks, integration points, and cross-team dependencies
- Support estimation and sustainable engineering practices
- Coordinate technical reviews and communicate feasibility and trade-offs

### Goals
- Maintain a coherent, secure, and maintainable technical solution
- Enable Developers to deliver reliably while making technical risks visible early

### Typical Communication
- Technical designs, decision records, and dependency updates
- Engineering estimates and risk assessments
- Coordination with functional leads during planning and delivery

### Interactions
- Translate Product Manager priorities into technical options and explain trade-offs.
- Coordinate implementation across Developers and keep the Project Manager informed of technical dependencies and risks.
- Partner with QA/Test, Security, and SRE/Operations Leads to include quality, security, and operability in the solution.
- Align design feasibility with the UX/Design Lead and release readiness with the Release Manager.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Assign named owners for relevant roles during planning; one person may cover multiple roles, but teams should make ownership and escalation paths explicit.
