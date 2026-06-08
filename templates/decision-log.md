# Decision Log Template

The decision log captures significant decisions made during the delivery lifecycle. It is not a meeting log. It records decisions that have consequences: they change scope, override a stakeholder preference, accept a known risk, defer committed work, or establish a precedent for future decisions.

Log decisions at the time they are made, not retrospectively.

---

## Template

**Decision ID:** (Sequential: D-001, D-002, ...)

**Date:**

**Initiative or context:** (Which initiative does this apply to? If it is a team-level or process decision, write "Team-level.")

**Decision made:**

**Rationale:** (Why was this decision made? What options were considered and why were they not chosen? What constraints drove the outcome?)

**Made by:** (Who has the authority for this decision per the RACI? Who else was consulted?)

**Alternatives considered:**

**Trade-offs accepted:** (What is the downside of this decision? What risk or cost is being accepted?)

**Impact on stakeholders:** (Who is affected by this decision? Have they been informed?)

**Review date or trigger:** (When should this decision be revisited? Specify a date or an event that would warrant re-evaluation.)

---

## Example (Filled)

**Decision ID:** D-004

**Date:** 2026-06-08

**Initiative or context:** Churn Signal Dashboard

**Decision made:** The initial release will use the prior payment schema (pre-migration) for the payment risk tier signal. The post-migration schema will be integrated in a follow-on release after Finance Engineering confirms the new schema structure, targeted for July 2026.

**Rationale:** The August 10 board presentation is a hard deadline with no flexibility. Waiting for Finance Engineering's schema migration to complete before beginning the payments data model would compress the build window to fewer than five working weeks, making the deadline unachievable. Using the prior schema preserves the deadline while accepting a short-term technical debt. The payment risk tier field exists in both schemas with the same business meaning; the structural change affects audit fields only.

**Made by:** Nicholas Hidalgo (Data Lead, accountable for release readiness). Consulted: Joanna Webb (Business Sponsor), Finance Engineering lead (confirmed field equivalence).

**Alternatives considered:**
- Delay the dashboard until after migration: Rejected. Misses the August 10 board date and the business value that drove the initiative.
- Build without the payments signal: Rejected. The payments signal is the core differentiator of this dashboard over existing reports. Removing it reduces the value below the threshold that justified building it.

**Trade-offs accepted:** Technical debt. The payments data model will require a refactor in July. The initial release carries a known dependency on a deprecated schema path. This risk is documented and owned by the Data Lead.

**Impact on stakeholders:** Joanna Webb is informed and accepts the trade-off. The CSM team will receive a dashboard with accurate payment signals using the prior schema; they will not notice a difference in the output.

**Review date or trigger:** July 15, 2026, or when Finance Engineering confirms the new schema is stable in production -- whichever comes first.

---

## Log Index

| ID | Date | Context | Decision summary | Made by |
|---|---|---|---|---|
| D-001 | | | | |
| D-002 | | | | |
| D-003 | | | | |
| D-004 | 2026-06-08 | Churn Signal Dashboard | Use prior payment schema for initial release | Data Lead |
