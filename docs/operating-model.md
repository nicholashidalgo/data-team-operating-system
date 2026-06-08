# Operating Model

This document defines the end-to-end lifecycle through which analytical work is requested, assessed, prioritized, built, accepted, and measured. Every stage has an owner, defined inputs, decision criteria, approval authority, expected outputs, an escalation path, and the metrics used to assess health.

---

## Lifecycle Overview

```mermaid
flowchart LR
    A[Business Request] --> B[Demand Intake]
    B --> C[Value / Risk / Effort Assessment]
    C --> D[Portfolio Prioritization]
    D --> E[Capacity Assignment]
    E --> F[Delivery Planning]
    F --> G[Build and Validation]
    G --> H[Business Acceptance]
    H --> I[Release and Adoption]
    I --> J[Benefits and Usage Review]
    J -->|New demand identified| B
    D -->|Deferred or declined| B
    G -->|Quality gate failure| F
```

---

## Stage Definitions

### Stage 1: Business Request

| Field | Detail |
|---|---|
| Owner | Business Sponsor |
| Required inputs | Problem statement or opportunity description, named business contact, rough urgency signal |
| Decision criteria | Is this a real analytical need or an operational system request? Does a team member exist to own it? |
| Approval authority | Business Sponsor submits; Data Lead acknowledges receipt |
| Expected outputs | Logged intake ticket in the demand register with status "Received" |
| Escalation path | If no business sponsor can be identified within five business days, the request is held until one is named |
| Metrics | Volume of requests received per quarter, median time from submission to intake review |

---

### Stage 2: Demand Intake

| Field | Detail |
|---|---|
| Owner | Data Lead |
| Required inputs | Completed intake form (see [templates/intake-form.md](../templates/intake-form.md)), business sponsor confirmation |
| Decision criteria | Is the problem statement clear enough to assess? Are success criteria stated? Is a source system identified? |
| Approval authority | Data Lead |
| Expected outputs | Intake record with populated fields; requests that cannot be scoped move to "Needs Clarification" status |
| Escalation path | If clarification is not received within 10 business days, the request is administratively closed with a documented reason |
| Metrics | Intake completeness rate, rework rate on incomplete submissions |

---

### Stage 3: Value / Risk / Effort Assessment

| Field | Detail |
|---|---|
| Owner | Data Lead, Engineering Lead (joint) |
| Required inputs | Completed intake record, access to relevant source system documentation or data sample |
| Decision criteria | Strategic alignment score, estimated user reach, data readiness, delivery effort estimate, dependency list |
| Approval authority | Data Lead approves the assessment before it moves to prioritization |
| Expected outputs | Scored assessment record; populated priority scoring worksheet (see [docs/prioritization-playbook.md](prioritization-playbook.md)) |
| Escalation path | If the Data Lead and Engineering Lead cannot agree on effort estimate, the Product Owner casts the deciding vote |
| Metrics | Assessment cycle time, accuracy of effort estimates vs. actuals over rolling four quarters |

---

### Stage 4: Portfolio Prioritization

| Field | Detail |
|---|---|
| Owner | Data Lead |
| Required inputs | Scored assessment records for all items in the current prioritization cycle, current capacity outlook, active portfolio register |
| Decision criteria | Priority score, capacity headroom, strategic dependencies, regulatory urgency |
| Approval authority | Product Owner approves the final prioritization order; Business Sponsors may advocate but do not have unilateral authority to change sequence |
| Expected outputs | Ranked backlog with statuses ("Committed," "Planned," "Deferred," "Declined"); written rationale for any item ranked lower than the submitting sponsor expected |
| Escalation path | Disputes from Business Sponsors escalate to Product Owner; disputes involving regulatory or compliance items also notify the Business Sponsor's leadership |
| Metrics | Portfolio coverage ratio (committed work as a share of capacity), deferred backlog age, percentage of deferred items that are eventually promoted |

---

### Stage 5: Capacity Assignment

| Field | Detail |
|---|---|
| Owner | Data Lead |
| Required inputs | Approved prioritization order, analyst availability and skill mapping, upcoming leave and commitments |
| Decision criteria | Skill match to initiative requirements, load balance across the team, runway to next prioritization cycle |
| Approval authority | Data Lead |
| Expected outputs | Assignment sheet showing initiative, assigned analyst(s), and planned start date |
| Escalation path | Resource conflicts between two high-priority initiatives escalate to Product Owner for resolution within two business days |
| Metrics | Average analyst utilization, unplanned assignment changes per quarter, analyst allocation to strategic versus reactive work |

---

### Stage 6: Delivery Planning

| Field | Detail |
|---|---|
| Owner | Data Lead, assigned analyst |
| Required inputs | Capacity assignment, access to source data, acceptance criteria from the Business Sponsor |
| Decision criteria | Can a working milestone be reached within two weeks? Are data access, environment, and tooling confirmed? |
| Approval authority | Data Lead signs off on the delivery plan before build begins |
| Expected outputs | Delivery plan with milestones, acceptance criteria, data quality gate definition, stakeholder communication schedule |
| Escalation path | If source data access is not resolved within five business days of planned start, the initiative is paused and Business Sponsor is notified |
| Metrics | Percentage of initiatives with documented acceptance criteria before build, plan adherence (milestone hit rate) |

---

### Stage 7: Build and Validation

| Field | Detail |
|---|---|
| Owner | Assigned analyst, Engineering Lead (for architecture decisions) |
| Required inputs | Delivery plan, source data access, acceptance criteria |
| Decision criteria | Does the output meet the stated acceptance criteria? Have data quality checks been run and documented? Have peer review and schema review been completed? |
| Approval authority | Data Lead approves exit from this stage; Engineering Lead approves architecture-level decisions during build |
| Expected outputs | Completed analytical product or data asset, data quality validation results, peer review record, release candidate artifact |
| Escalation path | If a quality gate fails, the analyst and Data Lead jointly determine whether to remediate in scope or negotiate a scope reduction with the Business Sponsor |
| Metrics | Quality gate pass rate on first submission, rework cycles per initiative, defects reported post-release |

---

### Stage 8: Business Acceptance

| Field | Detail |
|---|---|
| Owner | Business Sponsor |
| Required inputs | Release candidate artifact, documented acceptance criteria, validation results |
| Decision criteria | Does the output meet the acceptance criteria agreed in Stage 6? Are edge cases handled to the Sponsor's satisfaction? |
| Approval authority | Business Sponsor provides written acceptance; Data Lead countersigns |
| Expected outputs | Signed acceptance record, any documented exceptions or deferred items |
| Escalation path | If the Business Sponsor does not respond within five business days of receiving the release candidate, the Data Lead escalates to the Sponsor's manager |
| Metrics | Acceptance rate on first submission, average acceptance cycle time, number of exceptions carried post-acceptance |

---

### Stage 9: Release and Adoption

| Field | Detail |
|---|---|
| Owner | Data Lead |
| Required inputs | Signed acceptance record, communication plan, training or documentation artifacts |
| Decision criteria | Is the release window appropriate? Have impacted users been notified? Is rollback possible if a defect is found post-release? |
| Approval authority | Data Lead approves release; Business Sponsor approves the communication plan |
| Expected outputs | Released product, release notice distributed, adoption tracking baseline established |
| Escalation path | Post-release defects that affect business decisions are escalated immediately to the Data Lead and Business Sponsor; a severity-one defect triggers a same-day response |
| Metrics | Time from acceptance to release, adoption rate at 30 and 90 days, support tickets opened in the first 30 days |

---

### Stage 10: Benefits and Usage Review

| Field | Detail |
|---|---|
| Owner | Data Lead, Business Sponsor (joint) |
| Required inputs | Adoption metrics, stated benefits from the intake record, usage data at 90 days |
| Decision criteria | Is usage meeting expectations? Are the originally stated benefits being realized? Does the asset require enhancement, maintenance, or deprecation? |
| Approval authority | Product Owner is informed of benefits summary; Data Lead and Business Sponsor agree on next actions |
| Expected outputs | Benefits review record, one of three dispositions: sustained, enhanced, or deprecated |
| Escalation path | If benefits are materially below expectations and the cause is unclear, the Data Lead convenes a root-cause review within 30 days |
| Metrics | Benefits realization rate (quantified outcomes against intake estimates), retention rate of analytical assets at one year, deprecation rate |

---

## Decision Rights: RACI

R = Responsible (does the work), A = Accountable (final authority), C = Consulted, I = Informed

| Decision | Product Owner | Data Lead | Engineering Lead | Business Sponsor |
|---|---|---|---|---|
| Business priority (which initiatives are most important) | A | C | I | R |
| Data definition (what a metric or entity means) | I | A | C | R |
| Architecture (how data is modeled, stored, and served) | I | C | A | I |
| Release readiness (whether an artifact is safe to release) | I | A | R | C |
| Benefits validation (whether stated outcomes were achieved) | A | R | I | R |

---

## Escalation Path

| Trigger | First escalation | Second escalation | Resolution target |
|---|---|---|---|
| Priority dispute between sponsor and Data Lead | Product Owner arbitrates | Business Sponsor's leadership if unresolved | 3 business days |
| Resource conflict between two committed initiatives | Data Lead proposes; Product Owner decides | Business Sponsors informed of impact | 2 business days |
| Scope expansion after delivery plan is signed | Product Owner approves or defers added scope | Not applicable if deferred | 1 business day |
| Quality gate failure after two remediation cycles | Data Lead and Engineering Lead joint review | Product Owner decides whether to release with known exceptions | Per SLA |
| Benefits significantly below expectations at 90-day review | Data Lead convenes root-cause review | Product Owner decides on deprecation or investment | 30 days |
| Data definition conflict between teams | Data Lead arbitrates using the governed glossary | Product Owner resolves if glossary is silent | 5 business days |
