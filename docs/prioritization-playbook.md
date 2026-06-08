# Prioritization Playbook

Prioritization is a structured conversation, not an algorithm. This playbook defines the criteria, the scoring model, and the process for resolving conflicts between urgency and strategy. The scoring model produces a number to anchor discussion and expose trade-offs -- it is a decision-support aid, not a formula that makes the decision.

---

## Prioritization Criteria

Eight criteria are evaluated for every initiative. Each is defined below with guidance on what constitutes high, medium, and low signal.

### 1. Strategic Alignment

How directly does this initiative advance an active strategic objective? High alignment means there is a named objective the initiative contributes to, a business owner who can state the connection, and measurable progress that would be recognized at the leadership level. Low alignment means the work is useful but not tied to any stated priority.

### 2. Business Value

What decision-making, revenue, cost, or risk outcome does this initiative enable? High business value means a specific outcome can be stated: a decision that cannot be made today will be enabled, a manual process will be eliminated, a revenue signal will be made visible. Low business value means the output is informational but does not change how decisions are made.

### 3. Operational and Regulatory Risk

What happens if this initiative is not completed? High operational risk means a current process is breaking, a report is incorrect, or regulatory compliance is in question. Low risk means the absence of this work does not create an immediate problem.

### 4. User Reach

How many users or stakeholders does the output directly serve? A high-reach initiative serves a broad audience across multiple teams or functions. A low-reach initiative serves a single power user or a narrow workflow. This criterion should be weighed alongside quality: a deeply used narrow tool may outrank a lightly used broad one.

### 5. Delivery Effort

How much analyst time and engineering complexity does this initiative require? Effort is a cost, so high effort reduces the priority score. This criterion accounts for discovery, build, quality validation, documentation, and adoption support -- not just the technical development.

### 6. Data Readiness

Is the data required to build this initiative accessible, trustworthy, and well-documented today? High readiness means a source system is identified, access is confirmed, and the relevant fields are understood. Low readiness means the data is siloed, unvetted, or requires significant upstream remediation before analytical work can begin.

### 7. Dependency Complexity

How many cross-team dependencies, upstream data changes, or parallel workstreams does this initiative depend on? High complexity increases delivery risk regardless of team effort. Low complexity means the initiative can be started and completed with resources the data team controls.

### 8. Time Sensitivity

Is there a hard deadline -- a regulatory filing, a board cycle, a product launch -- that makes this initiative less valuable if delivered late? High time sensitivity means a specific date exists and the window closes. Low time sensitivity means the value of the initiative does not decay with delay.

---

## Scoring Model

Priority Score = Strategic Value + Operational Risk Reduction + User Impact + Compliance Importance - Delivery Complexity - Dependency Risk

This is a decision-support aid. The scores are not independently verifiable, and the weights are not scientifically calibrated. The purpose is to make trade-offs visible and to give teams a shared language for discussing why one initiative ranks above another.

### Scoring Rubric

Each criterion is scored on a three-point scale: 1 (low), 2 (medium), 3 (high).

| Criterion | Direction | Low (1) | Medium (2) | High (3) |
|---|---|---|---|---|
| Strategic alignment | + | No named objective connection | Loosely connected to an objective | Directly advances a named, active strategic objective |
| Business value | + | Informational only | Enables a decision or removes manual work for one team | Enables a decision or removes risk at a cross-functional level |
| Operational / regulatory risk | + | No current risk if deferred | Risk exists but is contained | Deferral creates compliance exposure or operational failure |
| User reach | + | Single analyst or small workflow | Multiple teams or a function | Cross-functional or executive audience |
| Delivery effort | - | Under two weeks of analyst time | Two to six weeks | More than six weeks or requires external dependency resolution |
| Data readiness | + | Data access and quality confirmed | Partial access, some field-level uncertainty | Data must be sourced, negotiated, or remediated before build |
| Dependency complexity | - | No cross-team dependencies | One or two known dependencies | Three or more dependencies, or a dependency on an in-flight change |
| Time sensitivity | + | No deadline | Soft deadline or leadership preference | Hard deadline with value decay if missed |

### Applying the Formula

Score the first four criteria as positive contributors and the last two (Delivery Effort and Dependency Complexity) as negative contributors. Data Readiness is scored in reverse: a high readiness score (3) means data is ready, which contributes positively, so it acts as a positive contributor. Time Sensitivity is a positive contributor.

Practical scoring:

Priority Score = (Strategic Alignment) + (Business Value) + (Operational Risk) + (User Reach) + (Data Readiness) + (Time Sensitivity) - (Delivery Effort) - (Dependency Complexity)

A score above 12 typically indicates a strong candidate for the committed backlog. A score of 8 to 12 warrants discussion. Below 8 is a candidate for deferral unless a time sensitivity or compliance dimension overrides.

---

## Capacity Trade-offs

Capacity is the binding constraint. A high-scoring initiative still cannot be committed if no analyst has the capacity or skill to execute it in the planning window.

Trade-off considerations:

- A single large initiative (over six weeks of effort) should not consume more than 60 percent of team capacity in a planning cycle. If it does, a parallel capacity review is required before commitment.
- Quick-win initiatives (under two weeks) may be committed opportunistically to maintain momentum and stakeholder trust even if their scores are moderate.
- Maintenance and support work consumes capacity and must be included in the capacity accounting before new initiatives are committed.
- Planned initiatives should have 15 percent capacity buffer per analyst per planning cycle for unplanned requests and context-switch overhead.

---

## Risk and Compliance Weighting

Regulatory and compliance items are treated as a floor, not a score input. If an initiative carries a compliance obligation with a hard deadline, it is committed regardless of its priority score. The score is still calculated for sequencing and transparency, but it does not determine commitment.

The threshold for treating something as a compliance obligation is: a specific regulatory requirement exists, there is a named deadline, and failure to meet it creates legal or audit exposure. Internal policy requests are not compliance obligations by this definition.

---

## Resolving Urgent-versus-Strategic Conflicts

Urgent work and strategic work compete for the same analysts. The process for resolving this conflict is:

1. The Data Lead identifies the conflict explicitly -- naming which committed strategic initiative would be delayed if the urgent request is inserted.
2. The Business Sponsor for the urgent request and the Business Sponsor for the strategic initiative are both informed of the trade-off.
3. The Product Owner makes the call. The decision is logged in the decision log (see [templates/decision-log.md](../templates/decision-log.md)).
4. If the decision displaces a committed initiative by more than two weeks, the affected Business Sponsor receives a written update within one business day.

The pattern to avoid: inserting urgent work silently, without documenting what it displaces, and without notifying the stakeholders who are now waiting longer. Visible trade-offs build more trust than invisible ones, even when the decision is not what every stakeholder wanted.
