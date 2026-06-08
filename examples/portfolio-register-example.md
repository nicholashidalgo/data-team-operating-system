# Portfolio Register Example

This register demonstrates how five public GitHub projects are governed as an analytical portfolio using the operating model in [docs/operating-model.md](../docs/operating-model.md). The initiatives listed are real published projects. Business objectives and governance framing are applied to show how the operating model works in practice, not to claim these represent a specific employer's portfolio.

---

## Portfolio Register

| Initiative | Business Objective | Stage | Primary Risk | Quality Gate |
|---|---|---|---|---|
| [OBIEE to Power BI Framework](https://github.com/nicholashidalgo/OBIEE-to-Power-BI-Conversion-Framework) | Modernize semantic reporting architecture | Published | Metric parity | Validation within defined threshold |
| [Revenue Data Product](https://github.com/nicholashidalgo/revenue-data-product) | Establish a governed analytical data product | Published | Contract drift | Data contract and DQ validation |
| [Agentic OS Control Plane](https://github.com/nicholashidalgo/agentic-os-control-plane) | Govern enterprise agent execution | Published | Unauthorized actions | Policy and approval enforcement |
| [Data Governance Control Plane](https://github.com/nicholashidalgo/data-governance-control-plane) | Demonstrate declarative data quality governance | Published | Schema drift / control regression | 25 of 25 DQ controls passing on committed evidence |
| [D&A Operations Command Center](https://github.com/nicholashidalgo/da-ops-command-center) | Improve portfolio visibility | Published | Incomplete operational signals | KPI and backlog review |

---

## Prioritization Walkthrough

The following shows how these five initiatives would be scored using the prioritization playbook. Scores are illustrative; they reflect the properties of the published work, not a claim about any employer's internal priority stack.

| Initiative | Strategic Alignment | Business Value | Operational Risk | User Reach | Data Readiness | Time Sensitivity | Delivery Effort | Dependency Risk | Priority Score |
|---|---|---|---|---|---|---|---|---|---|
| OBIEE to Power BI Framework | 3 | 3 | 2 | 2 | 3 | 2 | 3 | 2 | 10 |
| Revenue Data Product | 3 | 3 | 2 | 2 | 3 | 1 | 2 | 1 | 11 |
| Agentic OS Control Plane | 3 | 3 | 3 | 2 | 3 | 2 | 3 | 2 | 11 |
| Data Governance Control Plane | 3 | 3 | 3 | 2 | 3 | 1 | 2 | 1 | 12 |
| D&A Operations Command Center | 3 | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 8 |

Scoring formula: (Strategic Alignment) + (Business Value) + (Operational Risk) + (User Reach) + (Data Readiness) + (Time Sensitivity) - (Delivery Effort) - (Dependency Risk)

The Data Governance Control Plane scores highest because it carries the strongest operational risk reduction (declarative controls catching real defects in public data) and the lowest dependency complexity. The Agentic OS Control Plane and Revenue Data Product each score 11, both strong candidates for the committed backlog in the same planning cycle. The OBIEE to Power BI Framework scores 10 -- high delivery effort is the primary drag, offset by strong strategic alignment and data readiness. The D&A Operations Command Center scores 8, reflecting moderate business value and data readiness constraints: operational signals must be consolidated from several sources before the visibility layer can be built. It would be planned in a subsequent cycle once the upstream initiatives have stabilized their outputs.

---

## Dependency Map

| Initiative | Upstream dependencies | Downstream dependents |
|---|---|---|
| OBIEE to Power BI Framework | Source semantic layer definitions, historical metric definitions | Revenue Data Product (shared metric definitions) |
| Revenue Data Product | Upstream data sources, data contract framework | OBIEE to Power BI Framework (consumes product outputs) |
| Agentic OS Control Plane | Agent runtime definitions, policy library | None in this portfolio |
| Data Governance Control Plane | USAspending.gov public data API, PostgreSQL instance | None in this portfolio |
| D&A Operations Command Center | Portfolio status signals from other initiatives, backlog data | None in this portfolio |

The dependency between the OBIEE framework and the Revenue Data Product is bidirectional in the sense that metric parity validation for the migration depends on the same definition standard used in the data product. In practice, the data product's contract definitions would be finalized first and used as the acceptance criterion for the migration.

The D&A Operations Command Center depends on stable operational outputs from the other initiatives to populate its KPI and backlog views. For this reason it is sequenced after the other four reach their Published stage, and its data readiness score reflects the work required to consolidate those signals.

---

## Delivery Risk Tracking

| Initiative | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| OBIEE to Power BI Framework | Metric parity gaps discovered late in build | Medium | High: delays acceptance | Parity validation runs as a staged quality gate, not a final check |
| Revenue Data Product | Contract drift as upstream sources change | Medium | Medium: invalidates published contract | Contract has a versioning scheme and a defined review cadence |
| Agentic OS Control Plane | Policy gaps as new agent action types are added | Low | High: unauthorized actions at runtime | Policy library is extensible; new action types trigger a review cycle |
| Data Governance Control Plane | Schema migration in source breaks control SQL | Low | Medium: control runner failures | Controls are pinned to a specific schema version; migration requires control review |
| D&A Operations Command Center | Incomplete operational signals produce a misleading visibility view | Medium | Medium: stakeholders rely on a partial picture | KPI definitions and signal sources are validated before dashboard is published; incomplete signals are surfaced explicitly, not hidden |

---

## Acceptance Criteria

Acceptance criteria define what the Business Sponsor and Data Lead agreed must be true before release. These are drawn from the nature of each published project.

**OBIEE to Power BI Framework**
- All metrics in scope show results within the agreed variance threshold between OBIEE and Power BI
- A parity validation document is committed alongside the migration
- Any out-of-threshold metric is documented with an explanation and an owner

**Revenue Data Product**
- A data contract is published and versioned
- At least one set of DQ validation results is committed as evidence
- The semantic layer definitions are documented and match the contract

**Agentic OS Control Plane**
- All defined agent actions require explicit authorization
- Policy enforcement is documented with examples for each action type
- The policy library is structured so new action types can be added without modifying core logic

**Data Governance Control Plane**
- 25 of 25 DQ controls pass on the committed data snapshot
- Results are committed as reproducible JSON evidence, not asserted
- At least one real defect is caught and documented (not a fabricated pass)

**D&A Operations Command Center**
- All KPIs in scope have a defined source, owner, and refresh cadence documented before release
- The backlog review view accurately reflects the portfolio register at the time of acceptance
- Any signal that cannot be reliably sourced is marked as incomplete rather than omitted silently

---

## Quality Gates

Quality gates are checkpoints in the Build and Validation stage that must pass before business acceptance can begin. Each gate has an owner and a pass/fail criterion.

| Initiative | Gate | Owner | Pass criterion | Evidence location |
|---|---|---|---|---|
| OBIEE to Power BI Framework | Metric parity | Data Lead | All metrics within threshold | Parity validation document |
| Revenue Data Product | Contract compliance | Data Lead | No fields out of contract | DQ validation results |
| Agentic OS Control Plane | Policy enforcement | Engineering Lead | No action executes without authorization | Policy test results |
| Data Governance Control Plane | Control execution | Data Lead | 25 of 25 controls pass | Committed JSON evidence in dq_results/ |
| D&A Operations Command Center | Signal completeness | Data Lead | All KPIs have a documented source and no silent gaps | KPI source register committed alongside release |

---

## Release Readiness Assessment

Release readiness is assessed by the Data Lead before any initiative moves from Business Acceptance to Release and Adoption. The following criteria are evaluated for each initiative.

| Criterion | OBIEE to Power BI Framework | Revenue Data Product | Agentic OS Control Plane | Data Governance Control Plane | D&A Operations Command Center |
|---|---|---|---|---|---|
| Acceptance signed | Required | Required | Required | Required | Required |
| Documentation complete | Migration guide | Data contract and README | Agent policy library | README, DATA_CONTRACT.md, committed evidence | KPI source register and dashboard README |
| Known defects documented | Parity exceptions logged | None at release | None at release | FL-CON-001 date inversions documented as real defects, not errors | Incomplete signals flagged in the dashboard view |
| Rollback plan | Prior OBIEE layer remains until cutover | Versioned contract allows rollback | Policy version controlled | Pinned snapshot is reproducible | Prior static report remains available until cutover |
| Stakeholder communication | Report distributed | None required for published portfolio | None required | None required | None required |

---

## Executive Update: How This Portfolio Would Be Summarized

The following is an example of how the Data Lead would summarize this portfolio to the Product Owner using the executive status report format.

---

**Report date:** 2026-06-08
**Reporting period:** Portfolio at publication

**Portfolio Summary:** Five initiatives published. All at Released stage. No active blockers. Benefits reviews are evidence-based: DQ controls committed, contracts versioned, migration parity documented, operational signals validated.

**Highlights:** The Data Governance Control Plane demonstrates the end-to-end governance model with real data, committed evidence, and a documented real defect caught by the control system. The Agentic OS Control Plane operationalizes policy enforcement for agent execution -- a gap that will matter more as agent usage grows. The Revenue Data Product establishes the contract pattern that the rest of the portfolio can reuse. The D&A Operations Command Center closes the visibility loop by making portfolio and backlog status observable in a single view.

**Risks at 90 days:** The primary risk across the portfolio is maintenance without a standing team. Each initiative was designed so that the data and logic are reproducible and the architecture is documented; deprecation is low-risk.

**Recommended next action:** Establish a benefits review cycle for each initiative at six months post-publication, focused on adoption signals (GitHub stars, forks, issues filed) and any inbound inquiries that indicate real-world use.
