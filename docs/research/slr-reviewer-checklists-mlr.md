# Systematic Literature Review: Instruments for Judging Upstream-Document Adequacy for Engineering Commitment

> **Status:** Worked example v2 (TODO "Step 5 (re-run)"). Second test of `modes/investigations/systematic-literature-review.md` at HEAD `baccc25`. Fresh searches; no data copied from run 1 (`slr-reviewer-checklists-mlr-test1.md`). No live author: a Claude author proxy took every author decision (listed after the review). Mode-test results follow the review proper. A run-3 re-score under decisions D28–D30 is appended before `## Mode test findings (run 2)`.

## Metadata

| Field | Value |
|---|---|
| Review method | mlr |
| Time box | One session; search and retrieval capped at ~35 min (D26). Actual: 10:55–11:14 search and retrieval, then write-up. See §7 |
| Origin | spike |
| Originating request | docs/research/SURVEY-reviewer-checklists.md (v1, 2026-10-09) |
| BusinessGoals | `BusinessGoals.OperationalEfficiency`; `BusinessGoals.ProcessOptimisation` |
| Workflow ID | `Workflows.EngineeringDocumentation` |
| Date | 2026-12-08 |
| Author | Claude (author proxy, simulated; no live author) |

---

## 1. Research Question & PICOC

**Research question:** What do software organisations use to judge whether an upstream document (initiative, PRD, epic, milestone) is adequate for a tech lead to commit engineering effort?

| PICOC component | Statement |
|---|---|
| Population | Tech leads, architects and engineering teams receiving upstream documents or work items |
| Intervention | Human-applied instruments that judge, or record the judgement of, adequacy before commitment: requirements-review checklists, readiness gates (INVEST, DoR), narrative decision documents (design doc, PR/FAQ, ADR), architecture evaluation (ATAM, technical reviews), readiness reviews (launch / production readiness) |
| Comparison | Statement-level document-quality checks vs sufficiency-for-decision checks (survey §2). Baseline: unstructured reviewer judgement |
| Outcome | Ability to estimate or commit; defects and gaps found before build; rework and failed launches avoided |
| Context | Industry software organisations, agile or hybrid; any size |

---

## 2. Protocol

**Review method:** mlr (Garousi, Felderer & Mäntylä 2019). One reviewer. Time-boxed per D26.

**Known-item check (D24).** Author proxy named five must-find items from the survey. All five were found by the first pass, so no string was widened.

| # | Known item | Found in first pass |
|---|---|---|
| K1 | Wiegers requirements-review checklist | yes — L26 #1 |
| K2 | Google design docs | yes — L27 #2 |
| K3 | Amazon PR/FAQ / working backwards | yes — L28 #1, #3 (survey's workingbackwards.com page not returned; first-party pages were) |
| K4 | ATAM (SEI) | yes — L9 #5, L32 #1 |
| K5 | Google SRE launch checklist | yes — L29 #1 |
| — | INVEST / DoR; ADRs (coverage check) | yes — L31 #9, #10; L8, L30 |

**Search strings** (one per survey family plus readiness; per-channel syntax in Appendix E.1):
1. AS1: `("requirements review" OR "requirements inspection") AND checklist`
2. AS2: `("definition of ready" OR "INVEST criteria" OR "user story quality")`
3. AS3: `("design doc" OR "design docs" OR "design document review" OR "technical design document")`
4. AS4: `("architecture decision record(s)" OR "architectural decision record(s)")`
5. AS5: `("architecture tradeoff analysis method" OR "ATAM") AND evaluation`
6. AS6: `("working backwards" OR "PR/FAQ" OR "press release FAQ") AND product`
7. AS7: `("production readiness review" OR "launch checklist" OR "operational readiness review") AND software`
8. GS1–GS7 (web): one natural-language string per known item and per INVEST/DoR and ADR.
9. Q1–Q2 (Stack Exchange): `design document review`; `requirements ready to estimate`.

**Sources searched:**
1. OpenAlex (`title_and_abstract.search`, relevance order, top 10 per string).
2. arXiv API (`abs:` fields, top 10).
3. Crossref (`query.bibliographic`, top 5; bag-of-words, no phrase support).
4. Web search (WebSearch tool; top 10 links per string).
5. Stack Exchange API: `softwareengineering`, `pm` (top 10).
6. Snowballing (Wohlin 2014): start set SRC-01, SRC-03, SRC-05. One backward and one forward iteration via OpenAlex `referenced_works` and `cites:`.
7. Semantic Scholar probed twice: HTTP 429. Not used.

**Inclusion criteria:**
1. IC1 English. IC2 Any date. IC3 Academic, or grey of any tier (tier is scored, not gated — D22).
2. IC4 Defines, evaluates, or documents organisational use of a human-applied instrument that judges, or records the judgement of, whether an upstream document, work item or design is adequate to commit engineering effort (survey families A–E).

**Exclusion criteria:**
1. EC1 Off-topic, not software, or no such instrument.
2. EC2 Primary contribution is automated (NLP/ML/LLM) checking or a tool.
3. EC3 Not a report: abstract only, dataset, erratum, course or lecture material, index or tag page, proceedings volume.
4. EC4 Population is students or teaching only.
5. EC5 No accessible full text ("not retrieved").
6. EC6 Derivative or superseded restatement of an instrument whose originating or current source is in the record set. *Amendment during screening (AD-08).*
7. EC7 No identifiable title or producer at screening. *Amendment during screening (AD-08).*

**Time-box limitations declared (D26):** ACM DL, IEEE Xplore, Scopus, Google Scholar not searched; Semantic Scholar rate-limited. Top-N caps per string. Snowballing: one iteration each way; Wohlin stop rule not met.

---

## 3. PRISMA 2020 Flow

Counts trace to Appendix E.1 (search log) and E.2 (screening log). Mermaid script also in Appendix C.

```mermaid
flowchart TD
  subgraph DB ["Via databases and registers"]
    A["Records identified\nDatabases n=154 (OpenAlex 70 · arXiv 49 · Crossref 35) · Registers n=0\nBy type: academic 97 · grey 46 · non-literature 11"]
    B["Records removed before screening\nDuplicates n=16 · Other n=0"]
    C["Records screened n=138"]
    D["Records excluded n=100"]
    E["Reports sought for retrieval n=38"]
    F["Reports not retrieved n=27"]
    G["Reports assessed for eligibility n=11"]
    H["Reports excluded n=4\nEC1 n=1 · EC2 n=1 · EC6 n=1 · academic block n=1"]
  end
  subgraph OTHER ["Via other methods (websites / citation searching)"]
    P["Records identified\nWebsites n=96 (web 70 · Q&A 26) · Citation searching n=97 (backward 37 · forward 60)\nBy type: academic 81 · grey 112\nDuplicates removed n=14 · Excluded at title screen n=137"]
    Q["Reports sought n=42"]
    R["Reports not retrieved n=14"]
    S["Reports assessed n=28"]
    T["Reports excluded n=6\nEC1 n=4 · EC4 n=1 · academic block n=1"]
  end
  A --> B --> C
  C --> D
  C --> E
  E --> F
  E --> G
  G --> H
  G --> incl["Studies included n=29\nAcademic n=6 · Grey n=23\nReports of included studies n=29"]
  P --> Q --> R
  Q --> S --> T
  S --> incl
```

**Academic vs grey split (by source type, §3.3):**
1. Identification: academic 178 · grey 158 · non-literature 11 (datasets, errata, review letters). Total 347.
2. Included: academic 6 (SRC-01, 02, 03, 05, 06, 28); grey 23 (SRC-04, 07–27, 29).

**Reconciliation:** 347 − 30 duplicates = 317 screened. 317 − 237 title exclusions = 80 sought. 80 − 41 not retrieved = 39 assessed. 39 − 10 excluded = 29 included.

---

## 4. Quality Summary

Rubric per Anchor 4. Grey scored, not gated. Per-criterion scores in Appendix E.3.

| Status | Sources |
|---|---|
| COVERED | SRC-01 (academic); SRC-04 (grey t1) |
| CAUTION | SRC-02, 03, 05, 28 (academic); SRC-07, 11, 13, 14, 15, 16, 22, 23, 24, 27, 29 (grey) |
| RISK | SRC-06 (academic); SRC-08, 09, 10, 12, 17, 18, 19, 20, 21, 25, 26 (grey) |
| Academic block, override | SRC-05, SRC-06 — industrial experience reports (Design 1, Conclusions 1). Included for evidence of use only (AD-10) |
| Academic block, excluded | SRC-32, SRC-38 |
| Excluded at eligibility (IC/EC) | SRC-30, 31, 33, 34, 35, 36, 37, 39 — not scored |

---

## 5. Synthesis

Narrative synthesis by `INS-NN`; one reviewer; no vote-counting. Grey and override sources are evidence of use, not of effect. Extraction records: Appendix E.4.

**INS-01 — Requirements-specification review checklist.**
1. SRC-08 lists 24 questions in five groups. One asks directly: "Do the requirements provide an adequate basis for design?"
2. SRC-28 builds a tailorable framework (Completeness, Uniformity, Consistency & Correctness). It says the criteria "could be incorporated into the team's 'Definition of Ready'".
3. SRC-02 (a 26-study SLR) names INVEST, QUS, ISO 25010, IEEE 830, USQM and linguistic approaches as the evaluation frameworks in use.
4. SRC-01 applied IEEE 830 criteria. User-story replies covered on average 33% of 30 stakeholder issues; a problem-oriented reply covered 29.
5. Gap: no source tests whether a checklist pass predicts that a team can commit.

**INS-02 — INVEST (Estimable).**
1. SRC-23 defines INVEST as "a widely accepted set of criteria, or checklist, to assess the quality of a user story". It attributes it to Wake (2003).
2. SRC-21 and SRC-22 recommend INVEST as the basis for a DoR. SRC-02 lists it as the most common framework.
3. SRC-28 says its quality criteria "could be incorporated into the team's 'Definition of Ready'", supporting INVEST as an anchor for DoR entry gates.
4. Gap: all evidence is story-level. None covers epics, PRDs or initiatives.

**INS-03 — Definition of Ready.**
1. SRC-22: criteria a story meets "prior to being accepted into the upcoming iteration"; gives the team a basis to "push back".
2. SRC-21 items: enough detail to action, business value, effort assigned, approved state.
3. SRC-25, SRC-26 and SRC-27 (Q&A): UI design artefacts and externally owned assets are needed before sizing.
4. Disagreement: SRC-27's top answer rejects items the team cannot complete; its second answer urges flexibility. SRC-21 notes items "might be accepted ... even if they do not meet the DoR".

**INS-04 — Problem-coverage check against upstream analysis.**
1. SRC-01: experienced practitioners believed their user stories were complete. They covered 33% of issues on average.
2. Limit: one case, eight practitioners (SRC-01).

**INS-05 — Design doc with goals and non-goals.**
1. SRC-09 sections: context and scope, goals and non-goals, design, alternatives considered, cross-cutting concerns.
2. SRC-09 defines non-goals as "things that could reasonably be goals, but are explicitly chosen not to be goals".
3. SRC-09 gives a decision test: write one if three or more of five conditions hold. SRC-10 states readiness informally: "people start implementing the design".
4. Limit: both are by one author; SRC-09 cites no data.

**INS-06 — PR/FAQ (working backwards).**
1. SRC-11: PR under one page; FAQ five pages or less; attendees read silently, then comment; senior people speak last.
2. SRC-12 internal FAQ prompts include "What other options did we consider and reject?", "What will customers be most disappointed in?" and "Are we stepping through any 'one-way doors'?".
3. Gap: the survey's "top three reasons this will not succeed" wording was not in any retrieved source.

**INS-07 — Architecture Decision Record.**
1. SRC-03 (MADR), SRC-07, SRC-19 and SRC-20 use context, decision and consequences; SRC-19 and SRC-17 add status and supersession.
2. SRC-07: ADRs gave agile teams a decision practice they adopted where architecture documentation had not been.
3. SRC-29 (survey, n = 50): nearly all participants value documenting decisions, but no specific tool exists. "Lack of clarity in Requirements" is a main driver impairing decisions.
4. Disagreement in form: SRC-17 asks for "at least three options"; SRC-18 says the options list need not be exhaustive.

**INS-08 — ATAM outputs.**
1. SRC-04: outputs are risks, non-risks, sensitivity points and tradeoff points tied to business drivers.
2. SRC-04 defines risks as "architecturally important decisions that have not been made", or made with unclear consequences.
3. SRC-04 prerequisite: quality-attribute requirements and an architecture specification. It notes these are often "vague and ambiguous", so ATAM elicits them.
4. SRC-24 is the 1998 method report from the same group.
5. Limit: both are method descriptions by the originators. No effect evidence.

**INS-09 — Technical approach review checklist.**
1. SRC-05: an approach document is reviewed at the end of analysis. It must show the design "is superior to alternatives" and name risks, dependencies and assumptions.
2. Checklist items include feasibility against "technology, cost and schedule" and "Are all build vs. buy decisions included and justified?".

**INS-10 — Production / operational readiness review and launch checklist.**
1. SRC-05: a non-binding Production Readiness Exploration runs with the approach review; a binding PRR runs before release.
2. SRC-16: PRR can start "at any point"; early engagement puts SRE in design.
3. SRC-13: ten categories, including External dependencies.
4. SRC-14: each question must be justified, "ideally by a past launch problem"; reviews scale with risk.
5. SRC-15: generic checklist templates bootstrap per-launch checklists for individual product launches.
6. SRC-06 compares a local ORR with SRC-13 and finds them "very similar".
7. Limit: SRC-14 reports volumes, not controlled effect; SRC-06 reports no data.

**INS-11 — Alternatives considered.**
1. SRC-09 calls it one of the most important sections. SRC-12 asks it as an internal FAQ. SRC-05 requires superiority over alternatives.
2. SRC-19: "explicitly list all the serious alternatives ... with their pros and cons". SRC-17 and SRC-18 differ on how many (see INS-07).
3. The SRC-17/SRC-18 disagreement is on the minimum count of options (at least three vs. not exhaustive), not on whether alternatives must be documented; all six sources agree on the core claim, so the D25 conflicting-evidence trigger does not apply here.

**INS-12 — Pre-commitment risk and failure prompts.**
1. SRC-04 (unmade decisions as risks), SRC-12 (disappointment, one-way doors), SRC-05 ("Have known design risks been identified ...?") and SRC-14 (items justified by past failures).
2. Agreement: each asks the author to name what could go wrong before commitment.

**Cross-cutting gaps:**
1. Population: no source addresses milestone-level adequacy.
2. Comparison: no source compares quality-only with sufficiency-for-decision judgement.
3. Outcome: no included source measures estimation accuracy or rework against instrument use.

---

## 6. Adoption Verdicts

Confidence per D25: start high (4); −1 each for majority RISK/CAUTION, single source, conflicting evidence, low fit; floor very low (1). Fit is high unless noted. Fit terms: `BusinessGoals.OperationalEfficiency` ("better context to make faster, better decisions"), `Workflows.EngineeringDocumentation`.

| INS-NN | Instrument | Verdict | Confidence (arithmetic) | Rationale | SRC refs |
|---|---|---|---|---|---|
| INS-01 | Requirements review checklist | adapt | moderate (4 −1 R/C 3/4 = 3) | Import the "adequate basis for design" and "requirements, not design solutions" questions into Review mode; skip the statement-level items SRS OVRs already cover. Cost low | SRC-01, 02, 08, 28 |
| INS-02 | INVEST Estimable | adapt | moderate (4 −1 R/C 4/4 = 3) | Anchor the estimability verdict on Estimable; extend beyond stories. Cost low | SRC-02, 21, 22, 23, 28 |
| INS-03 | Definition of Ready | adapt | low (4 −1 R/C 5/5 −1 conflict = 2) | Short team-owned entry list; add "designs and external assets available". Strictness disputed. Cost low | SRC-21, 22, 25, 26, 27 |
| INS-04 | Problem-coverage check | adapt | moderate (4 −1 single = 3) | Reviewer traces each upstream need to downstream content. One case only. Cost medium | SRC-01 |
| INS-05 | Design-doc non-goals | adapt | moderate (4 −1 R/C 2/2 = 3) | Non-goals section with SRC-09's definition in Brief, Epic, SRS §1. Both sources one author. Cost low | SRC-09, 10 |
| INS-06 | PR/FAQ internal FAQ | adapt | moderate (4 −1 R/C 2/2 = 3) | Reuse internal-FAQ prompts; not the press release or meeting ritual. Cost low | SRC-11, 12 |
| INS-07 | ADR for ARB outcome | adapt | very low (4 −1 R/C −1 conflict −1 low fit = 1) | Context, decision, status, consequences, options. Low fit: needs a new artefact in the Review Outcome. Cost medium | SRC-03, 07, 17, 18, 19, 20, 29 |
| INS-08 | ATAM output vocabulary | adapt | high (4, R/C 1/2 not majority = 4) | Structure ARB findings as risks, non-risks, sensitivity and tradeoff points tied to business drivers; not the 9-step method. No effect evidence (finding F6). Cost medium | SRC-04, 24 |
| INS-09 | Technical approach review | adapt | low (4 −1 R/C −1 single = 2) | Add build-vs-buy justification and feasibility vs cost and schedule to the Review mode. Cost low | SRC-05 |
| INS-10 | Readiness review / launch checklist | adapt | low (4 −1 R/C 6/6 −1 low fit = 2) | Pre-commitment: only an early, non-binding dependency and capacity exploration. Full launch checklist is downstream; no consuming mode. Cost medium | SRC-05, 06, 13, 14, 15, 16 |
| INS-11 | Alternatives considered | adopt | moderate (4 −1 R/C 6/6 = 3) | Sources agree; they differ only on how many options. Add to Brief and SRS. Cost low | SRC-05, 09, 12, 17, 18, 19 |
| INS-12 | Risk / failure prompt | adapt | moderate (4 −1 R/C 3/4 = 3) | One prompt in Review C-Anchor 3: unmade decisions, one-way doors, what users will be disappointed by. Cost low | SRC-04, 05, 12, 14 |

**Delta against survey §6:**

| Survey rec | This review | Basis |
|---|---|---|
| R1 non-goals | **confirm** (moderate) | INS-05 |
| R2 estimability verdict | **confirm** (moderate / low) | INS-02, INS-03. The three-value verdict and routing still have no source: design choice, not evidence |
| R3 "top three reasons this fails" | **revise** (moderate) | INS-12 supports a risk prompt. The exact wording was not found; use unmade decisions and one-way doors as well |
| R4 0–3 worst-of, blocking | **not confirmed** | No source evaluates graded or worst-of review scoring |
| R5 alternatives considered | **confirm** (moderate) | INS-11 |
| R6 ARB outcome as ADR | **confirm, weak** (very low) | INS-07. ATAM vocabulary (INS-08) is the stronger structure. Fail-open escalation: no source |
| R7 stale ARB line | **out of scope** | Internal defect |
| N1 | **new** — staged review: non-binding early exploration, binding gate later | INS-10 (SRC-05, SRC-16) |
| N2 | **new** (reconfirms run 1) — problem-coverage check | INS-04 |
| N3 | **new** — every checklist item justified by a past failure | INS-10, INS-12 (SRC-05, SRC-14) |

---

## 7. Limitations & Threats to Validity

1. **Time box (D26).** About 19 minutes of search and retrieval. Method stays `mlr`; coverage is reduced.
2. **Databases.** OpenAlex, arXiv, Crossref only. ACM DL, IEEE Xplore, Scopus, Google Scholar not searched; Semantic Scholar returned HTTP 429.
3. **Caps.** Top 10 per OpenAlex/arXiv/web/Q&A string; top 5 per Crossref string. Crossref has no phrase search, so its yield was low (L19–L25).
4. **Retrieval.** 41 of 80 sought reports not retrieved. Losses include the most-cited studies: Porter et al. 1995 inspections (490 citations), ATAM ICECCS 1998 (367), Lucassen et al. 2016, QUS 2015, Babar & Gorton 2009.
5. **Snowballing truncated.** One iteration each way from a 3-paper start set. New candidates still appeared; stop rule not met.
6. **Grey dominance.** 23 of 29 included sources are grey; most are RISK or CAUTION. Two academic inclusions are overrides (SRC-05, SRC-06). Confidence reflects this.
7. **Source independence.** SRC-09/SRC-10 (one author), SRC-04/SRC-24 (one group), SRC-05/SRC-06 (one author) count as separate sources.
8. **Protocol amendment.** EC6 and EC7 were added during screening (AD-08).
9. **Single reviewer.** No second screener. Author decisions simulated.
10. **ARB-06.** Does not fire. No verdict recommends a path materially different from the survey; R3 is revised in wording only.

---

## 8. Recommendations / Next Steps

1. Adopt alternatives considered in Brief and SRS (INS-11, R5).
2. Add non-goals with SRC-09's definition (INS-05, R1).
3. Anchor the estimability verdict on INVEST Estimable (INS-02, R2). The three values and routing are a design choice.
4. Revise R3: one risk prompt covering unmade decisions, one-way doors and user disappointment (INS-12).
5. Structure the ARB outcome with ATAM vocabulary first (INS-08); an ADR wrapper second (INS-07, R6).
6. Add a problem-coverage trace to the Review mode (INS-04).
7. Keep R4 on hold; no evidence either way.
8. Before relying on any verdict, retrieve the 41 missing reports and search ACM DL, IEEE Xplore and Scopus (Appendix D).

---

## Security Policy Reference (F5)

> "No security surface identified for this research topic. OVR-03 does not apply to this mode."

---

## Handoff

| Field | Value |
|---|---|
| Artefact | Systematic Literature Review |
| Title | Instruments for Judging Upstream-Document Adequacy for Engineering Commitment |
| Review method | mlr |
| Origin | spike |
| Originating request | docs/research/SURVEY-reviewer-checklists.md (v1, 2026-10-09) |
| BusinessGoals | `BusinessGoals.OperationalEfficiency`; `BusinessGoals.ProcessOptimisation` |
| Workflow ID | `Workflows.EngineeringDocumentation` |
| Verdict summary | Adopt alternatives considered (moderate). Adapt non-goals, Estimable, internal-FAQ risk prompt, coverage check (moderate); ATAM vocabulary (high); DoR, readiness review (low); ADR (very low). Survey R1, R2, R5 confirmed; R3 revised; R6 weak; R4 not confirmed |
| Upstream provided | docs/research/SURVEY-reviewer-checklists.md (v1, 2026-10-09) |
| Produces | default-review, default-brief, default-srs |
| ClickUp URL | not published |
| Canonical version | governance-canonical.md — Glossary v0.4, Domains v0.3, generated 2026-10-07, commit e9e1022 |
| Status | Draft |

---

## Appendix A — Terms & Definitions

| Term | Definition |
|---|---|
| `SRC-NN` | Source identifier, assigned at full-text eligibility assessment. Only included sources are cited in synthesis |
| `INS-NN` | Instrument or approach identifier, assigned on extraction |
| PICOC | Population · Intervention · Comparison · Outcome · Context (Kitchenham & Charters 2007, §5.3; after Petticrew & Roberts) |
| Search log | Every search executed: purpose, query, source, date, hits reported, records taken (Appendix E.1) |
| Grey literature | Sources not peer-reviewed. Standards and technical reports are tier-1 grey (local rule). Magazines are tier 1 (Garousi Table 7) |
| PRISMA 2020 | Reporting standard. Page et al. (2021), DOI 10.1136/bmj.n71 |
| Non-literature | Database records that are not reports (datasets, errata, review letters). Counted separately at Identification (finding F2) |
| Evidence of use | A first-party record that an organisation uses an instrument. Says nothing about its effect |
| DoR | Definition of Ready: team-agreed entry criteria for a work item |
| PRR / ORR | Production / Operational Readiness Review |

---

## Appendix B — References (SRC-NN)

| SRC-NN | Full reference | Link / DOI (text opened) | Type | Tier (grey) | Rubric status | Disposition |
|---|---|---|---|---|---|---|
| SRC-01 | Kuhail, M. A., Lauesen, S. (2022). User Story Quality in Practice: A Case Study. *Software* 1(3), 223–243 | [10.3390/software1030010](https://doi.org/10.3390/software1030010) (MDPI PDF) | academic | N/A | COVERED | included |
| SRC-02 | Zul, M. I., Yasin, S. M., Sahid, D. S. S. (2025). User Story Quality Evaluation: Analyzing Frameworks and Application Methods. *ASEAN Engineering Journal* 15(4), 115–123 | [10.11113/aej.v15.24306](https://doi.org/10.11113/aej.v15.24306) (journal PDF) | academic | N/A | CAUTION | included |
| SRC-03 | Kopp, O., Armbruster, A., Zimmermann, O. (2018). Markdown Architectural Decision Records: Format and Tool Support. ZEUS 2018, CEUR-WS Vol-2072 | [ceur-ws.org/Vol-2072/paper9.pdf](https://ceur-ws.org/Vol-2072/paper9.pdf) | academic | N/A | CAUTION | included |
| SRC-04 | Kazman, R., Klein, M., Clements, P. (2000). ATAM: Method for Architecture Evaluation. CMU/SEI-2000-TR-004 | [10.21236/ada382629](https://doi.org/10.21236/ada382629); text: [SEI PDF](https://www.sei.cmu.edu/documents/629/2000_005_001_13706.pdf) | grey (tech report) | 1 | COVERED | included |
| SRC-05 | Cusick, J. (2013). Architecture and Production Readiness Reviews in Practice. arXiv:1305.2402 | [arXiv:1305.2402](https://arxiv.org/abs/1305.2402) | academic (preprint) | N/A | CAUTION | included — override |
| SRC-06 | Cusick, J. J. (2022). A Process To Support Cloud Release Preparation. arXiv:2205.01372 | [arXiv:2205.01372](https://arxiv.org/abs/2205.01372) | academic (preprint) | N/A | RISK | included — override |
| SRC-07 | Keeling, M. (2022). Love Unrequited: The Story of Architecture, Agile, and How Architecture Decision Records Brought Them Together. *IEEE Software* 39(4), 90–93 | [10.1109/MS.2022.3166266](https://doi.org/10.1109/MS.2022.3166266) (IEEE OA PDF) | grey (magazine column) | 1 | CAUTION | included |
| SRC-08 | Wiegers, K. E. (2001). Checklist for Requirements Specification Reviews | [uv.mx copy](https://www.uv.mx/rrojano/MIS/desarrollo1/material/reqts_checklist.pdf); text identical to [cs.toronto copy](https://www.cs.toronto.edu/~sme/CSC340F/2005/assignments/inspections/reqts_checklist.pdf) | grey | 3 | RISK | included |
| SRC-09 | Ubl, M. (2020-07-06). Design Docs at Google. Industrial Empathy | [industrialempathy.com](https://www.industrialempathy.com/posts/design-docs-at-google/) | grey | 3 | RISK | included |
| SRC-10 | Ubl, M. (2015-05-20). Design docs — A design doc. Industrial Empathy | [industrialempathy.com](https://www.industrialempathy.com/posts/design-doc-a-design-doc/) | grey | 3 | RISK | included |
| SRC-11 | Amazon Staff (2021-02-09). An insider look at Amazon's culture and processes (excerpt of Bryar & Carr, *Working Backwards*) | [aboutamazon.com](https://www.aboutamazon.com/news/workplace/an-insider-look-at-amazons-culture-and-processes) | grey | 2 | CAUTION | included |
| SRC-12 | Halkett, R., Davis, R. (2020). Working Backwards: Amazon's approach to innovation (INO206). AWS re:Invent 2020 slides | [awsstatic PDF](https://d1.awsstatic.com/events/reinvent/2020/Working_Backwards_Amazons_approach_to_innovation_INO206.pdf) | grey (presentation) | 2 | RISK | included |
| SRC-13 | Beyer, B., et al. (eds.). *Site Reliability Engineering*, Appendix E — Launch Coordination Checklist. Google / O'Reilly | [sre.google](https://sre.google/sre-book/launch-checklist/) | grey (book) | 1 | CAUTION | included |
| SRC-14 | Singh, R., Kirsch, S., Rau, V. *Site Reliability Engineering*, Ch. 27 — Reliable Product Launches at Scale | [sre.google](https://sre.google/sre-book/reliable-product-launches/) | grey (book) | 1 | CAUTION | included |
| SRC-15 | Warner, A., Shipitsyn, V., Quinito, C. (2019). *Creating a Production Launch Plan*. O'Reilly report | [sre.google PDF](https://sre.google/static/pdf/CreatingProductionLaunchPlan.pdf) | grey (report) | 1 | CAUTION | included |
| SRC-16 | *Site Reliability Engineering*, Ch. 32 — The Evolving SRE Engagement Model | [sre.google](https://sre.google/sre-book/evolving-sre-engagement-model/) | grey (book) | 1 | CAUTION | included |
| SRC-17 | MediaWiki.org. Architecture decision record template (rev. 4453964, 2021-03-10; marked obsolete) | [mediawiki.org](https://www.mediawiki.org/wiki/Architecture_decision_record_template) | grey (wiki) | 2 | RISK | included |
| SRC-18 | redfin/react-server wiki. Architecture Decision Record Template (2017-02-10) | [github.com](https://github.com/redfin/react-server/wiki/Architecture-Decision-Record-Template) | grey (wiki) | 2 | RISK | included |
| SRC-19 | Fowler, M. Architecture Decision Record. bliki (page dated 2026-03-24 as served) | [martinfowler.com](https://www.martinfowler.com/bliki/ArchitectureDecisionRecord.html) | grey | 3 | RISK | included |
| SRC-20 | Wikimedia. Codex v0.1.0 — Architecture Decision Records overview | [doc.wikimedia.org](https://doc.wikimedia.org/codex/v0.1.0/adrs/overview.html) | grey (docs) | 2 | RISK | included |
| SRC-21 | SSW. Do you have a Definition of Ready? SSW Rules (updated 2026-12-03) | [ssw.com.au](https://www.ssw.com.au/rules/have-a-definition-of-ready) | grey (org docs) | 2 | RISK | included |
| SRC-22 | Agile Alliance. Agile Glossary — Definition of Ready (undated) | [agilealliance.org](https://agilealliance.org/glossary/definition-of-ready/) | grey (glossary) | 2 | CAUTION | included |
| SRC-23 | Agile Alliance. Agile Glossary — INVEST (undated) | [agilealliance.org](https://agilealliance.org/glossary/invest/) | grey (glossary) | 2 | CAUTION | included |
| SRC-24 | Kazman, R., Klein, M., Barbacci, M., Longstaff, T., Lipson, H., Carriere, J. (1998). The Architecture Tradeoff Analysis Method. CMU/SEI-98-TR-008 | Record: DTIC ADA350761 (403); text: [SEI PDF](https://www.sei.cmu.edu/documents/1186/1998_005_001_16646.pdf) | grey (tech report) | 1 | CAUTION | included |
| SRC-25 | The place of UI design when estimating and elaborating user stories. Software Engineering SE, 2014-04-04 | [SE q/234758](https://softwareengineering.stackexchange.com/questions/234758) | grey (Q&A) | 2 | RISK | included |
| SRC-26 | How to incorporate UX/UI in sprint correctly when mockups are required to estimate a story? PM SE, 2021-05-20 | [PM q/31614](https://pm.stackexchange.com/questions/31614) | grey (Q&A) | 2 | RISK | included |
| SRC-27 | Should all required user story assets be available before sizing a story or starting the sprint? PM SE, 2019-10-11 | [PM q/27348](https://pm.stackexchange.com/questions/27348) | grey (Q&A) | 2 | CAUTION | included |
| SRC-28 | Heck, P., Zaidman, A. (2014). A Quality Framework for Agile Requirements: A Practitioner's Perspective. arXiv:1406.4692 | [arXiv:1406.4692](https://arxiv.org/abs/1406.4692) | academic (tech report preprint) | N/A | CAUTION | included |
| SRC-29 | da Silva, F. F. C. (2023). FAROL: a lightweight framework for decision-making in software architecture. MSc dissertation, UFPE | [repositorio.ufpe.br PDF](https://repositorio.ufpe.br/bitstream/123456789/55286/1/DISSERTA%c3%87%c3%83O%20Fagner%20Fernandes%20Candido%20da%20Silva.pdf) | grey (thesis) | 1 | CAUTION | included |
| SRC-30 | Angelov, S., Trienekens, J. J. M., Grefen, P. (2014). Extending and adapting ATAM for the evaluation of software reference architectures. BETA WP 443, TU/e | [pure.tue.nl PDF](https://pure.tue.nl/ws/files/3849007/396031470035009.pdf) | grey (report) | 1 | not scored | excluded — EC1 (reference architectures, not a project's upstream document) |
| SRC-31 | Krijgsman, J., Maillette de Buy Wenniger, G., Maathuis, C. (2026). Capturing Design Intent Before The Code. arXiv:2611.35056 | [arXiv:2611.35056](https://arxiv.org/abs/2611.35056) | academic | N/A | not scored | excluded — EC2 (multi-agent LLM framework) |
| SRC-32 | Ben Hassouna, A. (2025). The Architecture Tradeoff and Risk Analysis Framework (ATRAF). arXiv:2505.00688 | [arXiv:2505.00688](https://arxiv.org/abs/2505.00688) | academic | N/A | CAUTION | excluded — Conclusions 1 (block) |
| SRC-33 | Wagen, C. (2023-11-25). Book Review: Working Backwards | [10.59350/16tt5-31h26](https://doi.org/10.59350/16tt5-31h26) | grey (blog) | 3 | not scored | excluded — EC6 (restates the book; SRC-11 is first-party) |
| SRC-34 | How to document and peer review design in scrum? SE, 2012-08-06 | [SE q/159601](https://softwareengineering.stackexchange.com/questions/159601) | grey (Q&A) | 2 | not scored | excluded — EC1 (no adequacy instrument) |
| SRC-35 | Design Gaps Validation. SE, 2017-07-19 | [SE q/353041](https://softwareengineering.stackexchange.com/questions/353041) | grey (Q&A) | 2 | not scored | excluded — EC1 |
| SRC-36 | What is an appropriate quality standard for requirements specifications? PM SE, 2013-04-28 | [PM q/9125](https://pm.stackexchange.com/questions/9125) | grey (Q&A) | 2 | not scored | excluded — EC1 |
| SRC-37 | Development solution rushed prior to agreement on requirements. PM SE, 2018-11-01 | [PM q/25157](https://pm.stackexchange.com/questions/25157) | grey (Q&A) | 2 | not scored | excluded — EC1 |
| SRC-38 | Strielkina, A., Tetskyi, A. (2023). Methodology for assessing satisfaction with requirements at the early stages of the software development process. *Radioelectronic and Computer Systems* (1), 197–206 | [10.32620/reks.2023.1.16](https://doi.org/10.32620/reks.2023.1.16) (journal PDF) | academic | N/A | CAUTION | excluded — Design 1, Conclusions 1 (block) |
| SRC-39 | Nogueira, F., Silva, N., Conte, T. (2026). One Size Fits All? An Empirical Comparison of ADR Templates. arXiv:2604.27333 | [arXiv:2604.27333](https://arxiv.org/abs/2604.27333) | academic | N/A | not scored | excluded — EC4 (controlled experiment with undergraduates) |

Stack Exchange texts were read through the Stack Exchange API (`/questions/{ids}`, `/answers`, `filter=withbody`). All links above were opened on 2026-12-08.

**Method and upstream references (not review sources):** Garousi et al. 2019 (A1); Kitchenham & Charters 2007 (A2); Wohlin 2014 (A3); Page et al. 2021 (A6); Ralph et al. 2021 (A7); Lewin et al. 2018 (A8) — all per `docs/research/verified-references.md`. Upstream: the survey (v1, 2026-10-09).

---

## Appendix C — Diagram Scripts

### PRISMA 2020 Flow

```mermaid
flowchart TD
  %% Counts from Appendix E.1 / E.2; reconciled in §3.
  subgraph DB ["Via databases and registers"]
    A["Records identified\nDatabases n=154 (OpenAlex 70 · arXiv 49 · Crossref 35) · Registers n=0\nBy type: academic 97 · grey 46 · non-literature 11"]
    B["Records removed before screening\nDuplicates n=16 · Other n=0"]
    C["Records screened n=138"]
    D["Records excluded n=100"]
    E["Reports sought for retrieval n=38"]
    F["Reports not retrieved n=27"]
    G["Reports assessed for eligibility n=11"]
    H["Reports excluded n=4\nEC1 n=1 · EC2 n=1 · EC6 n=1 · academic block n=1"]
  end
  subgraph OTHER ["Via other methods (websites / citation searching)"]
    P["Records identified\nWebsites n=96 (web 70 · Q&A 26) · Citation searching n=97 (backward 37 · forward 60)\nBy type: academic 81 · grey 112\nDuplicates removed n=14 · Excluded at title screen n=137"]
    Q["Reports sought n=42"]
    R["Reports not retrieved n=14"]
    S["Reports assessed n=28"]
    T["Reports excluded n=6\nEC1 n=4 · EC4 n=1 · academic block n=1"]
  end
  A --> B --> C
  C --> D
  C --> E
  E --> F
  E --> G
  G --> H
  G --> incl["Studies included n=29\nAcademic n=6 · Grey n=23\nReports of included studies n=29"]
  P --> Q --> R
  Q --> S --> T
  S --> incl
```

---

## Appendix D — TODO List

1. Retrieve the 41 not-retrieved reports via an institutional route. Priority: Porter et al. 1995; Kazman et al. 1998 (ICECCS); Lucassen et al. 2016; QUS 2015; Babar & Gorton 2009; Power 2014.
2. Search ACM DL, IEEE Xplore, Scopus and Google Scholar; retry Semantic Scholar with a key.
3. Continue snowballing to the Wohlin stop rule; add SRC-04 and SRC-28 to the start set.
4. Find a primary source for the PR/FAQ "top three reasons" question before R3 cites it.
5. Real author takes the OVR-13 grilled review pass and confirms or revises every simulated decision.

---

## Appendix E — Review Records

### E.1 Search log

All rows dated 2026-12-08. Records taken = records entering PRISMA.

| # | Purpose | Query | Source | Date | Hits reported | Records taken |
|---|---|---|---|---|---|---|
| L1 | probe | `search="definition of ready"` | OpenAlex API | 2026-12-08 | 767 | 0 |
| L2 | probe | `abs:"design document"` (http → 301; https retry) | arXiv API | 2026-12-08 | 76 | 0 |
| L3 | probe | `definition of ready`; `architecture decision records` (2 attempts) | Semantic Scholar API | 2026-12-08 | none — HTTP 429 | 0 |
| L4 | probe | `query="definition of ready"` | Crossref API | 2026-12-08 | 141,364 | 0 |
| L4b | probe | `design document review` (pagesize 1) | Stack Exchange API | 2026-12-08 | not reported by tool | 0 |
| L5 | identification | AS1 | OpenAlex `title_and_abstract.search` | 2026-12-08 | 41 | 10 |
| L6 | identification | AS2 | OpenAlex | 2026-12-08 | 192 | 10 |
| L7 | identification | AS3 | OpenAlex | 2026-12-08 | 127 | 10 |
| L8 | identification | AS4 | OpenAlex | 2026-12-08 | 152 | 10 |
| L9 | identification | AS5 | OpenAlex | 2026-12-08 | 274 | 10 |
| L10 | identification | AS6 | OpenAlex | 2026-12-08 | 38 | 10 |
| L11 | identification | AS7 | OpenAlex | 2026-12-08 | 12 | 10 |
| L12 | identification | AS1 as `(abs:… OR abs:…) AND abs:checklist` | arXiv API | 2026-12-08 | 1 | 1 |
| L13 | identification | AS2 as `abs:` OR-list | arXiv API | 2026-12-08 | 8 | 8 |
| L14 | identification | AS3 as `abs:` OR-list | arXiv API | 2026-12-08 | 2 | 2 |
| L15 | identification | AS4 as `abs:` OR-list | arXiv API | 2026-12-08 | 15 | 10 |
| L16 | identification | AS5 as `abs:` | arXiv API | 2026-12-08 | 8 | 8 |
| L17 | identification | AS6 as `(abs:"working backwards" OR abs:"press release") AND abs:product` | arXiv API | 2026-12-08 | 12 | 10 |
| L18 | identification | AS7 as `(abs:"production readiness" OR abs:"launch checklist" OR abs:"operational readiness") AND abs:software` | arXiv API | 2026-12-08 | 63 | 10 |
| L19 | identification | `requirements review inspection checklist` | Crossref `query.bibliographic` | 2026-12-08 | 7,895,181 | 5 |
| L20 | identification | `definition of ready user story quality INVEST` | Crossref | 2026-12-08 | 2,194,583 | 5 |
| L21 | identification | `software design document review practice` | Crossref | 2026-12-08 | 12,375,974 | 5 |
| L22 | identification | `architecture decision records` | Crossref | 2026-12-08 | 1,523,063 | 5 |
| L23 | identification | `architecture tradeoff analysis method ATAM evaluation` | Crossref | 2026-12-08 | 10,969,473 | 5 |
| L24 | identification | `working backwards press release FAQ product` | Crossref | 2026-12-08 | 1,685,862 | 5 |
| L25 | identification | `production readiness review launch checklist software` | Crossref | 2026-12-08 | 9,565,058 | 5 |
| L26 | identification | GS1 `Wiegers checklist for requirements specification reviews` | Web search | 2026-12-08 | not reported by tool (18 links) | 10 |
| L27 | identification | GS2 `design docs at Google goals non-goals alternatives considered` | Web search | 2026-12-08 | not reported by tool (19 links) | 10 |
| L28 | identification | GS3 `Amazon working backwards PR/FAQ internal FAQ questions` | Web search | 2026-12-08 | not reported by tool (19 links) | 10 |
| L29 | identification | GS4 `SRE launch coordination checklist` | Web search | 2026-12-08 | not reported by tool (19 links) | 10 |
| L30 | identification | GS5 `architecture decision record template context decision status consequences` | Web search | 2026-12-08 | not reported by tool (20 links) | 10 |
| L31 | identification | GS6 `definition of ready INVEST user story checklist` | Web search | 2026-12-08 | not reported by tool (19 links) | 10 |
| L32 | identification | GS7 `ATAM architecture tradeoff analysis method SEI technical report` | Web search | 2026-12-08 | not reported by tool (10 links) | 10 |
| L33 | identification | Q1 `design document review` | Stack Exchange `softwareengineering` | 2026-12-08 | 46 | 10 |
| L34 | identification | Q2 `requirements ready to estimate` | Stack Exchange `softwareengineering` | 2026-12-08 | 6 | 6 |
| L35 | identification | Q1 | Stack Exchange `pm` | 2026-12-08 | 6 | 6 |
| L36 | identification | Q2 | Stack Exchange `pm` | 2026-12-08 | 4 | 4 |
| L37 | snowballing | Backward, iteration 1: `referenced_works` of SRC-01 (W4283692753) | OpenAlex API | 2026-12-08 | 27 | 27 |
| L38 | snowballing | Forward, iteration 1: `cites:W4283692753` | OpenAlex API | 2026-12-08 | 26 | 26 |
| L39 | snowballing | Backward: `referenced_works` of SRC-05 (W89543071) | OpenAlex API | 2026-12-08 | 2 | 2 |
| L40 | snowballing | Forward: `cites:W89543071` | OpenAlex API | 2026-12-08 | 6 | 6 |
| L41 | snowballing | Backward: `referenced_works` of SRC-03 (W2798894086) | OpenAlex API | 2026-12-08 | 8 | 8 |
| L42 | snowballing | Forward: `cites:W2798894086` | OpenAlex API | 2026-12-08 | 28 | 28 |
| L43 | retrieval | 28 DOI lookups for OA locations (L5–L23 sought records) | OpenAlex API | 2026-12-08 | n/a | 0 |
| L44 | retrieval | Location lookups for L8 #2 and #4 | OpenAlex API | 2026-12-08 | n/a | 0 |
| L45 | retrieval | `ti:"Architecture Decision Records in Open Source"`; `ti:"Definition of Ready"` | arXiv API | 2026-12-08 | 0; 0 | 0 |
| L46 | retrieval | URL resolution of 8 untitled results (L26 #4, #8; L28 #8; L29 #4; L31 #4, #9; L32 #1, #9) | HTTP GET | 2026-12-08 | n/a | 0 |
| L47 | retrieval | 11 OA lookups for sought snowball records | OpenAlex API | 2026-12-08 | n/a | 0 |
| L48 | retrieval | 6 OA lookups (L9 #7, #10; L42 #26; L41 #2; L24 #1; L6 #8) | OpenAlex API | 2026-12-08 | n/a | 0 |
| L49 | retrieval | `"Comparing detection methods for software requirements inspections" replicated experiment pdf` | Web search | 2026-12-08 | not reported by tool (10 links) | 0 |
| L50 | retrieval | SEI library page for CMU/SEI-98-TR-008 PDF | sei.cmu.edu | 2026-12-08 | n/a | 0 |

**Trace to PRISMA:** Databases 154 = L5–L11 (70) + L12–L18 (49) + L19–L25 (35). Websites 96 = L26–L32 (70) + L33–L36 (26). Citation searching 97 = L37 + L39 + L41 (37 backward) + L38 + L40 + L42 (60 forward).

**Per-channel syntax note:** arXiv strings use `abs:` fields; AS6 drops "PR/FAQ" (tokenised badly) and AS7 uses broader phrases on arXiv. Crossref has no phrase or boolean search, so bag-of-words equivalents were used (AD-07).

### E.2 Screening log

Record numbers are each search's result order (L5 #1 = first OpenAlex record for AS1). EC codes as in §2; "block" = academic Design or Conclusions < 2.

| Log | Duplicates (of) | Title-screen exclusions | Not retrieved | Full text assessed |
|---|---|---|---|---|
| L5 | #7 (L5#6) | — | #1 no OA location; UMD copy served a different report; #2 no OA location; #3 no OA location; #4 no OA location; #5 no OA location; #6 no OA location; #8 ACM 403; #9 repository not attempted (time box); #10 DOI resolver 500 | — |
| L6 | — | EC2: #3,#5,#6,#7; EC3: #10 | #1 no OA location; #4 no OA location; #8 HAL returned landing page only | #2→SRC-01, #9→SRC-02 |
| L7 | — | EC1: #1,#2,#3,#4,#5,#6,#7,#8,#10; EC2: #9 | — | — |
| L8 | — | EC1: #5; EC2: #7,#8,#9; EC3: #6,#10 | #1 no OA location; #3 no OA location; #4 IEEE PDF 404 | #2→SRC-03 |
| L9 | #9 (L9#8) | EC2: #3 | #1 no OA location; #2 no OA location; #4 no OA location; #6 repository returned empty response; #7 thesis restricted (internal use only); #8 no OA location | #5→SRC-04, #10→SRC-30 excl. EC1 |
| L10 | — | EC1: #2,#3,#4,#5,#6,#8,#9,#10 | #1 no OA location; #7 no OA location | — |
| L11 | — | EC1: #2,#3,#6,#7,#8,#9,#10 | #5 no OA location | #1→SRC-05 (override), #4→SRC-06 (override) |
| L12 | — | EC1: #1 | — | — |
| L13 | #1 (L6#5), #3 (L6#3) | EC1: #4,#6,#7,#8; EC2: #2; EC4: #5 | — | — |
| L14 | #1 (L7#9) | EC1: #2 | — | — |
| L15 | #2 (L8#8), #5 (L8#7) | EC1: #3,#8; EC2: #1,#4,#6,#9,#10 | — | #7→SRC-31 excl. EC2 |
| L16 | — | EC1: #4,#6,#7,#8; EC2: #3,#5; EC6: #1 | — | #2→SRC-32 excl. block |
| L17 | — | EC1: #1,#2,#3,#4,#5,#6,#7,#8,#9,#10 | — | — |
| L18 | #1 (L11#4) | EC1: #2,#3,#4,#5,#6,#7,#9,#10; EC2: #8 | — | — |
| L19 | #4 (L19#3) | EC1: #1,#2,#3,#5 | — | — |
| L20 | — | EC1: #3,#4,#5 | #1 publisher page without full text; #2 Springer returned HTML | — |
| L21 | — | EC1: #1,#2,#3,#4,#5 | — | — |
| L22 | #1 (L8#1), #5 (L8#7) | EC1: #2,#3 | — | #4→SRC-07 |
| L23 | #1 (L9#1), #2 (L9#6), #4 (L9#5), #5 (L9#4) | — | #3 no OA location | — |
| L24 | #2 (L24#1) | EC1: #3,#4,#5 | — | #1→SRC-33 excl. EC6 |
| L25 | — | EC1: #2,#3,#4,#5; EC2: #1 | — | — |
| L26 | #6 (L26#5) | EC1: #5; EC3: #2,#3,#7,#9,#10; EC7: #4,#8 | — | #1→SRC-08 |
| L27 | #3 (L27#6), #4 (L27#6), #5 (L27#6) | EC6: #8,#9,#10; EC7: #1,#7 | — | #2→SRC-09, #6→SRC-10 |
| L28 | #4 (L28#1) | EC1: #8; EC6: #2,#5,#7,#9,#10 | #6 host DNS failure | #1→SRC-11, #3→SRC-12 |
| L29 | #5 (L29#1), #10 (L29#9) | EC3: #9; EC6: #7,#8; EC7: #4 | — | #1→SRC-13, #2→SRC-14, #3→SRC-15, #6→SRC-16 |
| L30 | — | EC6: #3,#6,#8,#9,#10 | #5 paywalled analyst report | #1→SRC-17, #2→SRC-18, #4→SRC-19, #7→SRC-20 |
| L31 | — | EC6: #3,#8; EC7: #1,#4; IC1: #6 | #2 page body not served to fetch tool; #5 HTTP 403 | #7→SRC-21, #9→SRC-22, #10→SRC-23 |
| L32 | #2 (L32#1), #4 (L32#1), #10 (L9#2) | EC3: #3,#5,#6,#7; EC6: #8; EC7: #9 | — | #1→SRC-24 |
| L33 | — | EC1: #2,#3,#4,#5,#6,#8,#9,#10 | — | #1→SRC-34 excl. EC1, #7→SRC-35 excl. EC1 |
| L34 | — | EC1: #1,#3,#4,#5,#6 | — | #2→SRC-25 |
| L35 | — | EC1: #1,#2,#4,#5 | — | #3→SRC-36 excl. EC1, #6→SRC-37 excl. EC1 |
| L36 | — | EC1: #2,#3 | — | #1→SRC-26, #4→SRC-27 |
| L37 | — | EC1: #2,#3,#4,#5,#6,#7,#9,#11,#12,#13,#14,#15,#16,#17,#19,#20,#22,#23,#26,#27; EC2: #18; EC3: #24,#25 | #1 book; no free full text; #8 repository timed out; #10 repository timed out | #21→SRC-28 |
| L38 | #3 (L6#9) | EC1: #6,#11; EC2: #1,#2,#5,#7,#9,#10,#12,#14,#17,#21,#23,#25,#26; EC4: #15,#16; IC1: #8,#13,#18,#19,#20,#22 | #24 viewer page only, PDF not served | #4→SRC-38 excl. block |
| L39 | — | — | #1 no OA location; #2 handle redirect, no file | — |
| L40 | — | EC1: #1,#2,#3,#4,#6 | #5 no OA location | — |
| L41 | — | EC1: #1,#3,#4,#6,#7,#8 | #2 no OA location; #5 no OA location | — |
| L42 | #2 (L8#4), #7 (L8#3), #28 (L15#7) | EC1: #3,#5,#10,#12,#13,#17,#18,#19,#20,#23,#24; EC2: #1,#6,#11,#21,#22; EC4: #9,#15,#27; EC6: #16; IC1: #14,#25 | #8 DOI resolver 202 empty | #4→SRC-39 excl. EC4, #26→SRC-29 |

**Totals:** duplicates 30 (databases 16; other 14). Title exclusions 237 (databases 100; other 137). Not retrieved 41 (27; 14). Full-text excluded 10 (4; 6). Included 29 (7; 22).

**Duplicate decisions flagged for manual review (same title + author, different URL):** L5 #7; L9 #9; L19 #4; L24 #2; L27 #3–5 (Medium reposts of L27 #6); L29 #5 (O'Reilly copy of Appendix E); L32 #2, #4 (SEI pages for the L32 #1 report); L32 #10 (SEI page, same title as L9 #2).

**Not-retrieved records named (most-cited first):** L5 #1 Porter, Votta & Basili 1995, *IEEE TSE* (490 cit.); L9 #2 Kazman et al. 1998, ICECCS (367); L5 #3 Porter & Votta 1998 (197); L5 #2 Fusaro et al. 1997 (125); L5 #4 Miller et al. 1998 (78); L5 #6 Porter et al. 1994, ICSE (74); L9 #1 ATAM evaluation-theory report 2000 (39); L6 #4 Power 2014, DoR at Cisco (34); L37 #8 Lucassen et al. 2016; L37 #10 QUS 2015; L39 #2 Babar & Gorton 2009; L39 #1 Abowd et al. 1997; L41 #2 QOC 1991; L41 #5 Sustainable ADDs 2013; L40 #5 Global ORR 2024; L42 #8 ADR-E 2025; L8 #1 Psychology of ADRs 2022; L8 #3 ADRs in practice 2024; L8 #4 ADRs in OSS 2023; L38 #24 user-story issues on Stack Exchange 2026; others as in the table.

### E.3 Per-criterion rubric scores

**Grey** (Authority · Methodology · Objectivity · Date · Position · Novelty · Impact · Outlet). Impact 1 = no metrics obtained; 2 = OpenAlex citation count available.

| SRC | Scores | Status | Note |
|---|---|---|---|
| SRC-04 | 3·2·2·3·2·3·2·2 | COVERED | SEI; method, steps and examples stated; report number; 794 citations |
| SRC-07 | 2·1·1·3·2·1·2·2 | CAUTION | Advocacy column; 10 citations; magazine tier 1 |
| SRC-08 | 1·0·1·2·0·2·1·0 | RISK | Bare checklist; no aim or method stated; self-published |
| SRC-09 | 2·1·1·2·1·2·1·0 | RISK | Personal blog; experience-based, no data |
| SRC-10 | 2·1·1·2·0·1·1·0 | RISK | Draft meta design doc |
| SRC-11 | 2·1·1·2·1·1·1·1 | CAUTION | Vested interest (company site); cites the book |
| SRC-12 | 2·1·1·2·0·1·1·1 | RISK | Slides; no references |
| SRC-13 | 3·1·2·2·1·2·1·2 | CAUTION | Checklist, aim stated, no method |
| SRC-14 | 3·2·2·2·1·2·1·2 | CAUTION | Process, volumes and limits stated |
| SRC-15 | 3·1·1·2·1·1·1·2 | CAUTION | Vendor-collaboration report |
| SRC-16 | 3·2·2·2·1·2·1·2 | CAUTION | PRR model and outcomes stated |
| SRC-17 | 1·1·2·3·0·1·1·1 | RISK | No author; revision history; marked obsolete |
| SRC-18 | 1·0·2·3·0·1·1·1 | RISK | Template only |
| SRC-19 | 2·1·2·2·2·1·1·0 | RISK | Personal site; cites Nygard and others |
| SRC-20 | 1·0·2·1·1·0·1·1 | RISK | Index page; no date |
| SRC-21 | 2·1·1·3·0·1·1·1 | RISK | Org rule; edit history |
| SRC-22 | 2·1·2·1·1·1·1·1 | CAUTION | Undated glossary |
| SRC-23 | 2·1·2·1·2·1·1·1 | CAUTION | Attributes Wake and Cohn |
| SRC-24 | 3·2·2·3·2·3·1·2 | CAUTION | Impact not collected |
| SRC-25 | 1·1·1·2·0·1·2·1 | RISK | Q&A; votes available |
| SRC-26 | 1·1·1·2·0·1·2·1 | RISK | Q&A; no references |
| SRC-27 | 1·1·1·2·1·1·2·1 | CAUTION | Q&A; cites Scrum Guide |
| SRC-29 | 2·3·2·2·2·2·1·2 | CAUTION | Survey n = 50, pretest, threats stated |

**Academic** (Design · Conduct · Analysis · Conclusions).

| SRC | Scores | Status | Blocking justification |
|---|---|---|---|
| SRC-01 | 2·2·2·2 | COVERED | Case study design stated; limits stated |
| SRC-02 | 2·1·1·2 | CAUTION | Kitchenham SLR design and screening counts stated; synthesis method thin |
| SRC-03 | 2·1·1·2 | CAUTION | Action research stated; "early validation" with limits |
| SRC-05 | 1·1·1·1 | CAUTION | Experience report; no study design; outcome counts without analysis. **Blocks → override (AD-10)** |
| SRC-06 | 1·1·0·1 | RISK | Experience report; "we have come to learn" without data. **Blocks → override (AD-10)** |
| SRC-28 | 2·2·1·2 | CAUTION | Framework plus 8-practitioner validation; threats discussed |
| SRC-32 | 2·1·1·1 | CAUTION | Illustrative case family only; conclusions not tested. **Blocks → excluded** |
| SRC-38 | 1·1·1·1 | CAUTION | Methodology shown on one example. **Blocks → excluded** |

Override reason (AD-10): SRC-05 and SRC-06 are first-party records of review instruments in use at a named organisation. The research question asks what organisations use. They are cited only for evidence of use.

### E.4 Extraction records (included sources)

| SRC | Type | Key findings related to PICOC | INS | Limitations noted by source |
|---|---|---|---|---|
| SRC-01 | academic | 8 practitioners; replies covered 33% of 30 issues on average; problem-oriented reply 29/30 (§5.1). IEEE 830 criteria used | INS-01, 04 | Single case; small sample (§7) |
| SRC-02 | academic | 26 studies; frameworks INVEST, QUS, ISO 25010, IEEE 830, USQM, linguistic | INS-01, 02 | Future work on AI methods |
| SRC-03 | academic | MADR template; action-research validation in one OSS project | INS-07 | "further enhancements being required" |
| SRC-04 | grey t1 | Nine steps; outputs risks, non-risks, sensitivity and tradeoff points; risk = unmade decision; prerequisite QA requirements and architecture spec | INS-08, 12 | Inputs often vague; method elicits them |
| SRC-05 | academic (override) | Technical Approach Review; PRE (non-binding) and PRR (binding); checklists grown from failures; 55 PRRs, 10 needing meetings (H1 2012) | INS-09, 10, 11, 12 | Reviewer preparation time |
| SRC-06 | academic (override) | Global ORR checklist and dashboard; compared with SRC-13; "very similar" | INS-10 | No data reported |
| SRC-07 | grey t1 | ADRs: context, decision, consequences; adopted by agile teams | INS-07 | Opinion column |
| SRC-08 | grey t3 | 24 questions in 5 groups incl. "adequate basis for design?" | INS-01 | None stated |
| SRC-09 | grey t3 | Sections; non-goals definition; alternatives; 3-of-5 decision test; review forms | INS-05, 11 | Experience-based |
| SRC-10 | grey t3 | Goals/non-goals; alternatives fixed section; final when implementation starts | INS-05 | Draft |
| SRC-11 | grey t2 | PR ≤ 1 page; FAQ ≤ 5 pages; silent reading; seniors speak last | INS-06 | Company source |
| SRC-12 | grey t2 | Internal FAQs incl. options rejected, disappointment, one-way doors | INS-06, 11, 12 | Slides |
| SRC-13 | grey t1 | Ten categories incl. External dependencies; circa 2005 | INS-10 | Abridged |
| SRC-14 | grey t1 | Items justified by past launch problems; review depth by risk; 30% low-risk by 2008 | INS-10, 12 | Checklist growth; skipping under pressure |
| SRC-15 | grey t1 | Generic checklist templates bootstrap per-launch checklists | INS-10 | None stated |
| SRC-16 | grey t1 | PRR phases; outcomes; early engagement in design | INS-10 | None stated |
| SRC-17 | grey t2 | Status lifecycle; "at least three options"; stakeholder advice | INS-07, 11 | Obsolete page |
| SRC-18 | grey t2 | Issue, Decision, Status, Positions (not exhaustive) | INS-07, 11 | None |
| SRC-19 | grey t3 | Decision, context, ramifications; list serious alternatives; supersede, never edit | INS-07, 11 | None |
| SRC-20 | grey t2 | ADRs in Nygard format in use (3 ADRs) | INS-07 | None |
| SRC-21 | grey t2 | DoR items; INVEST for PBI quality; risk of accepting unready items | INS-02, 03 | None |
| SRC-22 | grey t2 | DoR definition; basis to push back; based on INVEST | INS-02, 03 | None |
| SRC-23 | grey t2 | INVEST definition; Wake 2003 | INS-02 | None |
| SRC-24 | grey t1 | 1998 ATAM method report | INS-08 | — |
| SRC-25 | grey t2 | UI design needed to estimate stories | INS-03 | Opinion |
| SRC-26 | grey t2 | Wireframes needed to estimate; design work before sprint | INS-03 | Opinion |
| SRC-27 | grey t2 | Do not accept work the team cannot complete; counter-view on flexibility | INS-03 | Opinion |
| SRC-28 | academic | Three quality areas; criteria "could be incorporated into the team's 'Definition of Ready'" | INS-01, 02 | 8 practitioners; threats discussed |
| SRC-29 | grey t1 | Survey n = 50 (33 decision makers); documentation valued, no tool; unclear requirements impair decisions | INS-07 | Needs more empirical assessment |

---

## Output Schema (F7)

| # | Rule | Check | Result | Evidence |
|---|---|---|---|---|
| 1 | OVR-01 | ≥ 1 `BusinessGoals.*` | **pass** | Metadata, §6, Handoff (canonical lines 273, 278) |
| 2 | OVR-02 | ≥ 1 Workflow ID | **pass** | `Workflows.EngineeringDocumentation` (canonical line 1113) |
| 3 | OVR-06 | Handoff, all fields | **pass** | ClickUp = "not published" |
| 4 | OVR-12 | mlr ≤ 8 pages | **pass** | 3,370 words (body 3,076 + App. A 185 + App. D 109; mermaid excluded) ≈ 6.7 pages + 1 diagram page = 7.7 ≤ 8 |
| 5 | OVR-13 | Grilled review pass offered | **pass (simulated)** | Offered to the proxy; declined (AD-13); Appendix D item 5 |
| 6 | OVR-16 | A B C D in order; E present | **pass** | All present |
| 7 | OVR-17 | Claims cite SRC-NN; all in Appendix B | **pass** | §5, §6 cite SRC-01–SRC-29; B lists SRC-01–SRC-39 |
| 8 | OVR-18 | Short sentences, lists | **pass** | Body in lists and tables |
| 9 | OVR-20 | Protocol recorded | **pass** | §1, §2 (amendment AD-08 declared) |
| 10 | OVR-21 | PRISMA counts reconcile; academic/grey split | **pass** | §3, E.1 trace, E.2 totals. Non-literature shown as third class (F2) |
| 11 | OVR-22 | Scores, worst-of, blocks excluded or overridden, dispositions | **pass** | E.3; SRC-05/06 overrides with reason; SRC-32/38 excluded. IC/EC exclusions not scored (F4) |
| 12 | OVR-23 | Every INS has verdict + confidence | **pass** | §6, 12 INS with arithmetic |
| 13 | OVR-24 | Mapping only | **n/a** | mlr |
| 14 | OVR-25 | SIGSOFT 8 Essential | **pass** | Table below |
| 15 | OVR-26 | SRC-NN has accessible text; counts trace | **pass** | Every SRC link opened; not-retrieved records have no SRC-NN; E.1 trace |

**ACM SIGSOFT "Systematic Reviews" — 8 Essential attributes (A7):**

| # | Essential attribute | Present? | Evidence |
|---|---|---|---|
| 1 | identifies type of review (e.g. case survey, critical review, meta-analysis, meta-synthesis, scoping review) | **pass** | Multivocal literature review (Metadata, §2) |
| 2 | presents step-by-step, systematic, replicable description of search process including search terms | **pass** | §2; E.1 with syntax per channel, caps, dates |
| 3 | defines clear selection criteria | **pass** | §2 IC1–IC4, EC1–EC7 |
| 4 | specifies the data extracted from each primary study; explains relationships to research questions | **pass** | E.4 fields tied to PICOC |
| 5 | describes in detail how data were extracted and synthesized (can be qualitative or quantitative) | **pass** | §5 method line; E.4 |
| 6 | describes coding scheme(s) and their use | **pass (thin)** | INS-NN coding (§5, Appendix A); one level only |
| 7 | clear chain of evidence from the extracted data to the answers to the research question(s) | **pass** | E.4 → §5 → §6 (SRC refs, arithmetic) → delta table |
| 8 | presents conclusions or recommendations for practitioners/non-specialists | **pass** | §8 |

PRISMA flow and quality assessment are Desirable in SIGSOFT; this mode requires both (declared extension).

---
---

# Outside the review proper

## Simulated author decisions

| # | Mode step | Decision | Basis |
|---|---|---|---|
| AD-01 | Opening | RQ verbatim from the brief; keywords per survey families A–E | Task brief; survey §1 |
| AD-02 | Opening | Origin spike; originating request verbatim | Task brief, D16 |
| AD-03 | Opening | `BusinessGoals.OperationalEfficiency` (primary: "better context to make faster, better decisions"), `BusinessGoals.ProcessOptimisation` | Canonical lines 273–281 |
| AD-04 | Opening | `Workflows.EngineeringDocumentation` | Canonical lines 380, 1113 |
| AD-05 | Anchor 2 | Keep `mlr` under a ~35-minute search cap; declare limitations (D26) | D21, D26 |
| AD-06 | Anchor 2 | Known items K1–K5 as in §2, plus INVEST/DoR and ADR coverage | Task brief, D24 |
| AD-07 | Anchor 2 | Channels: OpenAlex, arXiv, Crossref; web, Stack Exchange. Caps: 10 (5 for Crossref). Per-channel syntax translation accepted | Tools available; time box |
| AD-08 | Anchor 3 | Amend protocol during screening: add EC6 (derivative/superseded) and EC7 (no identifiable title) | Tier-3 admission let template farms and untitled exports into the set |
| AD-09 | Anchor 3 | All screen-1 and screen-2 decisions as proposed; tier calls: magazine column t1, company sites and wikis t2, personal sites t3, Wiegers PDF t3 | Garousi Table 7 nearest category |
| AD-10 | Anchor 4 | Override academic block for SRC-05, SRC-06: first-party organisational records; evidence of use only. No override for SRC-32, SRC-38 | D23 |
| AD-11 | Anchor 4 | All proposed scores confirmed | — |
| AD-12 | Anchor 3.5 | Start set SRC-01, SRC-03, SRC-05 (one per stream: requirements, decisions, reviews) | Task brief: 2–3 key academic papers |
| AD-13 | OVR-13 | Review pass offered; declined by proxy; deferred to real author | No live author |
| AD-14 | Anchor 6 | Verdicts and confidence as computed by D25; no manual adjustment, even where the result looks generous (INS-08) | Test the rule as written |

## Run 3 confirmation (re-score under D28–D30)

No new searches or sources. Re-scores existing sources and verdicts under decisions
D28 (confidence rule v2), D29 (Impact "unknown" excluded from worst-of), D30
(academic vs grey by peer review, not venue). Mode file version: HEAD after step 5c.

---

### (a) Sources reclassified under D30 (academic → grey)

Three arXiv deposits were classified as academic in run 2. Under D30 — academic
requires confirmed peer review — they reclassify to grey tier-1 (unreviewed
preprints / experience reports).

| SRC | Run-2 type | D30 type | New grey scores (Auth·Meth·Obj·Date·Pos·Nov·Imp·Out) | D29 (excl. Impact) | New status | Run-2 status | Change |
|---|---|---|---|---|---|---|---|
| SRC-05 | academic (preprint) — override | grey tier-1 | 2·2·1·2·1·2·1·2 | worst-of 2·2·1·2·1·2·2 = 1 | CAUTION | CAUTION (academic) | No status change; academic block removed |
| SRC-06 | academic (preprint) — override | grey tier-1 | 2·1·1·2·1·1·1·2 | worst-of 2·1·1·2·1·1·2 = 1 | CAUTION | RISK (academic) | RISK → CAUTION |
| SRC-28 | academic (preprint) | grey tier-1 | 2·2·2·2·2·2·1·2 | worst-of 2·2·2·2·2·2·2 = 2 | COVERED | CAUTION (academic) | CAUTION → COVERED |

**SRC-05 and SRC-06** were included via academic override (AD-10). Under D30 they are
grey with no blocking, so the override reason is no longer needed; they are simply
included as grey tier-1.

**Note on SRC-32** (arXiv:2505.00688, excluded academic block): under D30 it would
reclassify to grey. If grey, no blocking would have applied and it may have been
included. No new sources are added in this run; this is noted for future reference.

---

### (b) E.3 statuses recomputed under D29 (Impact "unknown" excluded from worst-of)

Only sources where the exclusion of Impact 1 from worst-of changes the status are shown.

| SRC | Scores (Auth·Meth·Obj·Date·Pos·Nov·**Imp**·Out) | Impact | Remaining worst-of | Old status | New status |
|---|---|---|---|---|---|
| SRC-24 | 3·2·2·3·2·3·**1**·2 | 1 (not collected) | 2 (COVERED) | CAUTION | **COVERED** |
| SRC-28 | (reclassified — see §a) | 1 (unknown) | 2 (COVERED) | CAUTION | **COVERED** |
| SRC-29 | 2·3·2·2·2·2·**1**·2 | 1 (unknown) | 2 (COVERED) | CAUTION | **COVERED** |
| SRC-05 | (reclassified — see §a) | 1 (unknown) | 1 (CAUTION) | CAUTION | CAUTION |
| SRC-06 | (reclassified — see §a) | 1 (unknown) | 1 (CAUTION) | RISK | CAUTION |

All other grey sources with Impact 1 have at least one other criterion scored 0 or 1
that already determines the status; excluding Impact 1 does not change their status.

---

### (c) Verdict confidence recomputed under D28

Rule: start high (4). Deduct −1 for: most supporting sources RISK (strict majority
>50%); single independent producer; no source reports outcomes/effects; conflicting
evidence; low Madgicx fit. Floor: very low (1).

Same-producer pairs used in the single-producer test: SRC-05/SRC-06 (Cusick/one
org), SRC-09/SRC-10 (Ubl/one author), SRC-11/SRC-12 (Amazon/one org),
SRC-04/SRC-24 (Kazman–Klein group, CMU/SEI).

| INS | Instrument | Old arithmetic | New arithmetic (D28) | Old level | New level |
|---|---|---|---|---|---|
| INS-01 | Requirements review checklist | 4 −1 R/C (3/4) = 3 | 4 −0 (1/4 RISK, not majority) = 4 | moderate | **high** |
| INS-02 | INVEST Estimable | 4 −1 R/C (4/4) = 3 | 4 −0 (1/5 RISK) −1 no-outcomes = 3 | moderate | moderate |
| INS-03 | Definition of Ready | 4 −1 R/C (5/5) −1 conflict = 2 | 4 −1 RISK (3/5: SRC-21,25,26) −1 no-outcomes −1 conflict = 1 | low | **very low** |
| INS-04 | Problem-coverage check | 4 −1 single = 3 | 4 −1 single-producer (SRC-01) = 3 | moderate | moderate |
| INS-05 | Design-doc non-goals | 4 −1 R/C (2/2) = 3 | 4 −1 RISK (2/2) −1 same-author (Ubl) −1 no-outcomes = 1 | moderate | **very low** |
| INS-06 | PR/FAQ internal FAQ | 4 −1 R/C (2/2) = 3 | 4 −0 (1/2 RISK, not majority) −1 same-org (Amazon) −1 no-outcomes = 2 | moderate | **low** |
| INS-07 | ADR for ARB outcome | 4 −1 R/C −1 conflict −1 low-fit = 1 | 4 −1 RISK (4/7: SRC-17,18,19,20) −1 conflict −1 low-fit = 1 | very low | very low |
| INS-08 | ATAM output vocabulary | 4 −0 (1/2 R/C, not majority) = 4 | 4 −0 (0/2 RISK) −1 same-group (CMU/SEI) −1 no-outcomes = 2 | high | **low** |
| INS-09 | Technical approach review | 4 −1 R/C −1 single = 2 | 4 −0 (SRC-05 → CAUTION; 0 RISK) −1 single-producer = 3 | low | **moderate** |
| INS-10 | Readiness review / launch checklist | 4 −1 R/C (6/6) −1 low-fit = 2 | 4 −0 (0/6 RISK; SRC-05,06 → CAUTION) −1 low-fit = 3 | low | **moderate** |
| INS-11 | Alternatives considered | 4 −1 R/C (6/6) = 3 | 4 −1 RISK (5/6: SRC-09,12,17,18,19) = 3 | moderate | moderate |
| INS-12 | Risk / failure prompt | 4 −1 R/C (3/4) = 3 | 4 −0 (1/4 RISK: SRC-12 only) = 4 | moderate | **high** |

---

### (d) Counts

| Metric | Before D28–D30 | After D28–D30 |
|---|---|---|
| Verdicts triggering "weak sources" deduction | 11 / 12 | 4 / 12 (INS-03, 05, 07, 11) |
| Grey sources reaching COVERED | 1 (SRC-04) | 4 (SRC-04, SRC-24, SRC-28, SRC-29) |

---

### (e) Verdict and survey delta

No adopt/adapt/reject verdict changes. Evidence base is unchanged.

Confidence label changes and their effect on the survey delta:

| INS | Survey item | Old level | New level | Delta |
|---|---|---|---|---|
| INS-01 | (contributes to R2 DoR adequacy check) | moderate | high | upward |
| INS-03 | R2 Definition of Ready component | low | very low | downward |
| INS-05 | R1 non-goals | moderate | very low | significant downward |
| INS-06 | (PR/FAQ internal FAQ) | moderate | low | downward |
| INS-08 | R6 ARB outcome vocabulary (ATAM) | high | low | significant downward |
| INS-09 | (technical approach review) | low | moderate | upward |
| INS-10 | N1 staged readiness review | low | moderate | upward |
| INS-12 | R3 risk/failure prompt | moderate | high | upward |

**R1** (non-goals): INS-05 drops to very low (single author, no outcomes, both
sources RISK). The instrument still carries evidence; confidence reflects the thin
source base.

**R3** (risk prompt): INS-12 improves to high — RISK source is SRC-12 only (1 of 4);
SRC-04 and SRC-14 report outcomes; multiple producers.

**R6** (ATAM vocabulary): INS-08 drops to low — SRC-04 and SRC-24 are the same
research group (one producer) and neither reports effect data. The adopt verdict
stands; confidence is a more honest reflection of the evidence.

---

## Mode test findings (run 2)

Line numbers: `modes/investigations/systematic-literature-review.md` at `baccc25`.

| # | Mode section / line | Problem | What I did | Suggested fix | Step 5c status |
|---|---|---|---|---|---|
| F1 | Output Schema L917; config OVR-26 | **fixed** — config OVR-26 updated to "accessible full text opened before inclusion; a link or DOI alone does not suffice"; sources without full text counted as "not retrieved" and receive no SRC-NN | config.yml OVR-26 reworded in this commit | — | fixed earlier (step 5b) |
| F2 | §3.3 L295–306; template L737–738 | **missing** — no class for database records that are not literature (datasets, errata, review letters, conference abstracts). Magazines are tier-1 grey per Garousi, but *IEEE Software* is usually seen as academic | Third class "non-literature" at Identification; magazine columns tier-1 grey | Add a non-literature class; rule for magazines | **fixed in step 5c** — §3.3 tier table; non-literature class; magazines tier-1 |
| F3 | §3.3 L297–298 vs §4.4 L453–465 | **unworkable asymmetry** — experience reports on arXiv are "academic" and hit the Design/Conclusions block. The same content as a blog enters grey with no gate. Needed overrides (SRC-05/06) | Override with reason | Classify unrefereed experience reports as grey, or add an evidence-of-use path | **fixed in step 5c** — D30: unreviewed preprints and experience reports → tier-1 grey; asymmetry removed |
| F4 | §4.4 L488–491; OVR-22 | **unclear** — "every assessed source" scored: does this include sources excluded at full text on IC/EC grounds? | Not scored; marked "not scored" | Say quality scoring applies only to sources passing IC/EC | **fixed in step 5c** — §4.4 and OVR-22 (mode + config) clarified |
| F5 | §4.2 L414, L417–419; §4.3 | **unworkable** — Impact 1 (unknown) maps to CAUTION, so worst-of caps every grey source without metrics at CAUTION. Only SRC-04 reached COVERED | Applied literally | Treat Impact "unknown" as excluded from worst-of, or score status on the other 7 criteria | **fixed in step 5c** — D29: Impact 1 excluded from worst-of |
| F6 | §6.2 L587–598 (D25) | **unworkable** — "majority RISK/CAUTION" fired on 11 of 12 verdicts (constant −1). "Single source" counts documents, not producers: one author (SRC-09/10) or one group (SRC-04/24) escapes it. INS-08 reached high with no effect evidence | Applied literally (AD-14); flagged | Count independent producers; add a CERQual-style "relevance / adequacy" deduction for no effect evidence | **fixed in step 5c** — D28: RISK only; independent producers; no-outcomes deduction |
| F7 | Anchor 2 L234–240 (D24) | **unclear** — is a known item satisfied by the instrument or the exact source? Survey pages (Wake xp123, Nygard, workingbackwards.com) were not returned; other sources for the same instruments were | Counted instrument-level hits as found | State the granularity | **fixed in step 5c** — Anchor 2: instrument/practice must be found; different but equivalent source counts |
| F8 | Anchor 2 L234–240 vs OVR-20 L251–253 | **unclear** — the known-item check needs a first search pass "before strings are finalised", but no search may run before the protocol is fixed | Treated the first pass as identification under the fixed protocol | Say first-pass rows are identification; widened strings add new rows | **fixed in step 5c** — D31: protocol fixed → first identification pass = known-item check → widen if needed |
| F9 | §3.3 L308–311 | **missing** — with tier 3 admitted (D22), web top-N fills with templates, content farms and untitled exports. No screening rule handles derivative grey | Added EC6, EC7 mid-review (AD-08) | Add a standard derivative-content exclusion to Anchor 2 | **fixed in step 5c** — D32: standard mlr EC in Anchor 2 (derivative content; no identifiable author/title) |
| F10 | §3.1 L270 | **unclear** — "Run the query exactly as recorded": databases differ (arXiv `abs:` fields; Crossref has no phrase search) | Logged per-channel translations | Allow recorded per-channel translations (SIGSOFT treats non-identical queries as acceptable) | **fixed in step 5c** — §3.1: per-database syntax translation permitted; log translated string |
| F11 | §3.2 L289–291 | **worked, with gap** — "same title + same author" caught Medium reposts and O'Reilly mirrors; republication under a different title is not covered | Flagged manually | Add "same content, different host" as a dup case | **fixed in step 5c** — §3.2: same content, different host/title added as duplicate case |
| F12 | Template App. B L837–839 | **missing** — no field for the host the text was read from when it differs from the identified record (SRC-08, SRC-24) | Wrote both in the Link column | Add "Text opened at" | **fixed in step 5c** — Appendix B template: "Text opened at" column added |
| F13 | Template §4 L745–751 vs App. B | **duplication** — §4 repeats App. B status and disposition. With 39 SRC rows it costs body budget | Grouped §4 by status | Make §4 a summary by status, detail in App. B | **fixed in step 5c** — template §4 now summarises by status group; App. B holds per-source detail |
| F14 | config OVR-12; Output Schema row 4 | **worked, tight** — counting rule clear. 3,370 words + 1 diagram = 7.7 pages with 12 INS and a 29-source synthesis; little headroom for a full (≥ 2-week) mlr | Counted per config | Consider moving §4 into App. B (F13) | deferred — OVR-12 budget not changed; F13 fix reduces body content and addresses the headroom concern |
| F15 | §4.2 L408 | **unclear** — Authority anchors conflate org and author: a well-published individual with no org (Wiegers) can score only 1 | Scored 1 | Separate author and org paths | **fixed in step 5c** — §4.2: score producer as author+org; state which; fallback to either if only one is present |
| F16 | §4.2 L434–439 | **missing** — academic anchors assume primary studies; SLRs (SRC-02) have no fitting anchors | Scored with primary anchors | Note secondary-study reading of Design | **fixed in step 5c** — §4.2: note added for secondary studies (Design=protocol quality, Conclusions=synthesis traceability) |
| F17 | §3.5 L333–335 | **unclear** — start set = "included studies"; no guidance to choose a subset under a time box, or whether override inclusions may seed | One per stream incl. SRC-05 (AD-12) | Allow a declared start subset | **fixed in step 5c** — §3.5: start set guidance: most-cited included academic sources + known items, 2–5 papers; declare subset under time box |
| F18 | §6.2 L594–598 | **worked** — fit criteria now discriminate: INS-07 and INS-10 got low fit | — | — | worked |
| F19 | Anchor 2 L234–240 | **worked** — the known-item check moved the strings to families C–E; R3, R5, R6 were assessed | — | — | worked |
| F20 | Appendix E L858–892 | **worked** — E.1–E.4 held all records outside the budget | — | — | worked |

### Regression check (run-1 findings resolved in `baccc25`)

| Run-1 # | Fix | Held in practice? |
|---|---|---|
| 1 | Stale "later step" notes removed | yes |
| 2 | Artefact name pattern | yes |
| 3 | Pre-protocol probes | yes (L1–L4b) |
| 4 | Hits reported / records taken columns | yes |
| 5 | "not reported by tool" | yes |
| 6 | Retrieval vs identification rows | yes (L43–L50) |
| 7 | Retrieval hosts outside rule | yes (SEI, uv.mx) |
| 8 | Academic/grey by source type | yes, with gaps (F2, F3) |
| 9 | PRISMA box P extension | yes |
| 10 | Appendix E | yes |
| 11 | SRC-NN at full-text assessment | yes |
| 12 | Link vs full text | yes — config OVR-26 updated to "accessible full text opened" (F1 fixed) |
| 13 | Tier 3 scored, not excluded | yes (SRC-08, 09, 10, 19) |
| 14 | Grey Methodology not blocking | yes |
| 15 | Override rule (D23) | yes (SRC-05/06); asymmetry F3 |
| 16 | Impact unknown = 1 | yes, but caps status at CAUTION (F5) |
| 17 | Outlet re-anchored to tiers | yes |
| 18 | (worked) | not exercised |
| 19 | Confidence rule (D25) | yes, mechanically; discrimination weak (F6) |
| 20 | Fit criteria | yes (F18) |
| 21 | Known-item check | yes (F19); granularity F7 |
| 22 | Time-boxed mlr | yes |
| 23 | Truncated snowballing | yes |
| 24 | OpenAlex/S2 named for forward snowballing | yes |
| 25 | §7 reference typo | yes |
| 26 | OVR-13 simulated | yes |
| 27 | OVR-12 counting | yes |
| 28–30 | (worked) | not exercised |
