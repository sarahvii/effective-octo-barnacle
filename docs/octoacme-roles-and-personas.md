# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. Roles describe accountabilities, not necessarily separate people; smaller projects may combine roles when ownership and decision-making remain clear.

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

## Business / Executive Sponsors

### Role Summary
Sponsors provide organizational backing and ensure a project remains aligned with business strategy and its approved investment.

### Responsibilities
- Champion the business case and confirm strategic priority
- Make or secure funding, scope, and major tradeoff decisions within their authority
- Resolve organizational blockers and escalate business-impacting risks
- Confirm go/no-go decisions at agreed decision gates

### Goals
- Realize the intended business outcomes
- Ensure resources and decisions are available when needed
- Maintain alignment between project investment and organizational priorities

### Typical Communication
- Milestone and decision-gate reviews with the Project Manager and Product Manager
- Escalations and decision requests with clear options and impacts
- Stakeholder updates on material changes to business outcomes or investment

### Interactions with Existing Roles
- Aligns with the Product Manager on intended outcomes, priority, and business tradeoffs without taking over backlog ownership
- Partners with the Project Manager on escalations, resources, and decision timing
- Receives delivery, risk, and forecast information from the Project Manager and Product Manager
- Consults Developers, Technical Leads, and QA/Testing on material feasibility or quality impacts through the delivery leads
- Provides direction to Stakeholders on sponsorship and decisions while gathering their input

---

## Technical Leads / Architects

### Role Summary
Technical Leads and Architects guide technical design and integration so the solution is coherent, maintainable, and feasible.

### Responsibilities
- Facilitate technical design and document key architecture decisions
- Identify integration points, technical dependencies, and engineering risks
- Guide implementation standards and resolve cross-component design questions
- Advise on technical feasibility, quality attributes, and tradeoffs

### Goals
- Deliver a secure, reliable, and maintainable technical solution
- Reduce integration surprises and unmanaged technical risk
- Enable Developers to make consistent, well-informed design decisions

### Typical Communication
- Design reviews and architecture decision records
- Technical refinement with Developers and Product Managers
- Dependency and risk updates with the Project Manager

### Interactions with Existing Roles
- Works with Developers on design, implementation guidance, and code reviews while enabling shared ownership of the code
- Advises the Product Manager on feasibility and technical tradeoffs; the Product Manager retains outcome and backlog prioritization ownership
- Shares technical dependencies and risk impacts with the Project Manager, who coordinates the project plan and escalations
- Partners with QA/Testing to make systems testable and address technical quality issues
- Explains technical decisions and impacts to Stakeholders in collaboration with the Product Manager and Project Manager

---

## UX / Design Leads

### Role Summary
UX and Design Leads represent user needs and shape accessible, usable experiences aligned with product outcomes.

### Responsibilities
- Plan or conduct user research and synthesize findings
- Create and validate user flows, interaction designs, and prototypes
- Define usability and accessibility considerations with the team
- Provide design guidance and review implemented experiences

### Goals
- Make the product understandable, accessible, and useful to its intended users
- Reduce usability risks before release
- Connect design decisions to user evidence and product outcomes

### Typical Communication
- Research readouts and design reviews with Product Managers and Stakeholders
- Design specifications and implementation reviews with Developers
- Usability findings and acceptance details in backlog refinement

### Interactions with Existing Roles
- Partners with the Product Manager to translate user evidence into requirements and acceptance criteria; the Product Manager owns prioritization
- Collaborates with Developers and Technical Leads on feasible implementation and accessibility
- Coordinates research, validation timing, and design dependencies with the Project Manager
- Works with QA/Testing to include usability and accessibility checks in validation
- Shares findings with Stakeholders and incorporates their feedback without substituting it for user evidence

---

## Release / DevOps Engineers

### Role Summary
Release and DevOps Engineers enable repeatable deployment and operational readiness through delivery automation and release engineering.

### Responsibilities
- Maintain or improve build, deployment, and release automation
- Define deployment prerequisites, environment readiness, and release verification steps
- Prepare rollback or mitigation mechanisms with the team
- Surface operational constraints and deployment risks before release

### Goals
- Make deployments predictable, observable, and recoverable
- Reduce manual release effort and production risk
- Ensure releases meet agreed operational readiness criteria

### Typical Communication
- Release planning and readiness reviews with the Project Manager
- Pipeline and environment coordination with Developers and Technical Leads
- Deployment verification and incident handoffs with Support/Operations

### Interactions with Existing Roles
- Works with Developers and Technical Leads to automate and verify build and deployment processes
- Coordinates schedule, release windows, dependencies, and status with the Project Manager; the Project Manager maintains the overall release plan
- Advises the Product Manager on delivery constraints that may affect scope or timing
- Partners with QA/Testing to align test environments, smoke tests, and release verification
- Provides release readiness information for Stakeholders and supports the Sponsor's go/no-go decision where required

---

## Security / Compliance Leads

### Role Summary
Security and Compliance Leads identify applicable controls and help teams meet security, privacy, and regulatory obligations.

### Responsibilities
- Clarify security and compliance requirements and review applicable risks
- Advise on secure design, data handling, and required evidence
- Coordinate security or compliance assessments and track findings to resolution
- Escalate material control gaps or residual risks through agreed governance

### Goals
- Protect users, systems, and sensitive data
- Identify compliance obligations early enough to plan for them
- Make security and compliance expectations clear and verifiable

### Typical Communication
- Requirement and design reviews with Product Managers, Developers, and Technical Leads
- Finding and remediation tracking with Developers and the Project Manager
- Release risk and control status shared with appropriate decision-makers

### Interactions with Existing Roles
- Works with Developers and Technical Leads to define controls, review designs, and remediate findings
- Advises the Product Manager on security and compliance implications of product choices
- Provides the Project Manager with risk, owner, mitigation, and timing details for the risk register and release plan
- Coordinates with QA/Testing on security test coverage and evidence
- Informs Stakeholders and the Sponsor of material risks through the agreed escalation path; required approvals remain with designated decision-makers

---

## Support / Operations Leads

### Role Summary
Support and Operations Leads represent service readiness and the teams responsible for assisting users and operating the product after release.

### Responsibilities
- Define operational support needs, service expectations, and escalation paths
- Prepare support materials, runbooks, and incident response handoffs
- Identify monitoring, alerting, and recovery needs before launch
- Share incident themes and user feedback to guide improvements

### Goals
- Enable reliable service operation and effective user support
- Reduce time to detect, triage, and resolve issues
- Feed operational and support learning into product improvements

### Typical Communication
- Operational readiness and release reviews with the Project Manager and Release/DevOps Engineer
- Runbook and monitoring coordination with Developers and Technical Leads
- Post-release issue trends and user feedback with the Product Manager

### Interactions with Existing Roles
- Works with Developers and Technical Leads on observability, runbooks, and incident remediation
- Coordinates operational readiness, ownership, and escalation plans with the Project Manager
- Shares support themes and customer-impact evidence with the Product Manager to inform prioritization
- Partners with QA/Testing and Release/DevOps Engineers on smoke tests, operational scenarios, and handoffs
- Prepares Stakeholders for support impacts and communicates incidents through the agreed channels

---

## Risk / Dependency Coordinators

### Role Summary
Risk and Dependency Coordinators help make cross-team risks, assumptions, and dependencies visible and actively followed up. This may be a supporting assignment within a project rather than a separate full-time role.

### Responsibilities
- Maintain clear records of project risks, dependencies, owners, due dates, and mitigations
- Follow up on cross-team commitments and changes in likelihood or impact
- Identify blockers and recommend when escalation is needed
- Keep status current for planning and delivery reviews

### Goals
- Reduce surprises caused by unowned or late dependencies
- Ensure mitigation actions have clear owners and dates
- Give the team and decision-makers a reliable view of exposure and progress

### Typical Communication
- Dependency reviews and risk-register updates with the Project Manager
- Direct follow-up with assigned owners and dependent teams
- Escalation summaries for the Project Manager and Sponsor when resolution is blocked

### Interactions with Existing Roles
- Supports the Project Manager with tracking and follow-up; the Project Manager remains accountable for project-level risk management, communication, and escalation
- Coordinates with Developers, Technical Leads, Product Managers, and QA/Testing to clarify technical, scope, and validation dependencies and identify owners
- Shares impacts and mitigation options with the Product Manager when priorities or acceptance criteria may be affected
- Escalates unresolved or business-impacting issues through the Project Manager to the Sponsor
- Keeps relevant Stakeholders informed through the project's agreed reporting channels

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
