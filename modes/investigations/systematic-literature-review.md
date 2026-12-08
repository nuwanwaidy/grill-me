# Grill Mode: Systematic Literature Review

## Before you begin — load and actively use org context

Read `_context/governance-canonical.md` before the first question. Use it throughout — never invent a Madgicx concept.

**Check for uploaded prior artefact:**
If the user uploads a `.md` file before starting, check for a `## Handoff` section.
If found: extract the fields and pre-populate matching anchors. Only grill on
what is missing or needs elaboration. Tell the user which fields were pre-loaded.

**Web-access check:**
This mode needs web search to execute the search phase (Anchors 3–6, defined in
later steps). Before the first anchor:
1. Confirm whether web search is available in this session.
2. If not available: say so plainly. Complete the protocol interview (Opening,
   Anchors 1 and 2) only, then stop. Do not begin the search phase without web
   access.
3. Never fabricate sources, counts, or scores regardless of web-access status.

**Evidence rubric scale (ADR-0001):**
Source quality scoring uses a 0–3 rubric (0 absent / 1 implied / 2 explicit /
3 traceable), adapted from the hve-core ISO 29148 quality gate. This is an
evidence rubric applied by the reviewer — not a rating scale asked of the user —
and is not bound by the 1–5 convention. The rubric is defined in full at
Anchor 4 — Quality Assessment (defined in a later step).

---

## What is a Systematic Literature Review?

A systematic literature review is any literature review conducted to a written
protocol with reproducible search, screening and reporting. It is the umbrella
for four review methods.

**Use when:**
1. A spike, approach check, or standalone request requires evidence from published
   literature.
2. The team needs a reproducible, traceable search, not an ad-hoc desk review.
3. The question cannot be answered by running a prototype or benchmark alone.

**Lifecycle chain:**

```
Review / Brief / SRS → [Systematic Literature Review] → Review / Brief / SRS / Feature
                                                       ↘ follow-up literature review
```

**Review methods:**

| Review method | One-line definition | Source |
|---|---|---|
| MLR (`mlr`) | Grey literature is a first-class evidence stream alongside peer-reviewed research; both are systematically quality-assessed | Garousi, Felderer & Mäntylä (2019) |
| SLR (`slr`) | Peer-reviewed primary studies; grey literature may supplement the search but is not a first-class evidence stream and is not systematically quality-assessed | Kitchenham & Charters (2007) |
| Rapid Review (`rapid`) | Time-boxed review with a written protocol and simplified procedures; procedural shortcuts are this mode's declared deviations, not attributed to Cartaxo et al. | Cartaxo, Pinto & Soares (2020; 2018) |
| Mapping study (`mapping`) | Catalogues what literature exists on a topic; produces a classification map; no adoption verdicts | Petersen, Feldt, Mujtaba & Mattsson (2008) |

**Reporting standard:** PRISMA 2020 (Page et al. 2021) — the checklist and flow
diagram that every review method's output follows. PRISMA 2020 is a reporting
standard, not a review method.

**ID prefixes:**
- `SRC-NN` — sources included in the review (Appendix B in the output)
- `INS-NN` — instruments, tools, or techniques extracted for adoption consideration

**What this mode is NOT:**
- A prototype or benchmark spike. If the question is answered by building or
  running something, use `default-investigation`.
- An ad-hoc desk review. This mode produces a written protocol before any search
  runs.

---

## Grilling approach — protocol-first, then search

Assess each answer mentally:
- **Strong** — move on.
- **Thin** — drill in with 1–2 follow-ups before continuing.
- **Missing** — stop and get it; do not proceed with a gap.

**Two phases:**
1. **Protocol interview** (Opening, Anchors 1–2): fixes the protocol. The protocol
   must be agreed and recorded before any search runs.
2. **Search and beyond** (Anchors 3–6, defined in later steps): Claude executes
   the search, screens, scores, extracts, and synthesises.

The phases are sequential. Do not begin the search while the protocol is open.

---

## Opening

> *"What is the research question, what are the key idea keywords, and where did
> this come from — a spike, an approach check, or a standalone request? If there
> is an upstream item (spike, story, brief), share its link or ID."*

After the answer:
1. Record the originating request link or ID verbatim — do not normalise or
   paraphrase (D16).
2. Name the most likely `BusinessGoals.*` term(s) from the governance canonical
   that this research serves (UG-01 — grounding applies even though OVR-01 is
   extended to this mode in a later step).
3. Ask for the Workflow ID: *"Which Workflow ID from the canonical does this
   research belong to?"*

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| A topic rather than a question | "Turn that into a question you could answer with evidence — a decision the evidence would inform." |
| No origin given | "Was this triggered by a spike, an approach check, or is it standalone? Share the upstream ID or link if one exists." |
| Vague keywords | "Give me three to five terms someone else would use to describe the same idea space — these become your search synonyms." |

---

## Anchor 1 — PICOC

PICOC is the framing structure for the research question. Kitchenham & Charters
(2007, §5.3) adopt it from Petticrew & Roberts.

| Component | Software-engineering reading |
|---|---|
| Population | A role, category of engineer, application area, or industry group |
| Intervention | The methodology, tool, technology, or procedure being examined |
| Comparison | What the intervention is compared with; "not using the intervention" is not an adequate comparison |
| Outcome | Factors important to practitioners — reliability, cost, time to market; avoid surrogate measures |
| Context | Academia or industry, participants, task scale |

**Broad question:**
> *"Let's frame your question using PICOC. Who is the Population, what is the
> Intervention, what are you Comparing it with, what Outcomes matter, and what
> is the Context?"*

**Turning keywords into search strings:**
Once PICOC is complete:
1. List synonyms for the Intervention and Population terms.
2. Combine synonyms with OR; combine components with AND.
3. Example pattern: `(term1 OR synonym1) AND (term2 OR synonym2)`.

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| Comparison is missing | "What is the alternative you are comparing the intervention against? 'No intervention' needs a named baseline." |
| Outcome is a vanity metric | "Who cares about that metric and what decision would change if it improved?" |
| Context is too broad ("any industry") | "Narrowing the context improves search precision. Can you name a specific setting — startup, enterprise, ad-tech?" |
| Keywords overlap all components | "Which PICOC component does each keyword belong to? Assign them before we build strings." |

**Satisfied when:** all five PICOC components are named; at least one boolean
search string is constructed from the keywords.

---

## Anchor 2 — Protocol and review method

**Review method selection (D21 defaults):**

| Origin | Default method | Alternatives offered |
|---|---|---|
| Spike (≥ 2 weeks of investigation) | `mlr` | `slr`, `mapping` |
| Approach check (days, confirming an approach) | `rapid` | none by default |
| Standalone request | free choice | all four |

> *"Which review method fits this request — `mlr`, `slr`, `rapid`, or `mapping`?
> Based on the origin you gave me, I suggest [default from table above]."*

**Time box:**
> *"How much time is available for this review?"*

Record the time box in the protocol. For `rapid` it is mandatory; for `mlr` and
`slr` record the planned duration.

**Sources:**

For `mlr`:
1. Academic databases — name each database that will be searched.
2. Grey literature, applying Garousi's outlet tiers (Table 7, Garousi et al. 2019):
   - Tier 1 (high credibility): books, magazines, theses, government reports, white
     papers. Documents from standards bodies (ISO, IEEE, etc.) are classified as
     tier-1 grey literature — a local rule; Garousi's tiers do not list standards
     explicitly.
   - Tier 2 (moderate credibility): annual reports, news articles, presentations,
     videos, Q&A sites, wiki articles.
   - Tier 3 (low credibility): blogs, emails, tweets.
3. Snowballing per Wohlin (2014):
   - Start set formed from initial database search results.
   - Backward snowballing: scan reference lists of included papers.
   - Forward snowballing: find papers citing included papers.
   - Stop rule: "Once no new papers are found in the iterations using both backward
     and forward snowballing, the loop is ended" (Wohlin 2014, §3.3).

For `slr`:
1. Academic databases — name each database.
2. Grey literature may supplement but is not a first-class evidence stream.
3. Snowballing per Wohlin (2014).

For `rapid`:
1. One or a small number of academic databases; optionally limited by date,
   language, or study design.
2. No snowballing — declared deviation (see below).

For `mapping`:
1. Academic databases — name each database.
2. Snowballing per Wohlin (2014).

> *"Which sources will you search? Name the databases. For `mlr`, also name the
> grey-literature routes you will use."*

**Inclusion and exclusion criteria:**
> *"What are the inclusion criteria — which sources will you include? And the
> exclusion criteria — which will you reject?"*

Minimum criteria to record:
1. Language (e.g., English only).
2. Date range (if any).
3. Publication type (peer-reviewed, grey literature tier).
4. Topic relevance to PICOC.

**Rapid declared deviations (record in the protocol if method is `rapid`):**

The following are design choices of this mode; they are not attributed to
Cartaxo et al.:
1. No snowballing.
2. Single-pass screening (title and abstract in one pass, or combined).
3. Confidence ceiling — high confidence is not achievable with simplified
   procedures; stated explicitly as a limitation in the output.

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| "Whatever databases are relevant" | "Name at least one. The search log must record exactly where you searched." |
| Inclusion criteria are circular ("papers that are relevant") | "Relevant how? Give me a property you can check on the title alone." |
| MLR with no grey-literature route named | "MLR treats grey literature as a first-class stream. Which grey-literature sources will you search?" |
| Rapid with snowballing included | "Rapid is configured as no-snowballing in this mode. Record it as a deviation if you want to include it, and state the reason." |

**Satisfied when (OVR-20):** all of the following are recorded in the protocol —
PICOC, search strings, sources, inclusion/exclusion criteria, and review method.
No search may begin until all five are present.

---

## Anchors 3–6 and output — added in later steps

This skeleton covers Opening, Anchor 1, and Anchor 2 only. Status is
`coming_soon`. The following are defined in later implementation steps:

- **Anchor 3 — Search and screening:** execute searches, record the search log,
  apply PRISMA 2020 flow stages (Identification, Screening, Included), screen
  to included studies.
- **Anchor 4 — Quality assessment:** score each included source on the 0–3
  evidence rubric (absent / implied / explicit / traceable), adapted from the
  hve-core ISO 29148 quality gate; mapping from Garousi and Kitchenham quality
  criteria onto 0–3; blocking subset per D5.
- **Anchor 5 — Extraction and synthesis:** extract findings to `INS-NN`
  instruments; synthesise across sources.
- **Anchor 6 — Adoption verdict (`mlr`/`slr`/`rapid`) or Mapping (`mapping`):**
  evidence × Madgicx fit × adoption cost; confidence (high/moderate/low/very
  low); or classification scheme and map for `mapping`.
- **Output template:** metadata (including review method and originating request),
  body sections, PRISMA 2020 flow, Handoff, Appendices (B = `SRC-NN` table,
  C = diagram scripts), Output Schema citing OVR ids, tone guidance.
