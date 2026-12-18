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

## UX / Product Designers

### Role Summary
UX and Product Designers turn customer needs and product goals into accessible, usable experiences.

### Responsibilities
- Lead discovery and usability research, and translate findings into user flows, prototypes, and design requirements
- Define interaction patterns and accessibility considerations
- Validate designs with users and stakeholders, and incorporate feedback

### Interactions with Existing Roles
- Partner with Product Managers to frame problems, validate user needs, and prioritize experience improvements
- Work with Developers to assess feasibility and ensure the delivered experience matches the design intent
- Collaborate with QA on usability and accessibility acceptance criteria
- Coordinate with Project Managers on discovery milestones, dependencies, and design reviews

### Typical Communication
- Research readouts, design reviews, prototypes, and documented design decisions

---

## QA Leads / Quality Engineers

### Role Summary
QA Leads and Quality Engineers help teams deliver software that meets acceptance criteria and quality expectations.

### Responsibilities
- Define the test approach and coordinate automated and manual testing
- Maintain appropriate test coverage and report quality risks and defects
- Validate acceptance criteria and summarize test results for release readiness

### Interactions with Existing Roles
- Work with Developers to make features testable, investigate defects, and prevent regressions
- Align with Product Managers on acceptance criteria and expected behavior
- Coordinate test scope and timing with Project Managers, surfacing quality risks early
- Partner with Release Managers and Site Reliability Engineers on smoke tests and production verification

### Typical Communication
- Test plans, defect reports, quality dashboards, and release-readiness updates

---

## Release Managers / Delivery Managers

### Role Summary
Release Managers and Delivery Managers coordinate the readiness and execution of releases across the teams involved.

### Responsibilities
- Coordinate release scope, milestones, and deployment windows
- Track readiness criteria, communications, and dependencies
- Ensure rollback or mitigation plans and post-release verification are prepared

### Interactions with Existing Roles
- Align with Product Managers on release scope and customer impact
- Confirm deployment readiness with Developers and operational readiness with Site Reliability Engineers
- Coordinate quality gates and smoke tests with QA Leads
- Work with Security Leads on identified security risks and required review
- Coordinate release timing and communications with Project Managers, stakeholders, and Support / Customer Success

### Typical Communication
- Release plans, readiness checklists, deployment updates, and release notes

---

## Security / Compliance Leads

### Role Summary
Security and Compliance Leads help teams identify and address security, privacy, and regulatory risks relevant to a project.

### Responsibilities
- Clarify applicable security and compliance requirements early in planning
- Review threat models, controls, and security findings; coordinate remediation guidance
- Advise on risk treatment and escalate unresolved or material risks through established channels

### Interactions with Existing Roles
- Advise Product Managers on security and compliance trade-offs during discovery and prioritization
- Partner with Developers on secure design, implementation, and remediation
- Coordinate security testing with QA Leads
- Keep Project Managers informed of security risks, dependencies, and review milestones
- Work with Release Managers on release readiness concerns; risk acceptance follows the organization's established authority and process

### Typical Communication
- Security reviews, risk-register updates, remediation tracking, and escalation briefings

---

## Site Reliability Engineers / Operations Leads

### Role Summary
Site Reliability Engineers and Operations Leads ensure services can be deployed, observed, and operated reliably.

### Responsibilities
- Define or advise on service-level objectives, reliability requirements, and operational readiness
- Establish observability needs and support capacity and resilience planning
- Prepare operational runbooks and coordinate incident response and service recovery

### Interactions with Existing Roles
- Collaborate with Developers on operability, instrumentation, and reliability improvements
- Work with QA Leads to include operational checks and smoke tests
- Coordinate deployment, rollback, and monitoring plans with Release Managers
- Surface operational risks, dependencies, and readiness milestones to Project Managers
- Provide Product Managers with reliability impact and incident learnings relevant to product outcomes

### Typical Communication
- Operational readiness reviews, dashboards, runbooks, incident updates, and reliability reviews

---

## Support / Customer Success Representatives

### Role Summary
Support and Customer Success Representatives bring customer-impact and adoption needs into project planning and delivery.

### Responsibilities
- Share customer feedback, common support issues, and adoption needs
- Prepare support materials and communicate known issues or customer-impacting changes
- Track post-release feedback and route issues to the teams responsible for resolution

### Interactions with Existing Roles
- Provide customer evidence and adoption insights to Product Managers
- Share reproducible customer issues and impact with Developers and QA Leads
- Coordinate readiness materials and customer communications with Release Managers and Project Managers
- Keep stakeholders informed of support themes and customer impact after release

### Typical Communication
- Customer feedback summaries, support documentation, known-issue notes, and release communications

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
