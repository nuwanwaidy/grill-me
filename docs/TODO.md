---
title: grill-me-engdocs — Review mode, open work
status: active
owner: Nuwan (nuwan@madgicx.com)
last_updated: 2026-10-09
repo: github.com/Madgicx/grill-me-engdocs
scope: the Review mode file only. Everything else is done or owned elsewhere.
---

# TODO — Review mode

Target file: `modes/srs/default-prd-comprehension-check.md`.
All rule IDs referenced below exist in `config.yml` v0.9.

Three decisions in §3 are open. Do not pick a default for them — implement
everything else and report.

---

## 1. Add C-Anchor 4 — architecture delta, effort estimability and work set

C-Anchors 1–3 test whether the reviewer understood the document. None tests
whether they can turn that understanding into work a tech lead can plan.
C-Anchor 4 does, and produces three things the mode cannot currently give:
whether the architecture needs enhancement, the tech stories that follow, and
the spikes that follow.

Place it after C-Anchor 3. Do not modify C-Anchors 1 and 2 except as §2 says.

### 1.1 Step 1 — rank the impacted categories

**Build the category list at runtime from `_context/governance-canonical.md`.
Never hard-code it here or in the mode file.** Read `PlatformCapabilities.*`,
group by category, number the categories in the order the canonical lists them,
and show each category's capability names beside it.

Presentation rules:

1. Categories are numbered. Capabilities are named, never numbered — they exist
   to tell the reviewer what a category contains and are never the answer.
2. Carry through the TrustX markers as the canonical sets them. Do not maintain a
   separate list.

Ask:

> *"Rank the categories where the build effort lands — new code, significant
> revision, or configuration. Most-impacted first, up to three. One is a valid
> answer."*

Record the rank order as given. **Never state or imply anything about the
categories not ranked.** An unranked category is outside the top three, not
unimpacted.

### 1.2 Step 2 — delta, asked once per ranked category

Ask separately for each ranked category, in rank order. Do not batch.

> *"[Category] — what is the delta?"*

| Delta | Means |
|---|---|
| `config` | Exists and works; needs configuration or wiring only |
| `enhance` | Exists; needs significant revision to serve this |
| `new` | Does not exist; has to be built |

### 1.3 Step 3 — effort estimability

> *"Which of these can you put an effort estimate against today?"*

The answer is the rank numbers. Everything not named is `not estimable`. Do not
ask for the complement.

For each `not estimable` category, ask once:

> *"What would you have to find out first?"*

Record the answer verbatim — it becomes the spike objective.

**`not estimable` flags; it does not block.** The spike is a legitimate review
finding, so the review can be `complete` with spikes recorded. Readiness to plan
is a separate gate that closes when the spikes close, and the Review mode does
not assert it.

### 1.4 Step 4 — trust contract

Asked once, not per category. Read the flagged capability names from the
canonical.

> *"Does this impact a TrustX trust contract? [flagged capability names] — name
> any that apply, or `none`."*

This is asked directly rather than inferred because the flag sits on individual
capabilities while this anchor works at category level. Most categories contain
a flagged capability, so a category-level test would fire almost always and
carry no signal.

### 1.5 Derivation rules

Nothing below is asked. All of it falls out of steps 1–4.

| Output | Rule |
|---|---|
| Architecture needs enhancement | Any ranked category with delta `enhance` or `new` |
| Tech story | Any ranked category that is estimable |
| Spike | Any ranked category that is `not estimable`, **whatever its delta** |
| Spike objective | The stated unknown from step 3 |
| ARB-02 fires | Step 4 names any flagged capability |
| ARB-03 fires | More than one category ranked |

Delta and estimability are independent. A `config` item can be unestimable —
that is a real answer, not a contradiction. Do not derive one from the other.

### 1.6 Drill-ins

| If they say... | Ask... |
|---|---|
| Ranks every category | "Where does the effort concentrate — name the top one." |
| Gives a delta without having read the category's capabilities | "Which capability in that category are you thinking of?" |
| Everything is estimable | "What's the one you're least confident sizing, and why?" |
| `not estimable` with no stated unknown | "What specifically do you not know yet?" |
| Names a capability not in the canonical | "[term] isn't in the catalogue — did you mean [closest match]?" |
| Answers a number where a word was asked, or the reverse | Restate the question naming the expected form. Do not guess |

**Satisfied when:** at least one ranked category, a delta for each ranked
category, an estimability verdict, a stated unknown for every `not estimable`
category, and a trust-contract answer. Or the gap is recorded.

### 1.7 Output additions

Add to the Review Outcome, after the Comprehension result table:

```markdown
## Architecture delta and work set

| Rank | Category | Delta | Effort estimable | Falls out as |
|---|---|---|---|---|

**Architecture needs enhancement:** [yes/no] — [basis]
**Trust contracts impacted:** [capabilities, or none]
**ARB escalation:** [trigger IDs, or none]

### Spikes identified
| # | Category | Objective — what must be found out |
|---|---|---|
```

Add to the Handoff block: Architecture delta · Spikes identified · ARB escalation.

Add to the Output Schema:

| Check |
|---|
| Delta table has one row per ranked category, each with a delta and an estimability verdict |
| Every `not estimable` row has a spike with a stated objective |
| Trust-contract answer present using canonical capability names, or `none` |
| ARB escalation names trigger IDs, or states `none` |
| No unranked category is described as unimpacted |

---

## 2. Fixes to the existing mode

| # | Change |
|---|---|
| 2.1 | C-Anchor 2 currently demands system + feature + architecture components + existing-or-new. An initiative correctly omits that, so the anchor manufactures a gap. Make it conditional on document type — for an initiative, ask which business capability areas are affected |
| 2.2 | Move the executability drill-in ("executable with what — team, skills, pipelines, integrations?") off C-Anchor 3 into §1.3. C-Anchor 3 keeps risks and dependencies only |
| 2.3 | Add to C-Anchor 3: *"Name the top three reasons this fails."* |
| 2.4 | The file states ARB escalation triggers are not defined in this repository. False as of v0.9 — read ARB-01…ARB-07 from `config.yml` |
| 2.5 | The `Source` and `Material` enums are defined in the mode file but never shown to the reviewer. Print the definitions inline above the findings table |
| 2.6 | Add a sixth `Source` value: `scope dispute` — for a finding that says content belongs in a different document |
| 2.7 | Replace the binary `Material` yes/no/unclear with a 0–3 score per finding, aggregated worst-of, with a small blocking subset. Non-blocking characteristics are reported but do not stop the gate |
| 2.8 | Entry-point resolution is currently left to the reviewer. Define the milestone → initiative → feature rule, or record the reviewer's choice in the context table |
| 2.9 | Accept an uploaded `.md` as review input, not only a ClickUp URL |
| 2.10 | A reviewer asking "just tell me what it says" is not giving a comprehension answer. Say so and re-ask rather than summarising |
| 2.11 | Structure the ARB outcome as a decision record — context, decision, status, consequences — with status `proposed` / `accepted` / `superseded` |
| 2.12 | Replace the `[Complete]` / `[Incomplete]` page-title gate signal with a ClickUp checklist item |
| 2.13 | The Comprehension result table gains a fourth row for C-Anchor 4 |
| 2.14 | An **unanswered** C-Anchor 4 makes the review `incomplete`, regardless of C-Anchors 1–3. An answered one reporting `not estimable` does not — see §1.3 |
| 2.15 | Replace SIEM with Security throughout this file |

---

## 3. Open decisions — do not default

| # | Decision | Blocks |
|---|---|---|
| 3.1 | Do spikes get IDs that survive into Investigation mode? If yes, `S[NN]` needs a convention | §1.5 |
| 3.2 | Should C-Anchor 4 run on an Initiative at all? One may legitimately have no architecture delta yet | §1 |
| 3.3 | Does the trust-contract question belong in C-Anchor 4 or C-Anchor 2? C-Anchor 2 already asks about architecture impact | §1.4 |
| 3.4 | This mode is active but is named by **no** `output_validation_rule` in `config.yml` — a deliberate exclusion, per the comment there. Every other active mode is covered by at least one. So Step 9 validates nothing here and any Review Outcome passes. The checks in §1.7 are written into the mode's own Output Schema; decide whether they should also be registered as OVR rules so Step 9 enforces them centrally, or whether this mode stays rule-free by design | §1.7 |

---

## 4. Order

1. 2.4, 2.5, 2.15 — small, independent, wrong today.
2. 3.1–3.3 — settle before building C-Anchor 4.
3. §1 — C-Anchor 4, including its output and schema additions.
4. 2.1, 2.2, 2.3, 2.13, 2.14 — anchor changes that depend on C-Anchor 4 existing.
5. 2.6, 2.7, 2.8 — findings model.
6. 2.9, 2.10, 2.11, 2.12 — input handling, ARB record, gate signal.
