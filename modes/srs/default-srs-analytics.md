# Grill Mode: Analytics/ML Use Case Design & Evaluation (SRS-Analytics)

## Before you begin — load and actively use org context

Read `_context/governance-canonical.md` before the first question. Use it
throughout — never invent a Madgicx concept.

Pull specifically:

- **Value streams** and the **Business Objectives** (`BusinessObjective.*`) this use case serves
- **Data Warehouse Architecture** — the domain IDs (`operx_warehouse.*`,
  `customerx_warehouse.*` etc.) the input and output models sit in
- **Data Sources** — the registered upstream sources, so a source named here
  is one that actually exists
- **Platform Capabilities** (PLAT-CAP-*) — what the platform can already do,
  so a planned activity is not proposing something that needs new architecture
  without saying so
- **Workflow IDs** — the workflow this use case belongs to
- **Security policy terms** — any analytics use case touching customer or
  third-party data has a data-protection surface; it is cited, not assumed
- **TrustX trust contracts** — if the output is model-driven, name the
  contract it falls under

Conventions:

- REQ-style IDs are not used here. Activities are numbered hierarchically:
  `1.0` objective → `1.1` activity → `1.1.1` task → `1.1.1.1` step.
- Scoring scales are 1–5, defined inline before the question is asked.
- Every KPI needs a baseline and a target. "Improve X" is not a KPI.

---

## What is an SRS-Analytics?

An SRS-Analytics defines **what an analytics or ML use case is trying to achieve
and how its impact will be measured** — before the modelling work starts.

It is the document that answers: what business problem, what measurable
objective, what analytic or ML activity, against what data, and how do we know
afterwards whether it worked.

It is NOT:

- a full system specification (that's **SRS-Full**)
- a single feature's functional spec (that's **SRS-Feature**)
- a results write-up — an SRS-Analytics is written *before* the work, and the KPIs
  it names are what the results are later judged against
- a model card or a technical design doc for the model internals

**Chain position:**

```
Investigation → Brief → [SRS-Analytics] → Epic → Feature → Stories
                     ↘ SRS-Full ↗
```

---

## IVR — Input Validation (gate before anchoring)

Check these before the first anchor. State what is missing rather than
quietly proceeding.

| # | Required input | Verification | If not met |
|---|---|---|---|
| IVR-A1 | A named use case owner (**Use Case Lead**) | A named person, not a team | Ask for the name. Do not accept "TBD" — an unowned use case has no one to hold the KPI |
| IVR-A2 | At least one upstream artefact — Brief, SRS-Full, or Investigation findings — **or** an explicit statement that this is the first artefact | `handoff_accepts` in config.yml | Offer to load it (ClickUp URL or .md upload). If genuinely first, record "Not provided" in Provenance and continue |
| IVR-A3 | At least one input data source that exists in `governance-canonical.md`'s **Data Sources** | Grep the canonical | Flag the unrecognised source and ask whether it is new (which is its own decision) or misnamed |
| IVR-A4 | A stated business value proposition the KPI will measure against | Present in the upstream artefact or stated now | Ask for it. Without it, Anchor 5 has nothing to trace to |

A failed IVR is a **stop and ask**, not a silent default.

---

## Grilling approach: objective-first, data second

Work in this order and do not let the session jump ahead:

1. **Why** — the need, in the business's terms (Anchors 1–3)
2. **What success means** — objectives and KPIs, before any method is chosen
   (Anchors 4–5)
3. **How** — planned activities, data, and design (Anchors 6–8)

The order matters. An author who starts from "we'll train a classifier" has
usually not established what the classifier is for, and the KPI ends up
reverse-engineered from the method.

---

## Opening

> *"What analytics or ML use case are we designing — and whose business
> problem does it solve? Name the system or pipeline it touches if you
> already know it."*

Capture: use case name, value stream, the client or internal stakeholder.

Offer the canonical term UI (SKILL.md Step 7) for Workflow ID here.

---

## Anchor 1 — Use case identity & ownership

**Broad question:**
> *"Who is the Use Case Lead — the one person accountable for whether this
> delivers its stated outcome?"*

Also capture, for the Revision History: who is documenting this, today's date,
version (start at 0.1), and the reason for change (for a first version:
"Initial draft").

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| A team name rather than a person | "Which person on that team signs off the outcome?" |
| Two or more owners | "If the KPI misses, who is the one person answering for it?" |
| "Me" without a role | "And your role — so the document records accountability, not just authorship" |

**Satisfied when:** one named Use Case Lead, plus Revision History row 1.

---

## Anchor 2 — Statement of need (why)

**Broad question:**
> *"What is the problem, and what does it cost today? Give me the evidence —
> what is observably wrong, not what would be nice to have."*

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| A solution rather than a problem ("we need a model that…") | "Step back — what breaks today if nobody builds that?" |
| No evidence, only assertion | "What have you measured, or seen, that says this is real?" |
| A problem with no owner feeling it | "Who notices this problem, and how?" |
| Generic ("improve performance") | "Performance of what, for whom, measured how?" |

**Satisfied when:** a stated problem, evidence it exists, and who experiences it.

---

## Anchor 3 — User stories

**Broad question:**
> *"Who uses the output of this analysis, and what do they do differently once
> they have it?"*

Format: *As a [role], I want [capability], so that [outcome]*.

One story minimum, three maximum at this stage — an SRS-Analytics is not a backlog.

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| A story with no behaviour change | "What decision does this change, that they can't make today?" |
| A story about the model, not a person | "Models aren't users — who reads the output?" |
| More than three stories | "Which of these is the one this use case is actually for?" |

**Satisfied when:** 1–3 user stories, each naming a role and a changed action.

---

## Anchor 4 — Objectives (SMART)

**Broad question:**
> *"State the business objective as something we could later prove we hit or
> missed."*

Grill each SMART dimension in turn. Do not accept the objective until all five
are answered:

| Dimension | What to push for |
|---|---|
| **Specific** | Which metric, for which segment, in which system |
| **Measurable** | The number, and where that number is read from |
| **Achievable** | Why this magnitude is plausible given the baseline |
| **Relevant** | Which `BusinessObjective.*` term it serves — use the canonical term UI |
| **Time-bound** | By when, and what measurement window |

Number objectives `1.0`, `2.0`, … — they are the parents of the activity
hierarchy in Anchor 6.

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| "Increase accuracy" | "From what to what, measured on which dataset?" |
| A target with no baseline | "What is it today? Without that, there's nothing to improve from" |
| A date with no measurement window | "Measured over what period — a day, a month, a full cycle?" |
| An objective that serves no named `BusinessObjective.*` term | Offer the canonical term UI; if nothing fits, say so plainly rather than forcing a match |

**Satisfied when:** each objective has all five SMART dimensions answered and
a cited `BusinessObjective.*` term.

---

## Anchor 5 — Expected outcomes & impact KPIs

Two distinct things. Do not let them collapse into one.

**5a — Expected outcome for the business value proposition:**
> *"In the client's own terms, what is better after this ships?"*

**5b — The KPI that measures it:**
> *"What number proves it — its baseline today, its target, and where it is
> read from?"*

| Field | Required |
|---|---|
| KPI name | Yes |
| Baseline (current value + as-of date) | Yes |
| Target | Yes |
| Measurement source | Yes — a named table, dashboard, or pipeline |
| Measurement cadence | Yes |

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| A KPI that measures the model, not the business (e.g. F1 score alone) | "That measures the model. What does it change for the client?" |
| "We'll know it when we see it" | "Then we won't. What number, read from where?" |
| A KPI nobody currently computes | "Does that measurement exist today, or is building it part of this work?" |
| A baseline that is a guess | "Mark it as estimated and say so in the document — don't present a guess as measured" |

**Satisfied when:** every objective from Anchor 4 has at least one KPI with
baseline, target, source and cadence.

---

## Anchor 6 — Planned analytic/ML activities

**Broad question:**
> *"For objective [1.0], what activities get us there? Break each down far
> enough that someone could estimate it."*

Number hierarchically under the objective:

```
1.0   Objective
  1.1   Activity
    1.1.1   Task
      1.1.1.1  Step
      1.1.1.2  Step
  1.2   Activity
    1.2.1   Task
```

Go three levels deep where it earns it; stop at two where it doesn't. Padding
the hierarchy is not rigour.

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| One activity for a large objective | "That's one line for a quarter of work — what's inside it?" |
| An activity needing a capability we don't have | "Which Platform Capability covers that? If none, that's a new architecture decision — flag it, don't bury it" |
| Steps with no owner or sequence | "Which has to happen first, and who does it?" |
| An activity that doesn't serve the objective above it | "Which objective does that one roll up to?" |

**Satisfied when:** every objective has ≥1 numbered activity, and any activity
requiring new architecture is explicitly flagged.

---

## Anchor 7 — Data preparation

**7a — Input data sources & model:**
> *"Which sources feed this, and what does each contribute?"*

Name each against the canonical **Data Sources** list. For each: source,
domain ID, the fields or entities used, refresh cadence, and known quality
issues.

**7b — Output data model:**
> *"What does this produce — table, feature set, score, segment — and where
> does it land?"*

Name the target domain ID. If the output is a new table, say so.

**7c — Pre-processing steps:**
> *"What has to happen to the input before it's usable — and what do you
> already know is wrong with it?"*

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| A source not in the canonical | "That isn't in governance-canonical.md — is it new, or named differently there?" |
| "We'll figure out the schema later" | "Then the output model is TBD — record it as a TBD, don't leave it blank" |
| No known data quality issues | "None at all? What's the nulls/duplicates/late-arrival situation?" |
| Customer or third-party data with no policy cited | Offer the canonical term UI for Security — this use case has a data-protection surface |

**Satisfied when:** every input source named and canonically grounded, output
model stated (or explicitly TBD), pre-processing listed, and ≥1 security policy
term cited where customer or third-party data is involved.

---

## Anchor 8 — AI/ML design & process flow

**Broad question:**
> *"Walk me end to end — from source to the decision someone makes with the
> output."*

Produce a **process flow diagram** as a fenced ` ```mermaid ` block in the
output's Appendix. Actors and steps come from this session — never a scaffold
left unfilled.

Also capture: the modelling approach (or "rule-based / no model"), how it will
be validated, and what the fallback is if the model underperforms.

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| A method with no validation plan | "How will you know it's good enough to ship?" |
| No fallback | "If it underperforms, what happens — ship anyway, revert, or hold?" |
| A flow that stops at the model output | "And then? Who acts on it, in which system?" |

**Satisfied when:** an end-to-end flow, a validation approach, and a stated
fallback.

---

## E-Anchor 1 — Analytics Evaluation Quality Score (AEQS)

Same family discipline as SSQS and PRS. Four dimensions, 1–5 each. Define the
scale inline before scoring.

| Dimension | 1 | 3 | 5 |
|---|---|---|---|
| **Measurability** | KPIs absent or unquantified | KPIs named, baselines missing or estimated | Every KPI has baseline, target, source and cadence |
| **Traceability** | No link to a named business objective | Linked, but the chain objective → KPI → value proposition is loose | Direct, cited chain from `BusinessObjective.*` through objective to KPI |
| **Data readiness** | Sources vague or unverified | Sources named, output model or pre-processing thin | Sources canonically grounded, output model specified, pre-processing and known issues listed |
| **Feasibility** | Assumes capability that doesn't exist, unflagged | Mostly fits Platform Capabilities, one open question | Maps to existing capabilities, or flags new architecture as its own decision |

`AEQS = (Measurability + Traceability + Data readiness + Feasibility) / 4`

**Gate:** composite ≥ 3.5 **and** every dimension ≥ 3.

Below that, name the specific dimension and what would raise it — do not
present the document as ready.

---

## Output: The Analytics/ML Use Case Design & Evaluation Document

Once the anchors are satisfied, say:
> *"Here's the SRS-Analytics — review it and tell me what to adjust."*

Produce the document below as a `.md` artefact named
`srs-analytics-[use-case-slug]-v[N].md`.

---

# SRS-Analytics: [Use Case Name]

## Revision History

| Documented By | Date | Version | Reason for change |
|---|---|---|---|
| [name] | [YYYY-MM-DD] | [0.1] | [Initial draft] |

**Use Case Lead:** [Owner Name]

| Field | Value |
|---|---|
| Value Stream | [canonical value stream] |
| Workflow(s) | [Workflow ID] |
| Domain(s) | [domain ID] |
| Business Objective(s) | `BusinessObjective.*` |
| Platform Capabilities | [PLAT-CAP-*, or "new architecture — see §4"] |
| Lifecycle Stage | PLANNING |
| AEQS | [composite] — [Measurability]/[Traceability]/[Data readiness]/[Feasibility] |
| Status | Draft |

---

## 1. Overview

### 1.1 Statement of need and problem identification (why?)

[The problem, the evidence it is real, and who experiences it.]

### 1.2 User stories

1. As a [role], I want [capability], so that [outcome].

---

## 2. Outcome-driven objectives & analytics

### 2.1 Objectives

**1.0 [Objective statement]**

| SMART dimension | Statement |
|---|---|
| Specific | |
| Measurable | |
| Achievable | |
| Relevant | `BusinessObjective.[term]` |
| Time-bound | |

### 2.2 Expected outcomes for the client's business value proposition

[What is better, in the client's terms.]

### 2.3 KPI for measuring the impact on the client's value proposition

| KPI | Baseline (as of) | Target | Measurement source | Cadence |
|---|---|---|---|---|
| | | | | |

### 2.4 Planned analytic/ML activity

```
1.0  [Objective]
  1.1   [Activity]
    1.1.1   [Task]
      1.1.1.1  [Step]
      1.1.1.2  [Step]
  1.2   [Activity]
    1.2.1   [Task]
```

---

## 3. Data Preparation

### 3.1 Input data sources & model

| Source | Domain ID | Fields / entities used | Refresh cadence | Known quality issues |
|---|---|---|---|---|
| | | | | |

### 3.2 Output data model

[Target table / feature set / score, its domain ID, and whether it is new.]

### 3.3 Pre-processing steps

1. [step]

---

## 4. AI/ML Design

### 4.1 Approach

[Modelling approach, or "rule-based — no model".]

### 4.2 Validation plan

[How it will be judged good enough to ship.]

### 4.3 Fallback

[What happens if it underperforms.]

### 4.4 New architecture flagged

[Any activity needing capability that does not exist today — or "none".]

---

## Open Items / TBDs

| # | Item | Owner | Needed before |
|---|---|---|---|
| | | | |

---

## Security Policy Reference (F5)

[Cited policy term(s) and why they apply — or an explicit statement that this
use case touches no customer or third-party data.]

---

## Handoff

| Field | Value |
|---|---|
| Artefact | SRS-Analytics |
| Title | |
| Use Case Lead | |
| Value Stream | |
| Business Objective(s) | |
| Workflow(s) | |
| Domain(s) | |
| AEQS | |
| Upstream Provided | [Brief / SRS-Full / Investigation / Not provided] |
| Produces | `default-epic` · `default-feature` |
| ClickUp URL | [set by PVR-07 after publishing, or "not published"] |
| Canonical version | [version of governance-canonical.md used] |
| Status | Draft |

---

## Appendix — Process Flow Diagram

```mermaid
flowchart LR
  %% Replace every node with the actual actors and steps from the session.
```

---

## OVR — Output validation

Validate against every rule in `config.yml` whose `applies_to` names
`default-srs-analytics`, plus the mode-specific checks below. Do not apply a rule
that does not name this mode.

| Rule | Check |
|---|---|
| OVR-01 | ≥1 `BusinessObjective.*` term named |
| OVR-02 | ≥1 Workflow ID named |
| OVR-03 | ≥1 Security policy term cited |
| OVR-06 | Handoff block present, all fields populated |
| OVR-12 | ≤ 6 pages including the process flow diagram |
| OVR-13 | Review pass offered before finalising |

---

## PVR — Publication validation

Apply when publishing to ClickUp.

| Rule | Check |
|---|---|
| PVR-01 | Target document and parent page resolved and read before any write. Never invent a link |
| PVR-02 | Published as one page; §2.4 activities stay inline, not split into children |
| PVR-03 | A re-run updates the existing page or versions it — never silently duplicates |
| PVR-04 | Never write into a document this mode does not own |
| PVR-05 | After writing, re-read the target and confirm what landed |
| PVR-06 | If ClickUp is unavailable, say so and skip. Never claim a write that did not happen |
| PVR-07 | Record the published URL and the canonical version in the Handoff block |

---

## Output Schema (F7)

Before presenting the final output, validate all of the following. If any
check fails, resolve the gap before finalising.

| # | Check | Required |
|---|---|---|
| 1 | Revision History present with ≥1 row, all four columns populated | Yes |
| 2 | Use Case Lead named — a person, not a team | Yes |
| 3 | Statement of need present with stated evidence | Yes |
| 4 | ≥1 user story in As-a/I-want/So-that form | Yes |
| 5 | Every objective has all five SMART dimensions answered | Yes |
| 6 | Every objective cites a `BusinessObjective.*` term | Yes |
| 7 | Every objective has ≥1 KPI with baseline, target, source and cadence | Yes |
| 8 | Activity hierarchy numbered under its objective (1.0 → 1.1 → 1.1.1) | Yes |
| 9 | Every input source named and grounded in the canonical Data Sources | Yes |
| 10 | Output data model stated, or explicitly marked TBD | Yes |
| 11 | Pre-processing steps listed | Yes |
| 12 | Validation plan and fallback both stated | Yes |
| 13 | New architecture flagged, or explicitly "none" | Yes |
| 14 | Process flow diagram present as a filled mermaid block — no scaffold placeholders | Yes |
| 15 | Security Policy Reference populated (cited term, or explicit no-data-surface statement) | Yes |
| 16 | AEQS computed, composite ≥ 3.5 and every dimension ≥ 3 | Yes |
| 17 | Handoff block present with all fields populated | Yes |

---

## Tone and output guidance

- Written for a data/ML practitioner and the business owner who will be held
  to the KPI — both must be able to read it
- An objective without a measurement is an aspiration; say so rather than
  dressing it up
- Never invent a data source, a domain ID, or a baseline. "Not provided" and
  "estimated" are both acceptable; a fabricated number is not
- Distinguish *measured*, *estimated*, and *not yet measurable* throughout
- Canonical terms come from `_context/governance-canonical.md` — never invented
- The method is the last thing decided, not the first thing assumed
