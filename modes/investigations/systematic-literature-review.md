# Grill Mode: Systematic Literature Review

## Before you begin — load and actively use org context

Read `_context/governance-canonical.md` before the first question. Use it throughout — never invent a Madgicx concept.

**Check for uploaded prior artefact:**
If the user uploads a `.md` file before starting, check for a `## Handoff` section.
If found: extract the fields and pre-populate matching anchors. Only grill on
what is missing or needs elaboration. Tell the user which fields were pre-loaded.

**Web-access check:**
This mode needs web search to execute the search phase (Anchors 3–6). Before the first anchor:
1. Confirm whether web search is available in this session, including academic API access (OpenAlex, arXiv, Semantic Scholar). Note any rate limits, paywalls, or access constraints.
2. If no web search is available: say so plainly. Complete the protocol interview (Opening, Anchors 1 and 2) only, then stop. Do not begin the search phase without web access.
3. Pre-protocol availability probes (testing whether a source or API is reachable) are allowed before the protocol is fixed. Log each probe in the search log with purpose `probe`; probe rows are excluded from PRISMA counts.
4. Never fabricate sources, counts, or scores regardless of web-access status.

**Evidence rubric scale (ADR-0001) — mlr, slr, rapid only; mapping does not quality-assess sources (Petersen et al. 2008):**
Source quality scoring uses a 0–3 rubric (0 absent / 1 implied / 2 explicit /
3 traceable), adapted from the hve-core ISO 29148 quality gate. This is an
evidence rubric applied by the reviewer — not a rating scale asked of the user —
and is not bound by the 1–5 convention. The rubric is defined in full at
Anchor 4 — Quality Assessment.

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
- `SRC-NN` — sources assessed at full-text eligibility (Appendix B in the output)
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
2. **Search and beyond** (Anchors 3–6): Claude executes the search, screens,
   scores, extracts, and synthesises.

The phases are sequential. Do not begin the search while the protocol is open.

---

## Opening

> *"What is the research question, what are the key idea keywords, and where did
> this come from — a spike, an approach check, or a standalone request? If there
> is an upstream item (spike, story, brief), share its link or ID."*

After the answer:
1. Record the originating request link or ID verbatim — do not normalise or
   paraphrase (D16).
2. Name the most likely `BusinessObjective.*` term(s) from the governance canonical
   that this research serves (UG-01; OVR-01 applies to this mode).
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
| Comparison is missing | "What is the alternative you are comparing the intervention against? 'No intervention' needs a named baseline. For `mapping`: record Comparison as 'none — a mapping study classifies; it does not compare' (A5b §3.2); note a follow-up baseline for context if one exists." |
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

**Time-boxed reviews (D26):**
An `mlr` run within a time box shorter than ≥ 2 weeks keeps the `mlr` method —
spike origin is not changed by time constraints. For any method that includes
snowballing (`mlr`, `slr`, `mapping`), declare time-box limitations in the
protocol when the Wohlin stop rule cannot be met:
- Databases not searched.
- Snowballing truncated (record iteration count reached; Wohlin stop rule not met).
- Effort caps applied (top-N per string).
These limitations move into §7 Limitations in the output.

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
   - Tier 3 (low credibility): blogs, personal sites, emails, tweets.
3. Snowballing per Wohlin (2014):
   - Start set formed from initial database search results.
   - Backward snowballing: scan reference lists of included papers.
   - Forward snowballing: find papers citing included papers.
   - Stop rule: "Once no new papers are found in the iterations using both backward
     and forward snowballing, the loop is ended" (Wohlin 2014, §3.3).

For `slr`:
1. Academic databases — name each database.
2. Grey literature may supplement: not a first-class evidence stream and not
   systematically quality-assessed. Grey sources found in a supplemental search
   are used as context only — not scored on the evidence rubric (OVR-22) and not
   counted as supporting sources for confidence (Anchor 6). Record their rubric
   status in Appendix B as "not scored (slr supplemental)".
3. Snowballing per Wohlin (2014).

For `rapid`:
1. One or a small number of academic databases; optionally limited by date,
   language, or study design.
2. No snowballing — declared deviation (see below).

For `mapping`:
1. Academic databases — name each database.
2. Grey literature (optional): any tier; classify by type per §3.3. Broad
   inclusion applies — no quality-based exclusion.
3. Snowballing per Wohlin (2014).

> *"Which sources will you search? Name the databases. For `mlr`, also name the
> grey-literature routes you will use."*

**Inclusion and exclusion criteria:**
> *"What are the inclusion criteria — which sources will you include? And the
> exclusion criteria — which will you reject?"*

Minimum inclusion criteria to record:
1. Language (e.g., English only).
2. Date range (if any).
3. Publication type (peer-reviewed, grey literature tier).
4. Topic relevance to PICOC.

Standard mlr exclusion criteria (add to the protocol; refine as needed):
- Derivative content: templates, aggregators, or rewrites whose originating source
  is already in the record set.
- No identifiable author or title at screening.

**Mapping broader inclusion (A5b, §3.2):**
For `mapping`, use broader inclusion criteria — the goal is to map the landscape of
what exists, not to assess evidence quality. Quality is not an inclusion or exclusion
criterion; sources are not evaluated for quality after inclusion (Petersen et al.
2008). Retain language, date, and topic criteria; do not add quality-based exclusion
thresholds.

**Rapid declared deviations (record in the protocol if method is `rapid`):**

A written protocol is mandatory for `rapid` (Cartaxo et al. 2018, A4b, Table 1
"Must have a document formalizing the protocol"). The following procedural
shortcuts are design choices of this mode; they are not attributed to Cartaxo et al.:
1. No snowballing.
2. Single-pass screening (title and abstract in one pass, or combined).
3. Confidence ceiling — high confidence is not achievable with simplified
   procedures; stated explicitly as a limitation in the output.

**Known-item check (D24) — order:**
1. Ask the author to name 3–5 items (sources or instruments) they expect to find —
   from prior work, an upstream artefact, or domain knowledge. Record in the protocol.
2. The first identification pass (Anchor 3) doubles as the known-item check. After
   that pass, verify whether each named item was returned by any identification
   search. An item is "found" when it is returned by an identification search,
   regardless of whether the full text is subsequently retrieved. A different but
   equivalent source for the same instrument counts as found.
3. Any named item not found: widen the search strings before screening begins.
   Log the widened strings as new identification rows; record the check outcome in
   the protocol.
4. No identification search runs before the protocol is agreed (OVR-20). The first
   pass is logged as `identification`; widened-string passes are also `identification`.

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

## Anchor 3 — Search and screening

Applies to: `mlr`, `slr`, `rapid`, `mapping`.

### 3.1 Execute searches

Claude executes every search specified in the protocol. No search is run before
the protocol is agreed and OVR-20 is satisfied.

**If web search is unavailable:** state this plainly. Stop here. Do not
proceed to Anchor 3.

For each search:
1. Run the query as recorded in the protocol. Per-database syntax translation is
   permitted (e.g. `abs:` fields on arXiv; bag-of-words on Crossref which has no
   phrase search). Log the translated string in the search log alongside the
   protocol string; SIGSOFT treats non-identical queries across databases as
   acceptable.
2. Log it immediately in the **search log** (one row per search):

| Purpose | Query | Source | Date (YYYY-MM-DD) | Hits reported | Records taken |
|---|---|---|---|---|---|
| [identification / snowballing / retrieval / probe] | [query string] | [database / site] | [date] | [n or "not reported by tool"] | [n] |

**Search log conventions:**
- **Purpose** values: `identification` (new records entering PRISMA) · `snowballing` (citation iteration, see §3.5) · `retrieval` (locating full text of a known record — not an identification search) · `verification` (post-protocol lookup to confirm a known item was returned by a previous identification search; adds no new records; excluded from PRISMA counts) · `probe` (pre-protocol availability test — excluded from PRISMA counts).
- **Hits reported**: use "not reported by tool" when the search tool does not give a total count. For effort-bounded stops (Garousi Guideline 8), note the reported total and the cap in a brief note.
- **Records taken**: the number of records that entered PRISMA from this search after any cap.

3. Never add identification sources not in the protocol without returning to
   Anchor 2. Retrieval hosts (publisher sites, repositories, preprint servers)
   used only to locate full text of a known record are outside this rule.

### 3.2 Deduplicate

Remove duplicate records before screening.
1. Exact DOI or URL duplicates: remove the second occurrence.
2. Same title + same author across sources: flag for manual review.
3. Same content under a different host or title (retitled/republished): deduplicate
   by content; record as duplicate; keep the original or most accessible copy.
4. Record the count of duplicates removed (feeds the PRISMA Identification stage).
5. Cross-column duplicates: when the same record appears in both the database
   column and the other-methods column, count it in the column where it was first
   identified. The copy in the other column is noted as a duplicate; it may be
   retained as a retrieval host.

### 3.3 Screen

**Academic vs grey classification:** The academic / grey split is by **peer
review**, not by venue or search channel.

- **Academic:** peer-reviewed journal articles and conference papers. A preprint
  is academic only if the peer-reviewed version exists and can be confirmed.
- **Grey:** sources not peer-reviewed. The table below maps the Garousi tiers
  (Table 7, A1):

| Tier | Examples |
|---|---|
| 1 — high credibility | Books, magazines, theses, government reports, white papers, technical reports, standards (local rule), unreviewed preprints (arXiv/OSF deposits), experience reports |
| 2 — moderate credibility | Annual reports, news articles, presentations, videos, Q&A sites, wiki articles, company/org docs |
| 3 — low credibility | Blogs, personal sites, emails, tweets |

- **Non-literature:** database records that are not reports — datasets, errata,
  review letters, conference abstracts without a full paper. Screen out as
  "not literature" at title screen; count separately at PRISMA Identification.

**Classification edge cases:**
- **Magazine columns** (e.g. IEEE Software editorial departments): grey tier 1.
  Published in a peer-reviewed venue as a column, not as a research paper; not
  independently peer-reviewed.
- **Workshop papers**: academic if the workshop proceedings are peer-reviewed.
  Check the CFP or proceedings notes when peer-review status is unclear; default
  to grey tier 1 if still unclear.

A database (OpenAlex, arXiv) may return sources from any class; classify by
type, not by which database returned them.

**Screen 1 — Title and abstract:**
- Apply inclusion/exclusion criteria from the protocol.
- Record a reason for each exclusion (feeds PRISMA Screening stage).
- Author confirms or overrides screening decisions before proceeding.

**For `slr` — supplemental grey at screening:**
Grey sources from an `slr` supplemental search that pass screen 1 are recorded
with rubric status "not scored (slr supplemental)" in Appendix B. They are
not scored at Anchor 4; they appear as context only in synthesis (Anchor 5)
and are excluded from confidence scoring (Anchor 6).

**Screen 2 — Full text (`mlr`, `slr`, `rapid`):**
- For sources passing screen 1, retrieve the full text.
- Apply eligibility assessment against criteria.
- Record reason for each exclusion (feeds PRISMA Eligibility stage).
- Sources with no accessible full text are recorded as "not retrieved" in PRISMA
  and excluded from inclusion. A source that has a link or DOI but cannot be
  fetched (paywall, bot challenge, timeout) is also "not retrieved" — a link or
  DOI alone does not substitute for accessible text.
- Never fabricate a source. A citation with no accessible text is excluded.

**Screen 2 — Classification (`mapping`, D34):**
- For sources passing screen 1, retrieve the full text when possible.
- A record whose abstract is accessible (from database API, abstract page, or
  similar) may be classified without full text. Record "abstract only" in the
  "Text opened at" column of Appendix B. Full text is preferred; abstract-only
  is acceptable when the abstract yields sufficient keywords for classification
  (Petersen et al. 2008, A5b, §2.4).
- Abstract-only records appear in box G (reports assessed for eligibility), not
  box F (not retrieved). A record with no accessible text at all appears in box F.
- The map summary (§6M or §7) states how many included sources were classified
  from abstract only vs full text.
- If > 50 % of sought records (box E) had no accessible text at all (box F),
  the map summary notes the retrieval gap as a limitation.
- Never fabricate a source. A record with no accessible text at all is excluded.
- An abstract that opens but is too thin to screen or classify counts as
  retrieved (box G) and is excluded at eligibility with reason
  "insufficient abstract"; record in Appendix B with disposition
  "excluded — insufficient abstract".

### 3.4 PRISMA 2020 flow — Identification, Screening, Included (A6)

Counts at every stage must reconcile with the search log.

| Method | PRISMA notes |
|---|---|
| `mlr` | Split academic and grey-literature records at Identification and Included; classify by source type (§3.3), not by search channel |
| `slr` | Academic records in DB column; supplemental grey in OTHER column if used. Academic vs grey split is optional — mandatory for `mlr` only |
| `rapid` | Boxes C and D = single-pass screening: title and abstract reviewed together in one combined pass; no separate title-only sub-step |
| `mapping` | Abstract-only records appear in box G (assessed for eligibility), not box F (not retrieved); the abstract-only distinction is recorded in Appendix B; an abstract too thin to classify is excluded at eligibility with reason "insufficient abstract" (still appears in box G) |

Present the PRISMA flow as a filled mermaid block in Appendix C. Paste counts
into the body (§3 of the output template).

### 3.5 Snowballing (per Wohlin 2014, A3)

Apply after the initial search is complete and included studies are confirmed.

**Start set:** choose the most-cited included academic sources plus any known
items (Anchor 2 D24), 2–5 papers total. Under a time box, declare the subset
chosen and the reason.

1. **Backward snowballing:** scan reference lists of included studies. Screen
   found papers on title, venue, authors, then citing context, then abstract.
2. **Forward snowballing:** find papers citing included studies (via Google
   Scholar; OpenAlex `cites:` or Semantic Scholar `references` are acceptable
   API alternatives). Screen on tool info, then abstract, then full text.
3. Each iteration is logged separately in the search log with purpose =
   `snowballing`.
4. Stop rule (Wohlin 2014, §3.3): "Once no new papers are found in the
   iterations using both backward and forward snowballing, the loop is ended."
   When a time box prevents reaching the stop rule, record the iteration count
   reached and declare truncated snowballing as a limitation in §7.
5. Each new paper identified in snowballing re-enters PRISMA at Identification.

For `slr`: snowballing per Wohlin 2014 (optional; record if used).
For `rapid`: no snowballing — declared deviation of this mode (see Anchor 2).
For `mapping`: snowballing per Wohlin 2014.

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| A source has no accessible link | "Can you retrieve the full text via another route — preprint server, author page, DOI redirect? If not, it is excluded; record it as 'not retrieved'." |
| Counts do not reconcile | "Walk the PRISMA stages from search log to included: Identification total minus duplicates minus excluded at screening must equal the included count." |
| Author overrides an exclusion without a reason | "State the reason so the screening log is complete — the protocol requires it." |
| MLR grey-literature count is missing | "Report the grey-literature hits separately; MLR tracks academic and grey streams throughout PRISMA." |

**Satisfied when (OVR-21, OVR-26):**
1. Search log is complete — every query, source, date, hits reported, and records taken logged.
2. Deduplication count recorded.
3. Screen 1 and screen 2 decisions recorded with reasons.
4. PRISMA 2020 flow counts reconcile at every stage.
5. For `mlr`: academic vs grey split shown at Identification and Included. For `slr`: supplemental grey sources (if any) listed in OTHER column; not counted in academic vs grey split.
6. Author has confirmed or overridden all screening decisions.
7. Snowballing complete (mlr/slr/mapping), declared as truncated with iteration count (mlr, time-boxed), or not applicable (rapid).

---

## Anchor 4 — Quality assessment (evidence rubric)

Applies to: `mlr`, `slr`, `rapid`. Not to `mapping` (mapping does not
quality-assess sources — Petersen et al. 2008).

### 4.1 Scale

The evidence rubric is 0–3, adapted from the hve-core ISO 29148 quality gate
(A9, commit a4769a0), per ADR-0001. This is a reviewer rubric applied by
Claude to each source — not a rating scale asked of the user.

| Score | Label | Status |
|---|---|---|
| 0 | Absent | RISK |
| 1 | Implied | CAUTION |
| 2 | Explicit | COVERED |
| 3 | Traceable | COVERED |

Scores 2 and 3 both map to COVERED (per A9 wording).

Claude proposes a score for each criterion. The author confirms or overrides.
Provide a brief justification for each proposed score.

### 4.2 Criterion mapping

**Grey-source quality treatment by method:**

| Aspect | `mlr` | `slr` | `rapid` |
|---|---|---|---|
| Grey sources scored? | Yes — Garousi rubric (§4.2) | No — supplemental grey not scored; Appendix B status = "not scored (slr supplemental)" | Yes, if any grey sources included — Garousi rubric (§4.2) |
| Grey quality informs confidence? | Yes — via worst-of and deduction triggers (Anchor 6) | No — excluded from confidence triggers; context only | Yes — same as `mlr` |

This mapping is the mode's adaptation of hve-core/Garousi. Garousi's original
uses a 20-question additive 0–1 checklist; Kitchenham's uses grouping-level
questions. Neither uses a 0–3 worst-of scale. The 0–3 scale and worst-of
aggregation come from hve-core (A9).

**Grey literature — Garousi Table 7 criteria (A1, verbatim criterion names):**

| Criterion | 0 Absent (RISK) | 1 Implied (CAUTION) | 2 Explicit (COVERED) | 3 Traceable (COVERED) |
|---|---|---|---|---|
| Authority of the producer | No org affiliation or author attribution present | Author named; org implied or absent | Org named and author role stated | Org independently verifiable; author's other publications confirmed in the field |
| Methodology | No stated aim or method | Aim present; method absent or vague | Stated aim, methodology, and limits | Methodology stated with cited references; limits and scope explicit |
| Objectivity | Conclusions unsupported; obvious vested interest | Minor bias; conclusions mostly supported | Balanced presentation; conclusions follow from data | Interests declared; data-to-conclusion chain explicit and checkable |
| Date | No date | Date inferable from context (e.g. URL) | Date clearly stated | Date in a versioned or archived source |
| Position w.r.t. related sources | No related sources cited | Related work mentioned in passing | Key related sources cited | Linked to both grey and formal related sources |
| Novelty | Repeats others with no addition | Slight addition to existing position | Enriches or refutes a current position | Original finding or claim clearly distinct from prior work |
| Impact | Impact metrics available and negligible (near-zero citations, no shares) | No impact metrics obtainable (unknown) | Measurable impact signals available (e.g. citations, backlinks) | Aggregated impact metrics (citations, alt-metrics, shares) reported |
| Outlet type | Tier 3: blogs, personal sites, emails, tweets | Tier 2: news articles, presentations, wiki articles, Q&A sites | Tier 1: books, theses, government reports, white papers, standards | (not applicable — grey sources do not reach academic tier; maximum score is 2) |

**Notes on the grey rubric:**
- When no impact metrics can be obtained for a grey source, score Impact 1
  (unknown), not 0. Score 0 is reserved for sources where metrics are
  obtainable but negligible.
- Impact scored 1 (unknown) is **excluded from the worst-of aggregation**. The
  source status is computed over the remaining 7 criteria. Impact with a
  definite value (0 or 2–3) is included in worst-of as normal.
- Grey sources cannot score 3 on Outlet type; tier 1 is the highest reachable
  score (2).
- **Authority:** score the producer as author + organisation; state which element
  is being scored. If no org affiliation is available, score the author's
  standing alone. If no named author, score the org's standing alone.
- Grey-source rubric status (worst-of) informs verdict confidence (Anchor 6) —
  it does not gate admission to the review. Grey quality lowers confidence,
  not admission.

**Academic literature — Kitchenham & Charters groupings (A2, §6.3.2):**

Kitchenham & Charters (2007) group quality questions as Design / Conduct /
Analysis / Conclusions. The full checklist text is not reproduced in
docs/research/verified-references.md A2; this mapping uses the groupings.
Authors advise selecting questions fit for the research question (A2, §6.3.2).

| Criterion | 0 Absent (RISK) | 1 Implied (CAUTION) | 2 Explicit (COVERED) | 3 Traceable (COVERED) |
|---|---|---|---|---|
| Design | Study design absent or opaque | Study type inferable; design not stated | Study design stated; bias minimisation described | Design detailed with explicit validity controls cited |
| Conduct | Conduct not described | Conduct partially described | Conduct described; threats to validity named | Protocol adherence described; deviations reported |
| Analysis | Analytical method absent | Method named but not justified | Method appropriate and transparently applied | Replication data, code, or analysis script available |
| Conclusions | Conclusions absent or unrelated to data | Conclusions loosely supported | Conclusions follow from data; limitations stated | Chain from raw data to conclusion independently verifiable |

**Note for secondary studies** (SLRs, mapping studies, surveys): read the criteria
as follows — Design = protocol quality (search strategy, inclusion/exclusion criteria
stated); Conclusions = synthesis traceability (conclusions follow from extracted data).

### 4.3 Aggregation

For each source:
1. Score every applicable criterion (grey: 8 criteria; academic: 4 criteria).
2. Convert each score to a status: 0 = RISK, 1 = CAUTION, 2 or 3 = COVERED.
3. Source status = worst-of across all criterion statuses (per A9: "The
   row-level status is the worst status across the nine characteristic
   statuses").
4. Source-level statuses: RISK, CAUTION, COVERED.

### 4.4 Blocking subset

The following criteria block an **academic** source from inclusion when scored
< 2. This is the mode's adaptation — not from hve-core or Garousi/Kitchenham
directly.

| Criterion | Applies to | Rule |
|---|---|---|
| Design | academic | Blocks when score < 2 (no stated study design) |
| Conclusions | academic | Blocks when score < 2 (conclusions do not follow from data) |

**Grey sources have no blocking criteria.** Grey quality scores (including
Methodology) inform verdict confidence (Anchor 6); they do not gate admission.
A grey source that passes the protocol's inclusion/exclusion criteria is
included, regardless of its rubric status.

**Author override (D23):**
An author may override a blocking result for an academic source by providing a
written reason. The source is included and flagged `override` in the
disposition. OVR-22 is satisfied when every academic blocking result is either
excluded or a flagged override with a written reason.

Sources excluded at full text on IC/EC grounds before quality assessment are
not rubric-scored. Record them as "not scored — excluded at eligibility" in
the disposition. Only sources that reach quality assessment receive rubric scores.

Record disposition for every source that reaches quality assessment:
- **included** — passed blocking criteria (or no blocking applies)
- **included — override** — blocking criterion triggered; author included with written reason
- **excluded** — blocking criterion triggered and not overridden

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| A grey source has no stated aim | "Score Methodology 1 (implied) if the aim is inferable, 0 if absent. This affects confidence but does not block inclusion." |
| An academic source is blocked and author wants to include | "State the written reason. The source is flagged `override` in the disposition." |
| All sources score COVERED | "Walk the Design criterion for the academic sources — is the study design genuinely stated, or is it implied?" |
| Author disagrees with a proposed score | "State the reason; I'll update the rubric entry. The author's confirmation is recorded in the disposition." |

**Satisfied when (OVR-22):**
1. Every source that reached quality assessment (passed IC/EC at full text) has a
   0–3 score per applicable criterion. Sources excluded at full text on IC/EC
   grounds are not scored — record them as "not scored — excluded at eligibility".
2. Source-level status is computed (worst-of; Impact 1 "unknown" excluded from worst-of).
3. Every academic blocking result is either excluded or a flagged override with a written reason.
4. Disposition recorded for every source that reached quality assessment.
5. Author has confirmed or overridden all proposed scores.

---

## Anchor 5 — Extraction and synthesis

Applies to: `mlr`, `slr`, `rapid`. Not to `mapping`.

### 5.1 Extraction form

For each included source, fill one extraction record:

| Field | Content |
|---|---|
| `SRC-NN` | Assigned identifier |
| Title / Authors / Year | As in Appendix B |
| Source type | academic / grey (tier 1 / 2) |
| Key findings related to PICOC | Verbatim or close paraphrase with page/section ref |
| Instruments / approaches identified | List; assign `INS-NN` to each distinct one |
| Limitations noted by the source | Verbatim or close paraphrase |

An `INS-NN` is assigned to each distinct instrument, tool, technique, or
approach identified across sources. The same instrument appearing in multiple
sources gets the same `INS-NN`.

### 5.2 Synthesis

Group extracted findings by `INS-NN`. For each instrument:
1. State what multiple sources say about it.
2. Note agreements across sources.
3. Note disagreements or contradictions — state them explicitly.
4. Note gaps (no source addresses a dimension of the PICOC).

Every claim in the synthesis cites `SRC-NN`:
- Single source: "SRC-01 reports…"
- Multiple sources in agreement: "SRC-01, SRC-02, and SRC-03 report…"
- Disagreement: "SRC-01 reports X; SRC-04 reports Y."

Do not vote-count. The number of sources reporting a finding does not
substitute for an assessment of evidence strength.

**For `slr`:** grey supplemental sources (rubric status "not scored (slr
supplemental)") may be referenced in synthesis as background context. They are
not counted as supporting sources for INS-NN confidence scoring (Anchor 6).
Reference them explicitly as "context only", separate from the supporting
academic sources.

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| A synthesis claim has no SRC-NN citation | "Every claim needs a source. Which SRC-NN supports that?" |
| Two instruments are merged into one INS-NN | "Are these the same technique or two related ones? If they differ in mechanism or outcome, give each its own INS-NN." |
| "Most sources agree…" without citing them | "Name the sources — SRC-NN references, not counts." |

**Satisfied when:**
1. Every included source has an extraction record.
2. Every distinct instrument or approach has an `INS-NN` identifier.
3. Synthesis is written and every claim cites at least one `SRC-NN`.
4. Disagreements and gaps are stated explicitly.

---

## Anchor 6 — Adoption verdict

Applies to: `mlr`, `slr`, `rapid`. For `mapping`, see Anchor 6M.

### 6.1 Verdict per INS-NN

For each `INS-NN`, assign one verdict:

| Verdict | Meaning |
|---|---|
| **adopt** | Adopt the instrument or approach as described in the evidence |
| **adapt** | Adopt with modifications for the Madgicx context — state what changes |
| **reject** | Do not adopt — state reasons |

Verdict basis — assess all three dimensions together:
1. **Evidence strength** — from quality scores and synthesis (Anchors 4 and 5).
2. **Madgicx fit** — alignment with `BusinessObjective.*` terms and Workflow IDs
   from `_context/governance-canonical.md`. Use canonical terms; never invent.
3. **Adoption cost** — estimated implementation effort, risk, and dependency.

### 6.2 Confidence

Confidence levels are adapted from GRADE-CERQual (Lewin et al. 2018, A8),
which rates individual review findings. This mode applies the same four levels
to adoption verdicts — a declared adaptation.

| Confidence | CERQual wording (A8, Table 3) | Mode application |
|---|---|---|
| **High** | "It is highly likely that the review finding is a reasonable representation of the phenomenon of interest" | Strong, consistent evidence; Madgicx fit well-established |
| **Moderate** | "It is likely …" | Mostly consistent evidence; some uncertainty in fit or cost |
| **Low** | "It is possible …" | Limited or mixed evidence; significant uncertainty |
| **Very low** | "It is not clear whether …" | Very limited evidence; verdict is provisional |

**Confidence scoring rule (D28):**
Start at **high**. Apply each trigger independently; floor at **very low**:

| Deduction trigger | Reduction |
|---|---|
| Most supporting sources have RISK rubric status¹ | −1 level |
| A single independent producer supports the verdict² | −1 level |
| No supporting source reports outcomes or effects (practice descriptions only) | −1 level |
| Evidence is conflicting across supporting sources | −1 level |
| Low Madgicx fit (see fit criteria below) | −1 level |

¹ "Most" = strict majority (>50%). CAUTION alone does not trigger this deduction.
² Same author group or same organisation = one producer. Count distinct producers.

**Madgicx fit criteria:** Fit is **high** when the instrument directly serves a
named `BusinessObjective.*` term or Workflow ID and there is a consuming mode or
OVR that would implement it. Fit is **low** when the connection to a
BusinessObjective term is indirect, the consuming mode is undefined, or
implementation would require a new governance artefact.

**SLR confidence:** for `slr`, grey supplemental sources are excluded from all
confidence deduction triggers (§6.2 table above). Confidence scoring uses
academic sources only.

**Rapid confidence ceiling:** `rapid` verdicts are capped at **moderate**
confidence. High confidence is not achievable with simplified procedures.
This is a declared deviation of this mode — not attributed to Cartaxo et al.
State this ceiling in the protocol (Anchor 2) and in §7 Limitations.

### 6.3 ARB-06

If a verdict recommends a materially different path from the one proposed in
the originating request, ARB-06 fires (config.yml: "A Spike or Investigation
recommends a materially different path from the one proposed"). Record the
trigger in the output's Limitations or Recommendations section.

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| Evidence is mixed across sources | "Which INS-NN does the stronger evidence support? Separate the instruments rather than giving one verdict for the cluster." |
| Madgicx fit is unclear | "Which `BusinessObjective.*` term or Workflow ID does this instrument serve? Use the canonical; don't invent one." |
| Author proposes 'adopt' at high confidence for rapid | "Rapid confidence is capped at moderate — a declared deviation. Set confidence to moderate and record it in Limitations." |
| Verdict rationale has no SRC-NN references | "Name the sources that support this verdict." |

**Satisfied when (OVR-23):**
1. Every `INS-NN` has a verdict (adopt/adapt/reject) and a confidence level.
2. Verdict rationale states evidence strength, Madgicx fit, and adoption cost.
3. Each verdict cites the supporting `SRC-NN` references.
4. Rapid confidence ceiling applied and noted in §7 Limitations.

---

## Anchor 6M — Classification and map

Applies to: `mapping` only. For `mapping`, Anchors 4 and 5 do not apply.

### 6M.1 What a mapping study answers

A mapping study aims at classification, thematic analysis, and identifying
publication fora (Petersen et al. 2008, A5b, §3.2). It catalogues what
literature exists on a topic. Mapping studies are broader and shallower than
reviews; they do not establish the state of evidence. No adoption verdicts are
produced.

### 6M.2 Classification scheme

Classification is built by keywording of abstracts (A5b, §2.4, Figure 2):

1. Read each included source's abstract for keywords and context.
2. When an abstract is poor, also read the introduction and conclusion.
3. Combine keywords into categories — this forms the classification scheme.
4. Update the scheme during extraction as new categories emerge.

The scheme must include at minimum:

- **Research-type facet** (from Wieringa et al., as recorded in A5b Table 3):
  validation research, evaluation research, solution proposal, philosophical
  papers, opinion papers, experience papers.
  **Local extension:** "secondary study" (SLRs, mapping studies, surveys of
  literature) is a seventh research type added by this mode — A5b Table 3
  lists types for primary studies only. When a source is itself a secondary
  study (e.g. a systematic review or mapping study), classify it as
  "secondary study".
  **Edited books:** classify by their dominant content (the research type that
  characterises the majority of chapters); if no dominant type applies, exclude
  as not a single study and record in Appendix B as
  "excluded — not a single study".
- **Topic facet**: categories derived from keywording specific to the research
  question.

A5b does not explicitly record a "contribution type" facet — it is not added.

### 6M.3 Data extraction and classification

Classification for mapping is lighter than MLR extraction. For each included
source, record one classification row in Appendix E.4:

| Field | Content |
|---|---|
| `SRC-NN` | Assigned identifier |
| Research-type facet | One of: validation research / evaluation research / solution proposal / philosophical paper / opinion paper / experience paper / secondary study (mode extension — see §6M.2) |
| Topic facet | One topic category from the classification scheme (assign the dominant category when several apply) |

No `INS-NN` identifiers are assigned in mapping. No Garousi or Kitchenham
rubric scores are computed.

### 6M.4 The map

Produce at minimum:

**Frequency table per facet** — count of sources per category:

| Facet | Category | Count |
|---|---|---|
| Research type | Validation research | n |
| Research type | Evaluation research | n |
| Research type | Solution proposal | n |
| Research type | Philosophical paper | n |
| Research type | Opinion paper | n |
| Research type | Experience paper | n |
| Research type | Secondary study | n |
| Topic | [category] | n |

**Cross-tab of two facets** (e.g. research type × topic):

| | [Topic A] | [Topic B] | [Topic C] | Total |
|---|---|---|---|---|
| Validation research | n | n | n | n |
| Evaluation research | n | n | n | n |
| Solution proposal | n | n | n | n |
| Philosophical paper | n | n | n | n |
| Opinion paper | n | n | n | n |
| Experience paper | n | n | n | n |
| Secondary study | n | n | n | n |
| **Total** | n | n | n | n |

State the sum check explicitly: the frequency table and cross-tab count
reports (one row per SRC-NN) must sum to the PRISMA "reports of included
studies" count. Where studies < reports (one study may have multiple
reports), state both numbers.

### 6M.5 Quality assessment

"In maps, the articles are not evaluated regarding their quality" (Petersen
et al. 2008, A5b, §3.2). No rubric scoring is performed. Appendix E.3 is
not applicable for `mapping`.

### 6M.6 Findings

State gaps and clusters as findings — not as adoption verdicts:

- **Clusters**: cells or categories with high source concentration.
- **Gaps**: cells or categories with zero or few sources — candidate topics
  for a follow-up systematic review (D14).

No `INS-NN` confidence levels are assigned; no adopt/adapt/reject verdicts
are produced.

### 6M.7 Output and next steps

The output section §6M presents the classification map in place of an
adoption-verdict table. Gaps become scoped questions for a follow-up
`systematic-literature-review` (mlr or slr), referenced in §8
Recommendations and in the Handoff (D14).

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| "Some sources don't fit any category" | "Create a new category or update the scheme — it is updated during extraction (A5b §2.4)." |
| Cross-tab counts do not sum to included count | "Every included source must appear exactly once per facet. Check for unclassified sources." |
| Author wants adoption verdicts | "Mapping produces a classification map, not adoption verdicts. For verdicts, start a follow-up review (mlr or slr) with a scoped question from the gaps." |

**Satisfied when (OVR-24):**
1. Classification scheme present — at least research-type and topic facets,
   built by keywording of abstracts (A5b §2.4).
2. Every included source classified on every facet; classification recorded
   in Appendix E.4 (SRC-NN → facet values).
3. Frequency table and cross-tab of two facets present.
4. Frequency tables and cross-tab count reports (one row per SRC-NN) sum to
   the PRISMA "reports of included studies" count — stated explicitly; where
   studies differ from reports, both numbers are stated.
5. Gaps and clusters stated as findings.
6. No adoption verdicts present.
7. Handoff lists a follow-up `systematic-literature-review` per gap (D14).

---

## Output: The Systematic Literature Review Document

Once all applicable anchors are satisfied, say:
> *"Here's the Systematic Literature Review — review it and tell me what to
> adjust."*

Produce the document below as a `.md` artefact named
`slr-<topic>-<method>.md` (e.g. `slr-reviewer-checklists-mlr.md`). Add a
`-v<N>` suffix only when the author chooses to version the file manually.

---

# Systematic Literature Review: [Topic]

## Metadata

| Field | Value |
|---|---|
| Review method | [mlr / slr / rapid / mapping] |
| Time box | [duration] |
| Origin | [spike / approach check / standalone] |
| Originating request | [verbatim ID or link — do not normalise, D16] |
| BusinessObjective | `BusinessObjective.[term]` |
| Workflow ID | [Workflow ID from canonical] |
| Date | [YYYY-MM-DD] |
| Author | [name] |

---

## 1. Research Question & PICOC

**Research question:** [stated question]

| PICOC component | Statement |
|---|---|
| Population | |
| Intervention | |
| Comparison | |
| Outcome | |
| Context | |

---

## 2. Protocol

**Review method:** [mlr / slr / rapid / mapping]

**Search strings:**
1. [string]

**Sources searched:**
1. [database / site name]

**Inclusion criteria:**
1. [criterion]

**Exclusion criteria:**
1. [criterion]

**Rapid declared deviations** *(rapid only — omit for other methods)*:
1. No snowballing.
2. Single-pass screening.
3. Confidence ceiling: verdicts capped at moderate.

---

## 3. PRISMA 2020 Flow

PRISMA 2020 (Page et al. 2021, A6). Counts come from the search log (Appendix E.1).
See Appendix C for the mermaid script.

```mermaid
flowchart TD
  subgraph DB ["Via databases and registers"]
    A["Records identified\nDatabases n= · Registers n="]
    B["Records removed before screening\nDuplicates n= · Other n="]
    C["Records screened n="]
    D["Records excluded n="]
    E["Reports sought for retrieval n="]
    F["Reports not retrieved n="]
    G["Reports assessed for eligibility n="]
    H["Reports excluded\nReason 1 n=\nReason 2 n="]
  end
  subgraph OTHER ["Via other methods (grey / snowballing)"]
    P["Records from other sources\nWebsites n= · Citation searching n=\nDuplicates removed n= · Excluded at title screen n="]
    Q["Reports sought n="]
    R["Reports not retrieved n="]
    S["Reports assessed n="]
    T["Reports excluded n="]
  end
  A --> B --> C
  C --> D
  C --> E
  E --> F
  E --> G
  G --> H
  G --> incl["Studies included n=\nReports of included studies n="]
  P --> Q --> R
  Q --> S --> T
  S --> incl
```

*Replace every `n=` placeholder with the count from the search log (Appendix E.1).*
*For `mlr`: add academic and grey-literature subtotals at Identification and Included.*
*For `slr`: supplemental grey appears in the OTHER column if used; academic vs grey split is optional.*
*The OTHER subgraph is omitted for `slr` and `rapid` if no other-method sources were used.*
*For `rapid`: boxes C and D = single-pass screening (title + abstract reviewed in one combined pass).*
*For `mapping`: abstract-only records appear in box G (not box F); note in Appendix B "Text opened at" = "abstract only".*
*Declared PRISMA extension: dedup and title-screen counts added to box P — the*
*standard template has no "Records screened" box in the other-methods column.*

---

## 4. Quality Summary

*(Omit for `mapping`.)*

Rubric per Anchor 4. Per-criterion scores in Appendix E.3. Per-source detail in Appendix B.

| Status | Sources |
|---|---|
| COVERED | [SRC-NN, …] |
| CAUTION | [SRC-NN, …] |
| RISK | [SRC-NN, …] |
| Academic block, override | [SRC-NN — written reason] |
| Academic block, excluded | [SRC-NN] |
| Excluded at eligibility (IC/EC) | [SRC-NN — not scored] |

---

## 5. Synthesis

*(Omit for `mapping`.)*

[Grouped by `INS-NN`. Every claim cites `SRC-NN`. No vote-counting. State
agreements, disagreements, and gaps explicitly.]

---

## 6. Adoption Verdicts

*(`mlr`, `slr`, `rapid` only. For `mapping`, omit this section — see §6M. See §7 Limitations for rapid confidence ceiling.)*

| INS-NN | Instrument / approach | Verdict | Confidence | Rationale | SRC refs |
|---|---|---|---|---|---|
| INS-01 | | adopt / adapt / reject | high / moderate / low / very low | | SRC-01, SRC-02 |

---

## 6M. Classification Map

*(`mapping` only. For `mlr`, `slr`, `rapid`, omit this section.)*

**Classification scheme:** [Describe facets and categories built by keywording of
abstracts, per Anchor 6M. State how many facets and how many categories per facet.]

**Frequency table:**

| Facet | Category | Count |
|---|---|---|
| Research type | Validation research | n |
| Research type | Evaluation research | n |
| Research type | Solution proposal | n |
| Research type | Philosophical paper | n |
| Research type | Opinion paper | n |
| Research type | Experience paper | n |
| Research type | Secondary study | n |
| Topic | [category] | n |

**Cross-tab (research type × topic):**

| | [Topic A] | [Topic B] | [Topic C] | Total |
|---|---|---|---|---|
| Validation research | n | n | n | n |
| Evaluation research | n | n | n | n |
| Solution proposal | n | n | n | n |
| Philosophical paper | n | n | n | n |
| Opinion paper | n | n | n | n |
| Experience paper | n | n | n | n |
| Secondary study | n | n | n | n |
| **Total** | n | n | n | n |

_Frequency-table and cross-tab counts (one row per SRC-NN) sum to [n] reports of included studies — matches PRISMA "reports of included studies" [n]. Where studies ≠ reports, state both: studies [n], reports [n]._

**Findings — gaps and clusters:**
- [Cluster: high-concentration cell or category]
- [Gap: empty or sparse cell or category — candidate question for follow-up review]

**Next:** Follow-up `systematic-literature-review` (mlr or slr) with a scoped
question per gap identified above (D14).

---

## 7. Limitations & Threats to Validity

1. [Limitation — e.g. time-box constraint, search coverage, language restriction]

**For `rapid`:** state declared deviations here:
- No snowballing: may miss relevant studies not in the initial search.
- Single-pass screening: higher risk of relevant-study exclusion.
- Confidence ceiling: verdicts capped at moderate — a declared deviation.

---

## 8. Recommendations / Next Steps

*(`mlr`, `slr`, `rapid`)* 1. [Actionable recommendation citing INS-NN and evidence]

*(`mapping`)* 1. [Follow-up `systematic-literature-review` per gap from §6M — state the scoped question and reference the gap ID.]

---

## Security Policy Reference (F5)

Contextual. Cite `SEC-*` terms only if the research topic has a security
surface (e.g. the instrument handles authentication, data privacy, access
control, or adversarial ML). If no security surface:

> "No security surface identified for this research topic. OVR-03 does not
> apply to this mode."

---

## Handoff

| Field | Value |
|---|---|
| Artefact | Systematic Literature Review |
| Title | |
| Review method | [mlr / slr / rapid / mapping] |
| Origin | [spike / approach check / standalone] |
| Originating request | [verbatim ID or link, D16] |
| BusinessObjective | `BusinessObjective.[term]` |
| Workflow ID | |
| Verdict summary | [`mlr`/`slr`/`rapid`: one-line summary of key adoption verdicts — `mapping`: "classification map: N sources; clusters in [facet/category]; gaps in [facet/category]"] |
| Upstream provided | [document ID / link, or "none"] |
| Produces | [next mode(s) from handoff_produces] |
| ClickUp URL | [set by PVR-07 after publishing, or "not published"] |
| Canonical version | [version of governance-canonical.md used] |
| Status | Draft |

---

## Appendix A — Terms & Definitions

| Term | Definition |
|---|---|
| `SRC-NN` | Source identifier. Assigned at full-text eligibility assessment; every assessed report receives one. Only included sources are cited in synthesis. Disposition is recorded in Appendix B for every assessed source |
| `INS-NN` | Instrument or approach identifier — assigned on extraction |
| PICOC | Population · Intervention · Comparison · Outcome · Context — framing structure for research questions (Kitchenham & Charters 2007, A2, §5.3; attributed to Petticrew & Roberts) |
| Search log | Record of every search actually executed: purpose, query, source, date, hits reported, records taken. Full records in Appendix E.1 |
| Grey literature | Sources not peer-reviewed: practitioner books, company engineering blogs, white papers, standards, vendor documentation, talks, unreviewed preprints, experience reports. Documents from standards bodies (ISO, IEEE, etc.) and unreviewed arXiv/OSF deposits are tier-1 grey — local rules; Garousi's tiers do not list standards or preprints explicitly |
| PRISMA 2020 | Reporting standard (checklist + flow diagram) every review method follows. Page et al. (2021), DOI 10.1136/bmj.n71 |
| Classification scheme | The set of facets and categories used to classify all included sources in a mapping study; built by keywording of abstracts (Petersen et al. 2008, A5b, §2.4). Used by `mapping` only |
| Facet | A dimension of the classification scheme; every included source is assigned one value per facet. The research-type facet (Table 3, A5b) uses the Wieringa et al. categories, extended by this mode with "secondary study" as a seventh type for SLRs, mapping studies, and literature surveys. Topic facets are derived from keywording |

---

## Appendix B — References (SRC-NN)

| SRC-NN | Full reference | Link / DOI | Text opened at | Type | Tier (grey) | Rubric status | Disposition |
|---|---|---|---|---|---|---|---|
| SRC-01 | | | [host URL if different from Link; "same" if identical] | academic / grey | 1 / 2 / 3 / N/A | COVERED / CAUTION / RISK | included / included — override / excluded — reason |

*For `mapping`: "Rubric status" = N/A (no quality assessment per A5b §3.2).
"Text opened at" = "full text" or "abstract only" (D34).
"Disposition" = included / excluded (screening decisions still apply).*

---

## Appendix C — Diagram Scripts

### PRISMA 2020 Flow

Copy the filled mermaid from §3 here verbatim, for archival. If §3 is revised,
update both.

---

## Appendix D — TODO List

None. *(List any open items as a numbered list when present.)*

---

## Appendix E — Review Records

Excluded from the page budget (OVR-12). Applies to all methods; for `mapping`
E.3 states "None — not applicable" (no quality assessment, A5b §3.2).

### E.1 Search log

| Purpose | Query | Source | Date | Hits reported | Records taken |
|---|---|---|---|---|---|
| [identification / snowballing / retrieval / probe] | | | YYYY-MM-DD | | |

Purpose values: `identification` (new records entering PRISMA) · `snowballing`
(citation iteration) · `retrieval` (full-text lookup for a known record) ·
`probe` (pre-protocol availability test, excluded from PRISMA counts).

Hits reported: use "not reported by tool" when the search tool gives no total
count. Record effort caps (e.g. "top 25 of 164 reported hits") in a note.

### E.2 Screening log

Record each screening decision: title-screen exclusions and full-text exclusions
with exclusion criterion and reason per record. Deduplication decisions also
logged here.

### E.3 Per-criterion rubric scores

Applies to: `mlr`, `slr`, `rapid`. For `mapping`, write "None — not applicable for mapping" — quality
assessment is not performed in mapping studies (Petersen et al. 2008, A5b, §3.2).

One block per assessed source (SRC-NN). Grey: 8 criteria (Garousi Table 7, A1).
Academic: 4 criteria (Kitchenham groupings, A2). Include justification for any
blocking criterion (Design or Conclusions < 2 for academic) and for any override.

### E.4 Extraction records / Classification records

For `mlr`, `slr`, `rapid` — one record per included source: SRC-NN, source type,
key findings related to PICOC, instruments identified (INS-NN), limitations noted
by the source.

For `mapping` — one classification record per included source (SRC-NN → facet
values). Every included source must appear in this table; counts must match the
PRISMA included total.

| SRC-NN | Research-type facet | Topic facet |
|---|---|---|
| SRC-01 | [validation research / evaluation research / solution proposal / philosophical paper / opinion paper / experience paper / secondary study] | [topic category] |

---

## Output Schema (F7)

Before presenting the final output, validate all checks below. Resolve any
gap before finalising.

| # | Rule | Check | Required |
|---|---|---|---|
| 1 | OVR-01 | ≥1 `BusinessObjective.*` term named | Yes |
| 2 | OVR-02 | ≥1 Workflow ID named | Yes |
| 3 | OVR-06 | Handoff block present, all fields populated | Yes |
| 4 | OVR-12 | Body (Metadata through Handoff) + Appendices A and D + diagrams (1 page each) within budget: mlr/slr ≤ 8 · rapid ≤ 4 · mapping ≤ 5 pages; Appendices B, C and E excluded from count | Yes |
| 5 | OVR-13 | Grilled review pass offered before finalising. For worked examples without a live author: record as offered to and accepted/declined by the author proxy | Yes |
| 6 | OVR-16 | Appendices A B C D present and in order; none omitted — "None" stated explicitly when empty; Appendix E (review records) also present for this mode; for `mapping` E.3 states "None — not applicable for mapping" and E.4 holds classification records | Yes |
| 7 | OVR-17 | Every claim cites a `SRC-NN`; every `SRC-NN` has a row in Appendix B | Yes |
| 8 | OVR-18 | Short sentences; numbered lists; no prose paragraph > 4 lines outside rationale | Yes |
| 9 | OVR-20 | Protocol recorded: PICOC, search strings, sources, inclusion/exclusion criteria, review method | Yes |
| 10 | OVR-21 | PRISMA 2020 flow present with counts at every stage; for mlr: academic vs grey split | Yes |
| 11 | OVR-22 | Every source reaching quality assessment scored 0–3 per criterion; IC/EC exclusions not scored; source status computed (worst-of; Impact 1 unknown excluded); every academic blocking result excluded or override recorded with reason; disposition recorded | mlr / slr / rapid |
| 12 | OVR-23 | Every `INS-NN` has adopt/adapt/reject + confidence; rapid verdicts capped at moderate | mlr / slr / rapid |
| 13 | OVR-24 | Classification scheme present (research-type and topic facets, including "secondary study" mode extension; keywording per A5b §2.4); every included source classified on every facet (SRC-NN → facet values in Appendix E.4); frequency table and cross-tab present; cross-tab counts (one row per SRC-NN) sum to PRISMA "reports of included studies" count; where studies ≠ reports both stated; gaps and clusters stated; no adoption verdicts | mapping |
| 14 | OVR-25 | ACM SIGSOFT 8 Essential attributes self-check complete; rapid lists declared deviations | Yes |
| 15 | OVR-26 | For `mlr`/`slr`/`rapid`: accessible full text required; a source without full text is "not retrieved" and receives no SRC-NN. For `mapping`: full text or opened abstract; abstract-only records are retrieved and receive SRC-NNs (D34). Every PRISMA count traces to the search log | Yes |

**ACM SIGSOFT "Systematic Reviews" self-check — 8 Essential attributes (A7,
verbatim from Ralph et al. 2021):**

| # | Essential attribute | Present? |
|---|---|---|
| 1 | identifies type of review (e.g. case survey, critical review, meta-analysis, meta-synthesis, scoping review) | [ ] |
| 2 | presents step-by-step, systematic, replicable description of search process including search terms | [ ] |
| 3 | defines clear selection criteria | [ ] |
| 4 | specifies the data extracted from each primary study; explains relationships to research questions | [ ] |
| 5 | describes in detail how data were extracted and synthesized (can be qualitative or quantitative) | [ ] |
| 6 | describes coding scheme(s) and their use | [ ] |
| 7 | clear chain of evidence from the extracted data to the answers to the research question(s) | [ ] |
| 8 | presents conclusions or recommendations for practitioners/non-specialists | [ ] |

Note: PRISMA 2020 flow (OVR-21) and quality assessment (OVR-22) are
**Desirable**, not Essential, per SIGSOFT (A7). The standard cites PRISMA
2009. This mode requires both — a declared extension beyond SIGSOFT.

---

## Tone and output guidance

1. Write for a technical lead and the engineering team: precise,
   evidence-grounded, free of marketing language.
2. Never state a count, score, or citation not present in the search log or
   in a verified source.
3. Distinguish explicitly: included source vs excluded source; adopted
   instrument vs rejected instrument.
4. Every synthesis claim names the source: "SRC-01 reports…", "SRC-01 and
   SRC-02 agree…".
5. Confidence levels are not grades. A "low" confidence verdict is an honest
   statement about the evidence, not a failure.
6. For `slr`: grey supplemental sources appear in synthesis as "context only";
   mark them explicitly as "context only — not quality-assessed" when citing them.
7. For `rapid`: state the declared deviations in §2 Protocol and §7
   Limitations. Never suppress them.
8. For `mapping`: present §3 (PRISMA flow) and §6M (Classification Map); omit
   §4 Quality Summary, §5 Synthesis, and §6 Adoption Verdicts. OVR-22 and
   OVR-23 do not apply; OVR-24 applies (Anchor 6M).
9. Canonical terms come from `_context/governance-canonical.md` — never
   invented.

