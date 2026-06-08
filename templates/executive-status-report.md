# Executive Status Report Template

Distributed after each weekly delivery review. Audience: Business Sponsors and Product Owner. Written to be scannable in two minutes. One page or less. No technical jargon.

---

## Template

**Report date:**
**Prepared by:**
**Reporting period:**

---

### Portfolio Summary

| Status | Count |
|---|---|
| On track | |
| At risk | |
| Blocked | |
| Completed this period | |

---

### Initiative Status

| Initiative | Stage | Status | Owner | Note |
|---|---|---|---|---|
| | | | | |

Status key: Green = on track, Yellow = at risk with mitigation in place, Red = blocked or milestone missed.

---

### Decisions Needed

List any decisions that require Business Sponsor or Product Owner input before the next reporting period. For each, state the question, the options, and the deadline for the decision.

1.
2.

---

### Completed This Period

List initiatives or milestones that reached acceptance or release in this reporting period. Include a one-sentence summary of what was delivered and what business need it addresses.

- 

---

### Upcoming Milestones (Next 14 Days)

| Initiative | Milestone | Target date | Risk |
|---|---|---|---|
| | | | |

---

### Open Risks

| Risk | Likelihood | Impact | Mitigation or owner |
|---|---|---|---|
| | | | |

---

## Example (Filled)

**Report date:** 2026-06-08
**Prepared by:** Nicholas Hidalgo, Data Lead
**Reporting period:** June 2 to June 8, 2026

---

### Portfolio Summary

| Status | Count |
|---|---|
| On track | 3 |
| At risk | 1 |
| Blocked | 0 |
| Completed this period | 1 |

---

### Initiative Status

| Initiative | Stage | Status | Owner | Note |
|---|---|---|---|---|
| Churn Signal Dashboard | Build and Validation | Yellow | A. Ramos | Payment schema migration dependency creates a 10-day risk to the August 10 deadline. Mitigation: using prior schema version for initial build; swap pending migration confirmation from Finance Engineering by June 15. |
| Revenue Attribution Model | Delivery Planning | Green | K. Park | Delivery plan signed. Build begins June 10. |
| Capacity Analytics | Benefits and Usage Review | Green | N. Hidalgo | 90-day review scheduled June 20. Early adoption data is positive. |
| Seller Performance Report | Released | Green | A. Ramos | Released June 6. Acceptance signed by Marcus T., Director of Sales. |

---

### Decisions Needed

1. **Churn Signal Dashboard -- payment field access:** Does Finance approve read access to payment risk tier for the CSM-facing view? Needed by June 15 to avoid scope reduction. Decision owner: Joanna Webb (VP Revenue Operations) and Finance Engineering lead.

---

### Completed This Period

- Seller Performance Report: Released to the Sales organization on June 6. Provides weekly seller activity and pipeline contribution metrics. Signed by Marcus T. The report closes the gap identified in the Q1 OKR review.

---

### Upcoming Milestones (Next 14 Days)

| Initiative | Milestone | Target date | Risk |
|---|---|---|---|
| Churn Signal Dashboard | First draft in Power BI | June 15 | Medium: depends on Finance Engineering schema decision |
| Revenue Attribution Model | Delivery plan signed | June 10 | Low |
| Capacity Analytics | 90-day benefits review | June 20 | Low |

---

### Open Risks

| Risk | Likelihood | Impact | Mitigation or owner |
|---|---|---|---|
| Finance Engineering schema migration slips past July | Medium | High: Churn Dashboard August deadline at risk | Joanna Webb escalating to Finance VP by June 15 if not resolved |
| Analyst leave overlap in last week of June | Low | Medium: two initiatives in build phase simultaneously | Data Lead covering key reviews; no change to timelines yet |
