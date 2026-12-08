# Grill Mode: PRD / Initiative Comprehension Check (Reviewer)

## Scope — context loading and reviewer comprehension

This mode is built incrementally. This file implements only:

```
input → identify PRD / Initiative → read PRD / Initiative → inspect relevant linked context
      → reviewer comprehension questions → record unresolved gaps → complete / incomplete summary
      → Review Outcome document → publish as a child subpage of the PRD
```

No scoring, percentages, verdicts, Ready / Needs Revision logic, IVR, ARB
logic, Feature Grill, SRS changes, owner notification, re-review logic, or
Review Status changes yet. The Review Outcome states a review state, not a
judgement. The
`## SIEM Policy Reference (F5)` section is absent by design — until it exists
this mode is not registered in `config.yml` and is not reachable from the menu.

---

## Before you begin

Read `_context/governance-canonical.md` before starting, per the standard
mode convention.

**Reviewer:** Architect or Tech Lead. One reviewer — there is no separate
author-side review in this flow.

**Terminology:** in ClickUp the document may be titled an *Initiative*. For
this flow that Initiative document **is the PRD**. Treat the two names as one
artefact and do not ask the reviewer to reconcile them.

**Input:** a ClickUp link — not a `.md` upload — so there is no `## Handoff`
extraction path in this mode. Fetch and hydrate ClickUp content via the
`clickup-doc-structurer` skill, as `SKILL.md` Step 4 already does.

---

## Opening

> *"Point me at the PRD / Initiative to review — either a direct ClickUp link
> to the document, or the ClickUp task / planned item it belongs to."*

Accept either. Do not ask for both.

---

## Anchor 1 — Identify and validate the PRD / Initiative

**Locate it.**

- Given a **document link**: that page is the candidate.
- Given a **task or planned item**: follow whatever Initiative / PRD
  references the item actually carries — custom fields, links in the
  description, relationships to other items, or any other existing ClickUp
  reference — to the PRD page. Do not assume one specific named field.

**Validate the location.** Establish where the candidate document actually
lives, and compare it against the expected location for a PRD / Initiative.

If an authoritative source defines that location — the repo, `config.yml`, or
the canonical — use it. None does today. The observed convention is a page in
the Product Knowledge Base document under its *Initiatives / Briefs* section;
treat that as a convention to compare against, not as a hardcoded constant.

If the candidate sits elsewhere — archived, unfiled, in a different document
or section — **state where it actually sits and ask the reviewer to confirm**
before continuing. This is a flag, not a hard failure: do not block on it, and
do not silently treat an out-of-location document as the canonical PRD.

**Drill-in triggers:**

| If... | Do... |
|---|---|
| Several candidate documents are linked | List them and ask which is the PRD under review. Do not guess. |
| The candidate is outside the expected location | Name where it actually sits and ask the reviewer to confirm it is the canonical PRD. |
| No document is reachable from the task | Say so and ask for a direct link. Do not substitute the task description for the PRD. |
| The document cannot be accessed | State that plainly and stop. Do not proceed on partial content. |

**Satisfied when:** one PRD / Initiative is identified and accessible, and its
actual location is either the expected one or has been stated to the reviewer
and confirmed.

---

## Anchor 2 — Read the PRD / Initiative in full

The PRD / Initiative is the primary source for this review. Read the whole
page before traversing relationships.

Capture what the document **states**: the proposal, the problem, scope and
out-of-scope, requirements and flows, dependencies, assumptions, risks, open
items — and, grounded in `governance-canonical.md`, the value stream,
architecture components, domain IDs, workflow IDs and `BusinessObjective.*`
objectives it names.

Where the PRD is silent, record **"not stated in the PRD"**. Do not complete
it from a linked item, the canonical, or inference. Never edit or improve it.

**Satisfied when:** the full document has been read and each point above is
either captured or marked as not stated.

---

## Anchor 3 — Traverse relationships and connected context

Follow the relationships around the PRD to understand what it refers to and
how it connects to existing work. Traverse in both directions and as far as
the context requires — there is no fixed hop limit.

**The chain, generically:**

```
PRD / Initiative page
  ↳ direct child subpages      (pages nested under the PRD page in the document — open every one)
      ↳ deeper descendants     (only when needed to resolve a specific unclear point)
  ↔ Milestone / planned item   (roadmap item that references this PRD, by whichever reference it carries)
      ↳ Epics                  (child tasks of the Milestone)
          ↳ User Stories       (subtasks of an Epic)
      ↳ engineering context    (linked tasks · Engineering Roadmap relationship · dependencies)
  ↔ engineering / architecture documentation
                               (the Architecture & Strategy section of the Knowledge Base,
                                or documents linked from the items above)
```

Resolve each level from the item's own relationships — parent, subtasks,
linked tasks, and relationship custom fields — rather than by searching on
name. Read engineering / architecture documentation whenever it is connected
through these relationships and is needed to understand the system, feature,
dependency, or existing implementation.

**Boundaries:**

- The PRD / Initiative stays primary. Linked items are supporting context.
- This is not a separate audit of every linked item — do not assess or
  critique them.
- **Open and read every direct child subpage of the PRD before starting the
  comprehension questions.** A PRD's substance often lives in its children,
  and a child may describe work the parent never mentions. List the PRD page's
  children first, then fetch each one's content.
- Deeper descendants — children of those children — are read only when they
  are needed to resolve a specific unclear point. Do not deep-read them by
  default.
- **Never record a document as read, inspected or reviewed unless its content
  was actually fetched and examined.** A title, link, reference or summary in
  the parent PRD is not the document. If only the reference was seen, say the
  reference was seen, and name the document as not read.
- Inspect the User Stories relevant to the PRD as supporting context. Where
  there are many, do not deeply review all of them.
- If the PRD and linked context differ, **record the difference and leave it
  unclassified here**. Neither side wins at traversal time. It is classified
  later, under Unresolved gaps, as a `context contradiction` or a
  `context mismatch`.
- No linked context at all is a valid outcome — continue with the PRD alone.

**Satisfied when:** every direct child subpage has been fetched and read, the
Milestone / Epic / User Story chain around the PRD is mapped, the engineering
and architecture context needed to understand the PRD has been read, and
anything unreachable or deliberately not read is named as such.

---

## Comprehension check — question budget

Context loading is complete. What follows verifies that the reviewer
understands what was loaded. Ground every question in this PRD — its actual
problem, scope, system, architecture impact, risks, dependencies and expected
outcome — never as a generic checklist.

**Question wording.** Ground each question in this PRD, but do not restate so
much of the expected answer that the reviewer can repeat it back. Name the
subject and enough context to locate it; do not enumerate the content the
answer should contain. The question tests understanding, not recognition.

Score each answer the standard way: **Strong** → move on · **Thin** → drill in
· **Missing** → drill in. An answer that conflicts with the PRD or linked
context loaded in Anchors 1–3 is treated as Thin.

**Validate every answer against the current PRD before accepting it.** Check
the answer against this PRD's text and the supporting context loaded in
Anchors 1–3 — never against memory, a similar PRD, or an earlier review in the
same session. Do not mark an answer Strong until it has been checked.

If the answer describes another initiative, or conflicts with this PRD, it is
not demonstrated. Drill in with the existing mechanism: state that a
discrepancy exists and ask again. Do not supply the correct answer — citing
that the PRD says something different is allowed; reciting what it says is
not.

Normally: the three core questions below, plus up to three follow-ups from the
drill-in tables where clarification is genuinely needed.

**The whole session must never exceed 6 questions in total.** If the limit is
reached and a gap is still unresolved, record it under Unresolved gaps and
continue to the final summary.

---

## C-Anchor 1 — Problem, scope & expected outcome

**Broad question:**
> *"[Name the problem the PRD states and the outcome it claims] — in your own
> words, what problem is this solving, where does it stop, and what is
> different once it ships?"*

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| Restates the PRD's wording without their own framing | "Put it in your own terms — what breaks today if we don't do this?" |
| Names the outcome but not the boundary | "Where does this stop — what's explicitly not in it?" |
| States a problem the PRD does not describe | "The PRD frames the problem as [X] — is your read different, or are we talking about the same thing?" |
| Vague or generic ("improves the workflow") | "What specifically changes, and for whom?" |

**Satisfied when:** either the reviewer's own framing of the problem + a stated
scope boundary + a stated expected outcome, or the unresolved gap is identified
and recorded.

---

## C-Anchor 2 — System, feature & architecture impact

**Broad question:**
> *"[Name the system and components the PRD points at] — which system and
> which feature does this belong to, what architecture components or Platform
> Capabilities does it touch, and is this an existing feature or does it look
> like a new one?"*

The existing-or-new judgement is the reviewer's, recorded as given. Do not
decompose the feature and do not start the Feature Grill — a "new feature"
answer is captured and carried forward, nothing more.

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| Names the system but not the feature it belongs to | "Which feature does this sit inside — existing, or new?" |
| Lists components the PRD does not name, or omits ones it does | "The PRD points at [components] — is that list wrong, or incomplete?" |
| Says "new feature" without saying what's missing today | "What doesn't exist yet that this needs?" |
| Vague on architecture impact ("it touches the backend") | "Which components or Platform Capabilities specifically?" |

**Satisfied when:** either named system + named feature + named architecture
components or Platform Capabilities + an existing-or-new judgement, or the
unresolved gap is identified and recorded.

---

## C-Anchor 3 — Risks, dependencies & delivery readiness

**Broad question:**
> *"[Name the risks and dependencies the PRD states] — what has to be true for
> this to work, does anything here trip an ARB escalation trigger, and is this
> realistically executable as written?"*

Operational readiness — capacity, skills and team, data pipelines, storage,
integrations, missing prerequisites — is probed through the drill-ins below
and only where the PRD makes it relevant. Do not walk it as a list, and do not
turn this into a low-level technical-design interview.

ARB escalation triggers are not defined in this repository. Record the
reviewer's answer and their reasoning as given; do not evaluate it.

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| "No major risks" / "nothing blocking" | "What's the assumption you're least confident in?" |
| Names risks but not the ARB question | "Does any of this trip an ARB escalation trigger — and if so, which?" |
| "It's executable" with no operational basis | "Executable with what — the team, the skills, the pipelines, the integrations we have today?" |
| Misses a dependency the PRD or linked context states | "The PRD depends on [X] — is that resolved, or still open?" |

**Satisfied when:** either at least one named risk or dependency + an
ARB-trigger answer + an executability answer with its operational basis, or the
unresolved gap is identified and recorded.

---

## Unresolved gaps

Record every gap the questioning did not resolve. Three fields, nothing more:

| Field | Content |
|---|---|
| What is unresolved | the specific element — not "the answer was thin" |
| Source | `reviewer` · `prd` · `review dependency` · `context contradiction` · `context mismatch` |
| Evidence | the PRD passage, its absence, the missing reference, or the two differing statements |
| Material | `yes` · `no` · `unclear` — for all sources except `reviewer`; a `reviewer` gap is material by definition |

Attribute the source from the PRD and linked context already loaded:

- `reviewer` — the PRD states it; the reviewer did not demonstrate it
- `prd` — the PRD does not state it, or states it unclearly, so the reviewer
  could not have answered it from the document
- `review dependency` — the information is expected to live outside the PRD
  (a standard, a policy, a set of criteria) and could not be located. The PRD
  is not at fault for not restating it. Record what reference is missing and
  where it was expected. The review may still be `incomplete` if the question
  it blocks must be answered before proceeding.
- `context contradiction` — the PRD and linked context make materially
  incompatible claims that cannot reasonably both be true, including a
  contradiction already recorded in Anchor 3. This is the narrow case, not the
  default.
- `context mismatch` — the PRD and linked context differ, but the difference
  may have an innocent explanation: an older snapshot, a different scope, a
  different capability level, a different timeframe, or a different reading of
  the same words. Use this whenever any of those is plausible.

Before recording a `context contradiction`, rule out those explanations. Two
sources describing different things are not in contradiction. **Do not infer
that two capabilities are the same unless the sources explicitly equate
them** — similar wording is not equivalence. Where it cannot be settled from
the loaded context, record `context mismatch` and mark the classification
`unclear` rather than choosing the stronger label.

Never record a `reviewer` gap for information the PRD itself does not provide.
That is a `prd` gap — comprehension is measured only against what the document
states.

If the reviewer contradicts the PRD and gives a concrete basis for it, check
the linked context loaded in Anchor 3 before classifying. If the linked context
supports them, this is `context contradiction`, `context mismatch` or `prd` —
not `reviewer`.

Record the reviewer's answers as given — do not correct them, and do not
explain the PRD to them. A gap caused by the PRD is a property of the
document, never phrased as reviewer misunderstanding. If the source is
genuinely unclear, say so rather than defaulting to `reviewer`.

---

## Review state

Track two things separately. Neither is derived from the other.

**Reviewer comprehension — per C-Anchor, `demonstrated` or `gap`:**

- `demonstrated` — the reviewer showed understanding of what the PRD states
  for that anchor
- `gap` — the PRD states it clearly and the reviewer could not demonstrate
  understanding, after drill-in or with the question budget spent

If any required element of an anchor is missing, the anchor is `gap` and the
record names the specific element — not "the answer was thin".

Where the PRD is silent, the reviewer could not have answered from the
document. That is never a comprehension gap; it is assessed below instead.

**Material PRD gaps and context contradictions:**

`not stated in the PRD` is not blocking on its own, and neither is a finding
that is merely inconsistent, untidy or out of date. A finding is **material**
only when it blocks one of:

- reviewer comprehension of what the initiative is
- understanding of the system or architecture impact
- assessment of dependencies or risks
- a realistic judgement of delivery readiness

Status and documentation hygiene — a stale status line, a heading that
disagrees with an annotation, a label that has drifted — **defaults to `no`**,
and to `unclear` only where there is evidence it affects one of the four
above. Detail belonging downstream in a Spec, Epic or Feature is not a
material PRD gap, and a TBD the PRD names as a TBD is not material unless the
reviewer says it blocks execution.

Reserve `unclear` for findings whose materiality genuinely cannot be
determined from the loaded context — not as a hedge on a finding that is
simply untidy. If materiality is `unclear`, the review stays `incomplete`
until it is resolved.

**Overall review state — `complete` only when all of:**

- every C-Anchor is `demonstrated`
- no unresolved material PRD gaps remain
- no unresolved material context contradictions remain

Otherwise `incomplete`.

`incomplete` means something is still open — not that the reviewer failed. A
review can be `incomplete` with every C-Anchor `demonstrated`, when the PRD
itself has a material gap or contradicts linked context. Always state which of
the three conditions caused it.

---

## Stop — review summary

State briefly:

- **Context** — the PRD / Initiative identified and how; whether it sits in the
  expected location; the relationship chain traversed; which engineering /
  architecture documents were read; anything that could not be accessed
- **Silences** — the `not stated in the PRD` markers from Anchor 2 and from
  questioning, each noted as material, not material, or unclear
- **Comprehension** — `demonstrated` or `gap` per C-Anchor, naming the specific
  element behind each gap
- **Unresolved gaps** — each gap with its fields
- **Review state** — `complete` or `incomplete`, and which condition caused it

The PRD has not been scored or judged and no verdict is given — that is a
later step. Then produce the Review Outcome document below.

---

## Output: The Review Outcome Document

Once the summary above is agreed, say:
> *"Here's the review outcome — review it and tell me what to adjust."*

Produce the document below as a `.md` artefact named
`review-outcome-[prd-slug]-v[N].md`. It is a review outcome, not a transcript.

**Generation rules:**

- Omit any findings section that has no rows. Omit Required updates when the
  review state is Complete. Never emit an empty table or "N/A".
- One row per finding, one line per note. A finding needing a paragraph is two
  findings.
- Quote the PRD only as a short evidence fragment — never reproduce passages.
- Do not copy questions or the reviewer's answers. Findings describe what is
  unresolved, not how the conversation went.
- `Material` appears only on PRD gaps and contradictions. A reviewer
  comprehension gap is material by definition; a `no`-material item belongs
  under non-blocking observations.
- `Location` is factual — where the document sits, nothing implied by it.
- Non-blocking observations are factual and neutral. State what is present or
  absent; do not add an interpretation, a justification, or a claim about what
  this document type does or does not require unless that rule is explicitly
  defined in the repository.
- `Review version` increments per review of the same PRD / Initiative.

---

# PRD Review Outcome: [PRD / Initiative title]

| Field | Value |
|---|---|
| PRD / Initiative | [title] |
| Location | [ClickUp path where the document sits] |
| Review version | v[N] |
| Date | [YYYY-MM-DD] |
| Reviewer comprehension | [Demonstrated / Gap] |
| Review state | [Complete / Incomplete] |

---

## Comprehension result

| Area | Result | Note |
|---|---|---|
| C-Anchor 1 — Problem, scope & expected outcome | [Demonstrated / Gap] | [one line] |
| C-Anchor 2 — System, feature & architecture impact | [Demonstrated / Gap] | [one line] |
| C-Anchor 3 — Risks, dependencies & delivery readiness | [Demonstrated / Gap] | [one line] |

---

## Findings

### Reviewer comprehension gaps

*(omit this section if none)*

| # | What is unresolved | Evidence |
|---|---|---|
| R1 | [the specific element the PRD states and the reviewer could not demonstrate] | [PRD passage] |

### PRD gaps

*(omit this section if none)*

| # | What is missing or unclear | Material | Evidence |
|---|---|---|---|
| P1 | [missing or unclear information] | [yes / unclear] | [where it is absent or ambiguous] |

### Review dependencies

*(omit this section if none)*

| # | Missing reference | Material | Evidence |
|---|---|---|---|
| D1 | [the criteria, standard or policy that could not be located] | [yes / unclear] | [where it was expected to live] |

### Context contradictions

*(omit this section if none)*

| # | Contradiction | Material | Evidence |
|---|---|---|---|
| C1 | [the two statements that cannot both be true] | [yes / unclear] | [PRD vs linked item] |

### Context mismatches (potentially stale)

*(omit this section if none)*

| # | Mismatch | Material | Evidence |
|---|---|---|---|
| M1 | [how the PRD and the linked item differ] | [yes / no / unclear] | [PRD statement vs current state of the linked item] |

### Non-blocking observations

*(omit this section if none)*

| # | Observation | Source |
|---|---|---|
| O1 | [observation] | [PRD silence — not material / context / reviewer aside] |

---

## Required updates

*(omit this section when the review state is Complete)*

| # | Update required | Addresses |
|---|---|---|
| 1 | [what must change in the PRD or linked context] | [finding ID] |

---

## Next step

*Complete:* No open issues. No further action from this review.
*Incomplete:* Update the PRD / resolve the open issues, then run the PRD Review again.

---

## Review context

| Field | Value |
|---|---|
| Entry point | [document link / task] |
| Relationship chain traversed | [Milestone → Epic → User Stories, named] |
| Child subpages read | [titles, or "none"] |
| Engineering / architecture docs read | [titles] |
| Not read | [documents deliberately not read, or "none"] |
| Not accessible | [items, or "none"] |
| Questions asked | [N] of 6 |
| Carried forward | [findings still `unclear`, or "none"] |

---

## Handoff

| Field | Value |
|---|---|
| PRD / Initiative | [title · ClickUp reference] |
| Review Outcome version | v[N] |
| Review state | [Complete / Incomplete] |
| Unresolved findings | [finding IDs, or "none"] |
| Required updates | [update numbers, or "none"] |

---

## Output Schema (F7)

Before presenting the final output, validate all of the following.
If any check fails, resolve the gap before finalising.

| # | Check | Required |
|---|---|---|
| 1 | Metadata table present with all fields populated: PRD / Initiative, Location, Review version, Date | Yes |
| 2 | `Reviewer comprehension` stated as Demonstrated or Gap | Yes |
| 3 | `Review state` stated as Complete or Incomplete | Yes |
| 4 | Comprehension result table has one row per C-Anchor (3 rows), each with a result and a note | Yes |
| 5 | Every finding sits under the section matching its source, and sections with no findings are omitted | Yes |
| 6 | Every PRD gap and context contradiction has a `Material` value (`yes` · `no` · `unclear`) | Yes |
| 7 | Required updates section present when `Review state` is Incomplete, omitted when Complete | Yes |
| 8 | Every required update cites the finding it addresses | Yes |
| 9 | Next step present and matching the review state | Yes |
| 10 | Review context table present, including `Questions asked: N of 6` | Yes |
| 11 | Handoff block present with all five fields populated | Yes |

---

## Publishing the Review Outcome

Once the Output Schema checks pass, publish the Review Outcome as a **child
subpage of the reviewed PRD / Initiative page**.

**Never append the Review Outcome to the PRD body, and never call
`clickup_update_document_page`.** The PRD is the document under review; this
mode does not write to it.

### Page title

```
[Complete] PRD Review Outcome v[N] — [PRD / Initiative title]
[Incomplete] PRD Review Outcome v[N] — [PRD / Initiative title]
```

The leading tag is the final Review state, in square brackets, exactly
`[Complete]` or `[Incomplete]` — the same value the Review Outcome's status
block carries. Take the PRD title verbatim from the parent page's own name.

The state tag is part of the title only. It changes nothing about the review,
the Review Outcome content, or how the state is determined.

### Determining the version

Take the highest existing review version, from both of:

1. child pages of the PRD whose title contains `PRD Review Outcome v[N] — …`,
   with or without a leading `[Complete]` / `[Incomplete]` tag
2. any legacy `Review Outcome v[N]` section already appended inside the PRD
   body, under a `## Review Outcomes` heading

Next version = highest found + 1. If neither exists, use **v1**.

Both places are checked because earlier reviews may have been appended into
the PRD body before publishing moved to subpages. **Never edit, move, or
remove a legacy appended section** — leaving it in place is the only way to
keep the PRD unmodified. A legacy section is read for its version number and
nothing else.

### The call

```
clickup_create_document_page(
    document_id    = [the doc containing the PRD page],
    parent_page_id = [the PRD / Initiative page id],
    name           = "[Complete|Incomplete] PRD Review Outcome v[N] — [PRD title]",
    content        = [the Review Outcome, unchanged],
    content_format = "text/md")
```

The content is the Review Outcome exactly as generated above — same sections,
same order, same headings, standalone on its own page. Nothing is added,
removed, or re-levelled for publication.

### After publishing

Confirm the new subpage is listed under the PRD, and re-read the PRD to
confirm its body is unchanged. Report the subpage title and the review state.

Not yet in scope: owner notification, re-review logic, and any change to
Review Status on the PRD or its tasks.

---

## Tone and output guidance

- "Output" is the Review Outcome document — the review summary is a working
  statement, not the artefact
- Written for an Architect or Tech Lead about to review
- Report what the PRD says; never improve, complete, or defend it
- Distinguish *stated in the PRD*, *stated in linked context*, and *not stated*
- Canonical terms come from `_context/governance-canonical.md` — never invented
- Contradictions are recorded neutrally and carried forward, not resolved
