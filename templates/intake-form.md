# Intake Form Template

Use this form to submit a new analytical request to the data team. Complete all required fields before submitting. Incomplete submissions will be returned for clarification before intake review begins.

Submit to the Data Lead via the team's agreed intake channel. A confirmation of receipt will be provided within two business days.

---

## Form

**Submission date:**

**Business sponsor (name and role):**

**Initiative title:** (A short descriptive name, not an acronym)

**Problem statement:** (What decision cannot be made today, what process is broken, or what risk is not visible? Be specific about the gap, not just the desired output.)

**Proposed output:** (What does the finished product look like? A dashboard, a data model, a report, an alerting mechanism, a data contract? Who consumes it?)

**Primary business objective:** (Which active strategic objective or operational need does this serve?)

**Success criteria:** (How will you know this initiative succeeded? State at least one measurable or observable criterion. "People find it useful" is not a success criterion.)

**Intended users:** (Name the teams, roles, or individuals who will use the output. Estimate the number of regular users if known.)

**Source data:** (What systems, tables, or files contain the data needed to build this? Who owns those systems? Has access been confirmed?)

**Known dependencies:** (List upstream data changes, system migrations, or parallel workstreams this initiative depends on.)

**Regulatory or compliance context:** (Is there a regulatory filing, audit, or legal requirement that creates a hard deadline? If yes, state the deadline and the obligation.)

**Desired timeline:** (When do you need this? Distinguish between "nice to have by" and "required by with hard consequences.")

**Constraints:** (Anything the team should know: tool restrictions, data classification requirements, publishing restrictions, audience sensitivities.)

**Attachments or references:** (Links to related documentation, prior analyses, or specifications.)

---

## Example (Filled)

**Submission date:** 2026-06-01

**Business sponsor:** Joanna Webb, VP of Revenue Operations

**Initiative title:** Churn signal dashboard

**Problem statement:** The revenue operations team is identifying churned accounts three to four weeks after the first missed payment, when the recovery window is largely closed. No current report surfaces payment behavior alongside engagement signals before a missed payment occurs.

**Proposed output:** A Power BI dashboard showing payment status, product engagement, and support case volume by account for the current active book of business. Updated daily. Consumed by the three customer success managers and the VP of Revenue Operations.

**Primary business objective:** Reduce involuntary churn by enabling earlier intervention.

**Success criteria:** Customer success managers are logging outreach activity attributed to dashboard signals within 60 days of release. Median time from first payment signal to CSM outreach drops by at least one week, measured at 90-day review.

**Intended users:** Three customer success managers and the VP of Revenue Operations. Daily active use expected for the CSM team.

**Source data:** Billing events in the payments database (Stripe webhook logs, owned by Finance Engineering, access TBD). Product engagement events in the data warehouse (confirmed access). Salesforce support cases (confirmed access via existing CRM connector).

**Known dependencies:** Finance Engineering is migrating the Stripe webhook logging schema in July. This initiative cannot finalize the payments data model until that migration is complete.

**Regulatory or compliance context:** None.

**Desired timeline:** Draft in Power BI by July 15. Hard requirement: the VP of Revenue Operations presents to the board on August 10 and wants to reference this capability. The August 10 date is the hard deadline.

**Constraints:** Output must not contain raw payment amounts visible to the CSM team -- only risk tier and payment status signals are permitted per the data classification policy.

**Attachments:** Slack thread with prior ad-hoc analysis, linked in the intake channel submission.
