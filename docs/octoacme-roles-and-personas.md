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

## Scrum Master / Agile Delivery Facilitator

### Role Summary
Scrum Masters and Agile Delivery Facilitators enable effective team delivery by facilitating ceremonies, reinforcing team agreements, removing impediments, and improving flow.

### Responsibilities
- Facilitate planning, standups, reviews, retrospectives, and other agreed ceremonies
- Identify and help resolve delivery impediments and process bottlenecks
- Reinforce working agreements and encourage continuous improvement
- Visualize flow and help the team improve predictability
- Coordinate dependencies that affect team-level delivery

### Goals
- Improve team flow and delivery predictability
- Reduce avoidable impediments and recurring process issues
- Build a self-managing, continuously improving team

### Typical Communication
- Daily facilitation and team retrospectives
- Impediment logs and flow metrics
- Coordination with Project Managers on cross-team dependencies

### Interactions with Existing Roles
- With **Developers**: Raises blockers, protects focus, and supports sustainable engineering and delivery practices.
- With **Product Managers**: Helps ensure backlog items are ready for planning and communicates delivery constraints or priority changes.
- With **Project Managers**: Coordinates cross-team dependencies, risks, schedules, and escalations while avoiding duplication of project reporting.

---

## UX / Research Lead

### Role Summary
UX and Research Leads represent customer needs throughout discovery and delivery. They lead research, usability testing, information architecture, and experience design.

### Responsibilities
- Plan and conduct user research and usability testing
- Translate findings into personas, journeys, insights, and experience requirements
- Create or guide prototypes and interaction designs
- Advocate for accessibility and consistent, usable experiences
- Validate whether delivered solutions meet user needs

### Goals
- Improve usability, accessibility, and customer satisfaction
- Ground product decisions in evidence from real users
- Reduce the cost of late usability and design changes

### Typical Communication
- Discovery workshops and research readouts
- Prototype reviews and usability test findings
- Design specifications and acceptance criteria

### Interactions with Existing Roles
- With **Product Managers**: Partners to frame problems, prioritize research questions, validate outcomes, and communicate customer evidence.
- With **Developers**: Provides design intent, usage constraints, and feasible implementation guidance; receives technical feedback on prototypes and edge cases.
- With **Project Managers**: Identifies research and design dependencies, timelines, and decisions that may affect scope or delivery.

---

## Release / DevOps Engineer

### Role Summary
Release and DevOps Engineers own deployment readiness, environment coordination, release automation, operational checks, and rollback planning.

### Responsibilities
- Automate and maintain build, deployment, and environment processes
- Coordinate release schedules, dependencies, and approvals
- Define operational readiness checks and rollback procedures
- Monitor releases and support post-deployment verification
- Identify and mitigate infrastructure and availability risks

### Goals
- Deliver frequent, repeatable, reversible releases
- Reduce deployment failures and recovery time
- Maintain reliable, observable production environments

### Typical Communication
- Release plans and deployment runbooks
- Environment and change notifications
- Operational readiness and incident reviews

### Interactions with Existing Roles
- With **Developers**: Reviews production changes, supports testability and observability, and coordinates fixes or rollbacks.
- With **Product Managers**: Aligns rollout sequencing, feature flags, customer impact, and product success measures.
- With **Project Managers**: Communicates release windows, dependencies, readiness status, and schedule risks.

---

## Quality Assurance Lead

### Role Summary
Quality Assurance Leads define test strategy and quality gates, coordinate test execution, and help the team make informed decisions about defects and release readiness.

### Responsibilities
- Define and maintain test strategy across feature, integration, system, and regression levels
- Establish quality gates and release entry and exit criteria
- Facilitate defect triage and track quality risks
- Advocate for testability, maintainability, and automation
- Report testing status and unresolved quality issues

### Goals
- Prevent defects from reaching customers
- Provide clear evidence of product quality
- Improve defect detection and feedback cycle time

### Typical Communication
- Test plans and quality reports
- Defect triage and risk reviews
- Release readiness discussions

### Interactions with Existing Roles
- With **Developers**: Partners on testability, automated tests, reproducible defects, and remediation priorities.
- With **Product Managers**: Clarifies acceptance criteria, validates edge cases, and explains product or customer impact.
- With **Project Managers**: Reports quality risks and their effects on scope, schedule, and release decisions.

---

## Customer / Business Stakeholder Representative

### Role Summary
Customer and Business Stakeholder Representatives provide domain knowledge, validate business requirements, and represent operational and customer perspectives during delivery decisions.

### Responsibilities
- Supply domain context and clarify real-world workflows
- Validate requirements and business rules
- Participate in prioritization and scope trade-offs
- Support user acceptance, training, and operational readiness
- Surface stakeholder concerns and unresolved decisions

### Goals
- Ensure delivered solutions meet business and customer needs
- Increase adoption and operational readiness
- Reduce late disagreement about scope and outcomes

### Typical Communication
- Requirement and acceptance workshops
- Stakeholder demonstrations and feedback sessions
- Business readiness and go-live reviews

### Interactions with Existing Roles
- With **Product Managers**: Provides domain input, validates priorities and outcomes, and confirms business acceptance.
- With **Developers**: Answers domain questions and reviews scenarios or prototypes where user workflow matters.
- With **Project Managers**: Supports approvals, communicates stakeholder dependencies, and clarifies decision and escalation needs.

---

## Security / Compliance Specialist

### Role Summary
Security and Compliance Specialists define security and compliance requirements, assess project risks, and advise teams on controls and mitigations.

### Responsibilities
- Review solutions for security, privacy, and regulatory requirements
- Define applicable controls and evidence requirements
- Facilitate threat and compliance risk assessments
- Advise on remediation, exceptions, and risk acceptance
- Support security reviews and audit readiness

### Goals
- Prevent unacceptable security and compliance exposure
- Embed appropriate controls into normal delivery
- Provide traceable evidence for approvals and audits

### Typical Communication
- Threat, privacy, and compliance assessments
- Risk registers and remediation plans
- Security review and approval records

### Interactions with Existing Roles
- With **Developers**: Reviews designs and implementation, recommends secure patterns, and tracks remediation.
- With **Product Managers**: Explains compliance or security trade-offs that affect scope, prioritization, or timing.
- With **Project Managers**: Records risks and dependencies, identifies mandatory delivery gates, and escalates unresolved issues.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

