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

## Release / Deployment Managers

### Role Summary
Release / Deployment Managers own release readiness and coordinate the activities required to deliver a safe, observable deployment.

### Responsibilities
- Coordinate deployment windows, approvals, and release candidates
- Confirm that acceptance criteria, CI, security checks, and smoke tests are complete
- Maintain rollback and mitigation plans
- Communicate release status and support readiness to stakeholders

### Goals
- Reduce deployment risk and release-related rework
- Ensure releases are reversible and observable
- Keep delivery, operations, and support teams aligned on launch timing

### Typical Communication
- Release readiness reviews and go/no-go decisions
- Deployment plans, release notes, and rollback instructions
- Post-deployment verification updates

### Interactions with Existing Roles
- With Developers and QA, validates release candidates and confirms known defects or release blockers.
- With Product Managers, aligns release scope, timing, and customer communications.
- With Project Managers, coordinates the release plan, dependencies, and stakeholder updates.

---

## QA Leads / Testing Leads

### Role Summary
QA Leads / Testing Leads define the quality strategy and ensure that products meet agreed acceptance criteria before release.

### Responsibilities
- Define test strategy, quality gates, and automation priorities
- Plan unit, integration, end-to-end, accessibility, and manual test coverage
- Track defects and participate in release readiness decisions
- Promote testability and consistent acceptance criteria

### Goals
- Identify defects early and reduce escaped defects
- Provide consistent, evidence-based quality signals
- Improve test coverage and confidence in delivery

### Typical Communication
- Test plans and quality status reports
- Defect triage and acceptance discussions
- Release go/no-go and risk reviews

### Interactions with Existing Roles
- With Developers, collaborates on testability, test coverage, environment needs, and defect resolution.
- With Product Managers, clarifies acceptance criteria and validates that delivered behavior meets customer needs.
- With Project Managers, reports quality risks, dependencies, and testing milestones.

---

## DevOps / Site Reliability Engineers

### Role Summary
DevOps / Site Reliability Engineers provide reliable delivery pipelines, environments, observability, and operational support.

### Responsibilities
- Build and maintain CI/CD pipelines and deployment environments
- Establish monitoring, alerting, logging, and capacity planning
- Define operational readiness requirements and incident support paths
- Improve system resilience and automate repetitive operational work

### Goals
- Make deployments repeatable and recoverable
- Improve availability, performance, and observability
- Reduce operational toil and mean time to recovery

### Typical Communication
- Architecture and operational readiness reviews
- Service-level and incident dashboards
- Deployment, capacity, and post-incident reports

### Interactions with Existing Roles
- With Developers, improves deployment automation, instrumentation, and production readiness.
- With Product Managers, provides operational impact and feasibility information for roadmap decisions.
- With Project Managers, identifies infrastructure dependencies, delivery risks, and incident follow-up work.

---

## Business Analysts / Business Owners

### Role Summary
Business Analysts / Business Owners translate business needs into clear requirements and help stakeholders resolve scope and policy questions.

### Responsibilities
- Gather and clarify business needs and constraints
- Define detailed requirements, process impacts, and measures of success
- Resolve requirement gaps and maintain traceability to outcomes
- Coordinate stakeholder review and sign-off

### Goals
- Ensure requirements reflect real business needs
- Minimize ambiguity and late-stage scope changes
- Improve alignment between intended outcomes and delivered behavior

### Typical Communication
- Requirements workshops and process models
- Stakeholder interviews and decision logs
- Traceability and sign-off reviews

### Interactions with Existing Roles
- With Developers and QA, clarifies requirements, edge cases, and acceptance evidence.
- With Product Managers, contributes business context and helps refine prioritized outcomes.
- With Project Managers, communicates scope decisions, dependencies, and stakeholder approvals.

---

## Security Leads

### Role Summary
Security Leads provide security and compliance guidance throughout planning, implementation, release, and incident response.

### Responsibilities
- Define security requirements and threat-modeling expectations
- Coordinate security reviews and vulnerability remediation
- Advise on compliance obligations and risk treatment
- Support incident response and security monitoring

### Goals
- Prevent security weaknesses and reduce exposure
- Ensure security risks are understood and intentionally managed
- Support secure, compliant delivery without unnecessary delays

### Typical Communication
- Threat models and security risk assessments
- Security review findings and remediation plans
- Compliance and incident updates

### Interactions with Existing Roles
- With Developers and DevOps / SRE, reviews designs and implementation controls and advises on secure operations.
- With QA, defines security test needs and validates remediation.
- With Product Managers and Project Managers, communicates residual risk, required mitigations, and release impact.

---

## Support Leads

### Role Summary
Support Leads represent customer and operational support needs and help teams prepare for successful adoption and ongoing issue resolution.

### Responsibilities
- Identify support requirements and likely customer impact
- Prepare knowledge articles, escalation paths, and support staffing
- Coordinate defect reproduction and customer communication
- Feed recurring customer issues into prioritization and improvement work

### Goals
- Improve customer readiness and response time
- Reduce recurring defects and support burden
- Ensure product changes are usable and understandable for customers

### Typical Communication
- Support readiness reviews and escalation guides
- Known issue and workaround updates
- Customer-impact summaries and post-release feedback

### Interactions with Existing Roles
- With Product Managers, shares customer needs, feedback, and known usability or operational issues.
- With Developers and QA, provides reproducible cases and validates fixes and workarounds.
- With Project Managers and Release / Deployment Managers, participates in release planning and launch communication.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

