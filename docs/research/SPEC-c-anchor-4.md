# Spec — C-Anchor 4: Architecture delta, effort estimability and work set

> **Provenance:** Copied from `Claude outputs/SPEC-c-anchor-4.md` (untracked) on 2026-12-07, branch `feat/investigations-literature-survey`. Original date 2026-10-09, version v1. Status: input to the systematic-literature-review mode; references not yet verified — see `docs/research/verified-references.md` (TODO step 2).

| Field | Value |
|---|---|
| Target file | `modes/srs/default-prd-comprehension-check.md` |
| Depends on | `config.yml` v0.9 `arb_escalation_triggers` |
| Version | v1 |
| Date | 2026-10-09 |
| Status | Proposed — validated in an internal dry run |

---

## 1. Why

1. C-Anchors 1–3 test comprehension: *did the reviewer understand the document*.
2. They do not test conversion: *can the reviewer turn that understanding into work a tech lead can plan*.
3. A reviewer can pass all three anchors and still leave no basis for effort planning. This was observed in internal evaluation.
4. C-Anchor 4 closes it. It produces three things the current mode cannot:
   4.1. Whether the architecture needs enhancement — as a testable answer, not an opinion.
   4.2. The tech stories that follow.
   4.3. The spikes that follow.
5. It also takes the executability probe off C-Anchor 3, which currently carries three unrelated jobs.

---

## 2. Design principles

1. **Granularity is the category, not the capability.** The reviewer is not an architect being asked to pin components. Category-level is enough to plan from and is answerable in one word.
2. **Two independent axes.** Delta says *what kind* of work it is. Estimability says *whether it is a story or a spike*. Neither implies the other — a `config` item can be unestimable, and that is a real answer, not a contradiction.
3. **Answers are numbers or single words.** No prose questions with numbered tables in front of them.
4. **The complement is implied.** Ask which categories are estimable; the rest are not. Never ask for both halves.
5. **Ranking says nothing about what was not ranked.** An unranked category is not "unimpacted" — it is simply outside the top three. Never infer absence from a ranking.

---

## 3. The anchor — drop-in replacement

Written to match the existing C-Anchor format in the target file.

---

### C-Anchor 4 — Architecture delta, effort estimability and work set

**Purpose:** establish what engineering work the document implies, at a granularity a tech
lead can plan against. This is not a design interview. Do not decompose features and do
not ask for implementation detail.

**Step 1 — Impacted categories**

Present the canonical Platform Capability table from `_context/governance-canonical.md`.
Categories are numbered; capabilities are named, not numbered — they are there to tell the
reviewer what each category contains, and are never the answer.

| # | Category | Capabilities |
|---|---|---|
| 1 | Orchestration | AgentForge ⚑ · TemporalOrchestration · KongAPIGateway · MCPTool · Fetcher · ActionExecutor ⚑ · DataFabric · CDC · ReverseETL |
| 2 | AIIntelligence | AICopilot · ClaudeSkills · PredictiveModels · PrescriptiveModels · DescriptiveModels · DiagnosticModels · LangfuseTracing ⚑ · KnowledgeRetrieval · AIEvaluation ⚑ |
| 3 | Serving | SupersetAnalytics · FEWidget · DataAPI · AlertingAndNotification · Omnichannel |
| 4 | DataStorage | DataWarehouse · DataMart · FeatureStore · SemanticLayer |
| 5 | Governance | DataHubGovernance · DataQualityEngine · PolicyTagEnforcement · AdminControlPlane ⚑ |

> *"Rank the categories where the build effort lands — new code, significant revision, or
> configuration. Most-impacted first, up to three. One is a valid answer."*

Record the rank order as given. Do not state or imply anything about the categories not
ranked.

**Step 2 — Delta, asked once per ranked category**

Ask separately for each category, in rank order. Do not batch.

> *"[Category] — what is the delta?"*

| Delta | Means |
|---|---|
| `config` | Exists and works; needs configuration or wiring only |
| `enhance` | Exists; needs significant revision to serve this |
| `new` | Does not exist; has to be built |

**Step 3 — Effort estimability**

> *"Which of these can you put an effort estimate against today?"*

Answer is the rank numbers. Everything not named is `not estimable`. Do not ask for the
complement.

For each `not estimable` category, ask once:

> *"What would you have to find out first?"*

Record the answer verbatim — it becomes the spike's objective.

**Step 4 — Trust contract**

Asked once, not per category.

> *"Does this impact a TrustX trust contract? **AgentForge · ActionExecutor ·
> LangfuseTracing · AIEvaluation · AdminControlPlane** — name any that apply, or `none`."*

This question exists because the ⚑ flag sits on individual capabilities while this anchor
works at category level. Three of the five categories contain a flagged capability, so a
category-level TrustX test would fire almost always and carry no signal. Asking directly
restores it at the cost of one question.

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| Ranks every category | "Where does the effort actually concentrate — name the top one." |
| Gives a delta without having read the category's capabilities | "Which capability in that category are you thinking of?" |
| Everything is estimable | "What's the one you're least confident sizing, and why?" |
| `not estimable` with no stated unknown | "What specifically do you not know yet?" |
| Names a capability that is not in canonical | "[term] isn't in the capability catalogue — did you mean [closest match]?" |
| Answers a number where a word was asked, or vice versa | Restate the question naming the expected form. Do not guess |

**Satisfied when:** at least one ranked category + a delta for each ranked category + an
estimability verdict + a stated unknown for every `not estimable` category + a trust-contract
answer. Or the unresolved gap is identified and recorded.

---

## 4. Derivation rules

Nothing below is asked. All of it falls out of steps 1–4.

| Output | Rule |
|---|---|
| **Architecture needs enhancement** | Any ranked category with delta `enhance` or `new` |
| **Tech story** | Any ranked category that is `estimable` |
| **Spike** | Any ranked category that is `not estimable`, whatever its delta |
| **Spike objective** | The stated unknown from step 3 |
| **ARB-02 fires** | Step 4 names any flagged capability |
| **ARB-03 fires** | More than one category ranked |

1. Rule 3 is the correction that came out of the dry run. The earlier draft had spike =
   `enhance`/`new` that cannot be sized, which misses a `config` item whose scope is unknown.
2. Delta and estimability are independent. Do not derive one from the other.

---

## 5. Output additions

### 5.1 Review Outcome — new section

Insert after the Comprehension result table.

```markdown
## Architecture delta and work set

| Rank | Category | Delta | Effort estimable | Falls out as |
|---|---|---|---|---|
| 1 | [category] | [config/enhance/new] | [yes/no] | [Tech story / Spike] |

**Architecture needs enhancement:** [yes/no] — [basis]
**Trust contracts impacted:** [capabilities, or none]
**ARB escalation:** [triggers fired, or none]

### Spikes identified

| # | Category | Objective — what must be found out |
|---|---|---|
| S1 | [category] | [verbatim from the reviewer] |
```

### 5.2 Handoff — new fields

| Field | Value |
|---|---|
| Architecture delta | [one line per ranked category] |
| Spikes identified | [count, or none] |
| ARB escalation | [triggers, or none] |

### 5.3 Output Schema — new checks

| # | Check |
|---|---|
| n+1 | Architecture delta table has one row per ranked category, each with a delta and an estimability verdict |
| n+2 | Every `not estimable` row has a corresponding spike with a stated objective |
| n+3 | Trust-contract answer is present and uses canonical capability names, or is `none` |
| n+4 | ARB escalation line names the triggers fired by ID, or states `none` |
| n+5 | No category outside the reviewer's ranking is described as unimpacted |

---

## 6. Other required changes to the target file

1. **Line 261 is stale.** It reads *"ARB escalation triggers are not defined in this
   repository."* False as of `config.yml` v0.9. Replace with a read of
   `arb_escalation_triggers` (ARB-01 … ARB-07).
2. **C-Anchor 3 loses the executability probe.** The drill-in *"Executable with what — the
   team, the skills, the pipelines, the integrations we have today?"* moves to C-Anchor 4
   step 3 as the basis question. C-Anchor 3 keeps risks and dependencies only.
3. **Comprehension result table gains a fourth row** for C-Anchor 4.
4. **Review state logic** — a review with an unanswered C-Anchor 4 is `incomplete`,
   regardless of C-Anchors 1–3.

---

## 7. Open decisions

| # | Decision | Note |
|---|---|---|
| D1 | Does `not estimable` on any category block the review, or only flag it? | Blocking is stricter but may stall reviews where a spike is the legitimate outcome |
| D2 | Do spikes get IDs that survive into the Investigation mode? | If yes, `S[NN]` needs a convention alongside `REQ-` and `SEQ-` |
| D3 | Should C-Anchor 4 run when the document is an Initiative rather than a PRD? | An initiative may legitimately have no architecture delta yet |
| D4 | Does the trust-contract question belong here or in C-Anchor 2? | C-Anchor 2 already asks about architecture impact; there is a case for consolidating |

---

## 8. Validation

1. Dry-run conducted 2026-10-09.
2. Result: 1 AIIntelligence `enhance` not estimable · 2 Orchestration `config` estimable ·
   3 Governance `config` not estimable.
3. Derived: architecture needs enhancement **yes**; one tech story; two spikes.
4. Four turns to a plannable answer.
5. Three design faults were found and corrected during the run — the spike rule, the
   sizeability framing, and the number-versus-prose ambiguity. All three are folded in above.
