# Team Structure and Cadence

This document defines team roles, operating rhythms, one-on-one structure, delivery review format, and the analyst development framework. The competency ladder is presented as a reusable framework; it is not claimed to be the exact career structure used at any specific employer.

---

## Roles and Accountabilities

### Product Owner

Sets the demand-side direction for the analytics function. Owns the business priority decision. Represents the analytical portfolio to executive leadership. Resolves escalations that cross sponsor boundaries. Does not own technical architecture or data definitions.

### Data Lead

Runs the analytics function day to day. Owns demand intake, prioritization, capacity, and delivery governance. Accountable for data definitions and the governed glossary. The escalation point for quality gate failures and business acceptance disputes. Develops the analyst team through one-on-ones, structured feedback, and stretch assignments.

### Engineering Lead

Owns the technical architecture of data systems. Reviews and approves architecture decisions during build. The escalation point for effort disagreements and technical dependency resolution. Partners with the Data Lead on build-and-validation quality gates. Does not own business priority or data definitions.

### Business Sponsor

Represents a business function in the demand process. Submits intake requests. Provides acceptance criteria. Signs off on business acceptance. Participates in benefits reviews. Does not have unilateral authority to change the sequencing of committed work.

### Analyst (all levels)

Owns the build-and-validation stage for assigned initiatives. Responsible for data quality validation, peer review participation, and producing documentation sufficient for a new analyst to understand the output. Contributes to demand intake by providing data readiness assessments.

---

## Operating Cadence

| Ritual | Frequency | Purpose | Owner | Standing attendees |
|---|---|---|---|---|
| Delivery review | Weekly | Review initiative status, surface blockers, update the portfolio register | Data Lead | All analysts, Engineering Lead |
| Stakeholder update | Biweekly | Share portfolio status with business sponsors, communicate risks and changes | Data Lead | Business Sponsors, Product Owner |
| Portfolio review | Monthly | Assess the full committed and planned backlog against capacity; adjust prioritization if needed | Data Lead | Product Owner, Engineering Lead |
| Quarterly planning | Quarterly | Reset the prioritization stack for the coming quarter; align on strategic initiatives and capacity | Product Owner | Data Lead, Engineering Lead, Business Sponsors |
| One-on-ones | Weekly | Analyst development, workload review, feedback exchange, career conversation | Data Lead | Individual analyst |
| Retrospective | End of each initiative | Capture lessons learned on delivery, quality, and stakeholder management | Data Lead | Assigned analyst, Business Sponsor (optional) |

---

## Weekly Delivery Review Format

Duration: 30 minutes.

| Segment | Time | Content |
|---|---|---|
| Portfolio pulse | 5 min | Red / yellow / green status for each committed initiative; one sentence on any change from last week |
| Blockers | 10 min | Any blocker that cannot be resolved by the assigned analyst alone; who owns the resolution and by when |
| Quality and acceptance | 5 min | Any initiative in build-and-validation or business acceptance; key decisions pending |
| Upcoming milestones | 5 min | Milestones due in the next 7 days; any risk to those milestones |
| Open items | 5 min | Anything else: new intake submissions, team availability changes, upcoming dependencies |

Written status update distributed to stakeholders within 24 hours using the executive status report template (see [templates/executive-status-report.md](../templates/executive-status-report.md)).

---

## One-on-One Structure

One-on-ones are for the analyst, not for status reporting. Status belongs in the delivery review. The one-on-one should focus on the analyst's development, their experience of the work, and anything they want to raise that does not fit in a group setting.

Suggested 30-minute structure:

| Segment | Time | Focus |
|---|---|---|
| Their agenda first | 10 min | What does the analyst want to discuss? This is their time to raise anything |
| Work experience check-in | 5 min | Is the current initiative engaging? Are they blocked on anything they haven't surfaced? |
| Development conversation | 10 min | Progress against competency goals; specific feedback on recent work; next stretch opportunity |
| Forward look | 5 min | Upcoming assignments, capacity changes, or team developments the analyst should know |

Notes are kept by the analyst. The Data Lead maintains a brief summary for continuity across conversations.

---

## Stakeholder Communication Rhythm

Stakeholders receive proactive communication at three frequencies:

- **Weekly:** A written delivery summary (distributed after the weekly delivery review) that covers portfolio status, any changes to committed timelines, and one-item spotlight on work in flight. Audience: all Business Sponsors.
- **Biweekly:** A live stakeholder review where sponsors can ask questions, raise concerns, and hear about upcoming prioritization decisions. Audience: active Business Sponsors.
- **Monthly:** A portfolio and metrics summary covering delivery performance, quality gate outcomes, and adoption data for recently released work. Audience: Product Owner and Business Sponsors; may be shared with executive leadership at the Product Owner's discretion.

The rule is to communicate changes before stakeholders ask about them. A sponsor learning about a delay for the first time in a meeting is a failure of the communication rhythm.

---

## Analyst Development: Competency Framework

The following competency dimensions apply across all analyst levels. This is a reusable framework, not the exact career structure of any specific organization.

### Competency Dimensions

**Technical depth:** Proficiency in SQL, data modeling, and the analytical toolchain. Ability to write production-quality queries, understand grain and aggregation risks, and validate results against source data.

**Business understanding:** Ability to translate a business question into an analytical approach. Understanding of how the output will be used and by whom. Comfort asking clarifying questions when the request is ambiguous.

**Communication:** Written and verbal clarity. Ability to explain analytical findings to non-technical audiences without losing accuracy. Quality of documentation produced.

**Data quality ownership:** Rigor in validation, edge-case handling, and result verification. Comfort raising data issues rather than routing around them. Track record on quality gate outcomes.

**Product thinking:** Ability to see beyond the stated request to the underlying need. Consideration of usability, adoption, and what would make the output genuinely useful versus technically correct.

**Delivery reliability:** Consistency in hitting milestones, surfacing blockers early, and estimating effort accurately over time.

**Stakeholder management:** Ability to manage expectations, communicate proactively, and maintain productive relationships with business sponsors across the delivery lifecycle.

**Leadership readiness:** Mentoring junior analysts, contributing to team standards, representing the team in cross-functional settings, and demonstrating judgment in ambiguous situations.

---

### Competency Ladder

| Level | Technical depth | Business understanding | Communication | Data quality | Product thinking | Delivery reliability | Stakeholder management | Leadership readiness |
|---|---|---|---|---|---|---|---|---|
| Analyst | Executes SQL and builds analyses from defined specs. Needs review on complex queries. | Understands the stated request. Needs coaching to surface the underlying question. | Produces clear written summaries with guidance. Presents findings in team settings. | Follows validation checklists. Escalates issues identified. | Executes what is specified. Beginning to ask "why" questions. | Meets milestones with active oversight. Escalates blockers within the same day. | Responsive to stakeholders. Communication managed through the Data Lead. | Not yet expected. Actively developing foundational skills. |
| Senior Analyst | Independently designs and validates complex analytical work. Reviews peers' SQL for grain and logic errors. | Translates ambiguous requests into analytical approaches. Identifies scope creep and gaps in acceptance criteria. | Independently documents work to production standard. Presents to business sponsors with minimal preparation. | Defines and runs validation independently. Identifies quality risks during scoping, not just during build. | Recommends scope or design changes that improve usability. Understands the consumption context of their work. | Manages milestones with minimal oversight. Accurately estimates effort across a range of initiative types. | Owns stakeholder relationships for assigned initiatives. Manages expectations without escalating to the Data Lead for routine issues. | Mentors analysts on specific technical or process skills. Contributes to team standards documentation. |
| Lead Analyst | Sets technical standards for the team. Designs data models and architecture patterns that other analysts follow. | Owns relationships with Business Sponsors independently. Frames and scopes new work before intake. | Writes executive-facing summaries and communicates risk and trade-offs clearly to senior stakeholders. | Owns quality gate design for the team. Identifies systemic quality issues and proposes structural remediation. | Shapes initiative scope with a view toward long-term portfolio coherence and adoption, not just immediate output. | Forecasts capacity and risk across a portfolio of work, not just individual assignments. | Manages multiple stakeholder relationships in parallel. Navigates conflicting priorities between sponsors without escalating to the Data Lead. | Leads retrospectives. Onboards new analysts. Represents the team in cross-functional settings. |
| Product / Domain Lead | Owns the data and analytical architecture for a domain or product area. Sets direction beyond individual initiatives. | Owns the analytical roadmap for a domain. Partners with product and business leadership to shape the demand pipeline. | Presents to executive audiences independently. Writes the portfolio-level narrative. | Accountable for data quality outcomes in their domain. Defines quality standards and monitors them over time. | Owns the user experience and adoption outcomes for their domain, not just delivery. | Forecasts and manages capacity across a team or domain with a quarter-level horizon. | A named peer for senior business leaders. Drives the stakeholder relationships that shape what gets built. | Develops Lead Analysts. Recruits. Defines team structure and role expectations. Contributes to organization-level standards. |

---

## Using This Framework

Competency conversations should happen in one-on-ones, not at performance review time for the first time. The Data Lead and analyst should agree on which two or three dimensions are the current development focus, and what specific work or behavior would demonstrate progress in each. The ladder describes observable behaviors, not years-of-service gates.

Promotion decisions are made by the Data Lead in consultation with the Product Owner. The decision should be grounded in sustained demonstration of the target-level behaviors, not a single strong project.
