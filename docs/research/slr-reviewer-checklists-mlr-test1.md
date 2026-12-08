# Systematic Literature Review: Instruments for Judging Upstream-Document Adequacy for Engineering Commitment

> **Status:** Worked example (TODO step 5). This file tests `modes/investigations/systematic-literature-review.md` by running one `mlr` review end to end. There was no live author. A Claude author proxy took the author decisions, and each one is listed under "Simulated author decisions" at the end. The mode-test results are under "Mode test findings", after the review proper.

## Metadata

| Field | Value |
|---|---|
| Review method | mlr |
| Time box | One working session (2026-12-08). Reduced demonstration, not a ≥ 2-week spike. See §7 |
| Origin | spike |
| Originating request | docs/research/SURVEY-reviewer-checklists.md (v1, 2026-10-09) |
| BusinessGoals | `BusinessGoals.ProcessOptimisation`; `BusinessGoals.OperationalEfficiency` |
| Workflow ID | `Workflows.EngineeringDocumentation` |
| Date | 2026-12-08 |
| Author | Claude (author proxy, simulated; no live author) |

---

## 1. Research Question & PICOC

**Research question:** What do software organisations use to judge whether an upstream document (initiative, PRD, epic, milestone) is adequate for a tech lead to commit engineering effort?

| PICOC component | Statement |
|---|---|
| Population | Tech leads and engineering teams in software organisations who receive upstream work items or documents (initiative, PRD, epic, feature, story) |
| Intervention | Human-applied instruments for judging adequacy before commitment: readiness gates (Definition of Ready, INVEST), requirements-quality checklists and frameworks, PRD and design-doc review checklists |
| Comparison | Judging by document-quality criteria alone (statement-level quality), against judging by sufficiency for the commitment decision (survey §2). Baseline: unstructured reviewer judgement |
| Outcome | Ability to estimate or commit. Rework, carry-over and misalignment. Coverage of stakeholder needs |
| Context | Industry. Agile and hybrid product software. Any team size |

---

## 2. Protocol

**Review method:** mlr (Garousi, Felderer & Mäntylä 2019). Search, screening, scoring and synthesis were done by one reviewer.

**Search strings:**
1. S1 (academic): `("definition of ready" OR "ready for development" OR "story readiness")`
2. S2 (academic): `("requirements quality" OR "user story quality") AND (checklist OR criteria OR framework) AND agile`
3. S3 (web): `"definition of ready" checklist epic engineering readiness criteria`
4. S4 (web): `PRD review checklist engineering "non-goals" design doc readiness before estimating`
5. S5 (Q&A): `"definition of ready"`
6. S6 (Q&A): `requirements ready estimate checklist`

**Sources searched:**
1. OpenAlex API, `title_and_abstract.search` filter. Academic database. Ordered by relevance; top 25 records taken per string (effort-bounded stop rule, Garousi Guideline 8).
2. arXiv API, `abs:` fields. Academic database. All records taken.
3. General web search (Claude WebSearch tool). Grey literature. Every returned link taken.
4. Stack Exchange API: `pm.stackexchange` and `softwareengineering`. Grey literature, tier 2 (Q&A). All records taken.
5. Snowballing per Wohlin (2014). The start set was SRC-01 only. One backward iteration used its reference list. One forward iteration used OpenAlex `cites:` as the "Google Scholar or equivalent".

**Inclusion criteria:**
1. IC1: English.
2. IC2: Any date.
3. IC3: Academic (peer-reviewed, research report, preprint or thesis), or grey literature in Garousi tier 1 or 2. Standards count as tier-1 grey literature (local rule).
4. IC4: The source defines, evaluates, or documents an organisation's use of a human-applied set of criteria. Those criteria judge whether an upstream work item or document is ready, or adequate, for engineering estimation or commitment.

**Exclusion criteria:**
1. EC1: Off-topic or not about software. Applied with IC1 to non-English records.
2. EC2: Tier-3 grey literature: blogs, personal sites, gists, and self-published agent or prompt files. Also unattributed documents. This is an unconditional exclusion at screening (mode Anchor 4.4).
3. EC3: The primary contribution is an automated (NLP, ML or LLM) quality-checking technique.
4. EC4: Abstract only, poster, tutorial or dataset.
5. EC5: The population is students or teaching only.
6. EC6: No accessible full text ("not retrieved").

**Declared reductions (time box):** two academic indexes, and no ACM DL, IEEE Xplore or Scopus. Semantic Scholar returned HTTP 429. A top-25 cap was applied on OpenAlex. Snowballing ran one iteration from a one-paper start set, and the Wohlin stop rule was not reached. Screening used a single reviewer. Impact metrics were not collected.

---

## 3. PRISMA 2020 Flow

PRISMA 2020 (Page et al. 2021, A6). Counts come from the search log (Appendix B.2). See Appendix C for the mermaid script. The "Other methods" column carries dedup and title-screen counts because the mode screens these records too. This extends the PRISMA template.

```mermaid
flowchart TD
  subgraph DB ["Via databases and registers (academic)"]
    A["Records identified\nDatabases n=59 (OpenAlex 50 · arXiv 9) · Registers n=0\n(reported hits 229; top-25 cap on OpenAlex)"]
    B["Records removed before screening\nDuplicates n=1 · Other n=0"]
    C["Records screened n=58"]
    D["Records excluded n=46"]
    E["Reports sought for retrieval n=12"]
    F["Reports not retrieved n=8"]
    G["Reports assessed for eligibility n=4"]
    H["Reports excluded\nEC3 automated technique n=2"]
  end
  subgraph OTHER ["Via other methods (grey / snowballing)"]
    P["Records identified\nWebsites n=48 (grey) · Citation searching n=77 (academic)\nDuplicates removed n=9 · Excluded at title screen n=87"]
    Q["Reports sought n=29"]
    R["Reports not retrieved n=14"]
    S["Reports assessed n=15"]
    T["Reports excluded n=11\nGrey: Methodology < 2 n=10\nAcademic: Design/Conclusions < 2 n=1"]
  end
  A --> B --> C
  C --> D
  C --> E
  E --> F
  E --> G
  G --> H
  G --> incl["Studies included n=6\nAcademic n=2 · Grey n=4\nReports of included studies n=6"]
  P --> Q --> R
  Q --> S --> T
  S --> incl
```

**Academic vs grey split:**
1. Identification: academic 136 (databases 59 + citation searching 77); grey 48. Total 184.
2. Included: academic 2 (SRC-01, SRC-02); grey 4 (SRC-03 to SRC-06).
3. The 4 grey inclusions are author overrides of a Methodology block (§4). Without them the review includes 2 academic and 0 grey.

**Reconciliation:** 184 − 10 duplicates = 174 screened. 174 − 133 excluded = 41 sought. 41 − 22 not retrieved = 19 assessed. 19 − 13 excluded = 6 included.

---

## 4. Quality Summary

The rubric follows mode Anchor 4: 0–3 per criterion, worst-of over statuses. Per-criterion scores are in Appendix B.4.

| SRC-NN | Title (short) | Type | Rubric status | Disposition |
|---|---|---|---|---|
| SRC-01 | Quality framework for agile requirements | academic (tech report) | CAUTION | included |
| SRC-02 | User story quality in practice | academic | COVERED | included |
| SRC-03 | Microsoft playbook — Definition of Ready | grey (tier 2) | RISK | included — author override of Methodology block |
| SRC-04 | GitLab Handbook — Definition of Ready | grey (tier 2) | RISK | included — author override of Methodology block |
| SRC-05 | HHS TTADP wiki — Definition of Ready | grey (tier 2) | RISK | included — author override of Methodology block |
| SRC-06 | NL Wallet docs — Definition of Ready | grey (tier 2) | RISK | included — author override of Methodology block |
| SRC-07 | Quality criteria for JIT requirements | academic | CAUTION | excluded — Design 1, Conclusions 1 (blocking) |
| SRC-08 | Multi-dimensional user story quality | academic | not scored | excluded at eligibility — EC3 |
| SRC-09 | Requirement quality assessment from user stories | academic | not scored | excluded at eligibility — EC3 |
| SRC-10 | Essential Scrum excerpt (DoR) | grey (tier 1) | RISK | excluded — Methodology 1 (blocking) |
| SRC-11 | Jama — effective PRD guide | grey (tier 2) | RISK | excluded — Methodology 1 (blocking) |
| SRC-12 | Mind the Product — PRD checklist | grey (tier 2) | RISK | excluded — Methodology 1 (blocking) |
| SRC-13 – SRC-19 | Stack Exchange Q&A (7 threads) | grey (tier 2) | RISK | excluded — Methodology 1 (blocking) |

**Override rationale (simulated author decision AD-09):** SRC-03 to SRC-06 are first-party records of an instrument in use at a named organisation. The research question asks what organisations *use*. These pages answer that directly, even though none states a method. They are cited only for evidence of use, never for evidence of effect. SRC-10 to SRC-19 are not first-party records, so their blocks stand.

---

## 5. Synthesis

Method: narrative synthesis grouped by `INS-NN` (one reviewer). Each distinct instrument or criterion found in an extraction record (Appendix B.5) was given an `INS-NN`. No vote-counting. Grey sources are evidence of use only.

**INS-01 — Definition of Ready (team-owned entry checklist).**
1. SRC-03, SRC-04, SRC-05 and SRC-06 each publish a DoR. All four apply it to a user story before sprint planning or estimation.
2. SRC-01 recommends putting its quality criteria into the team's DoR (§IV).
3. Agreement: every source puts the DoR at story level. None defines readiness for an epic, initiative or milestone.
4. Gap: no included source measures whether a DoR changes outcomes.

**INS-02 — Readiness defined as "enough to estimate".**
1. SRC-03 says the story "needs to have enough detail to estimate the work".
2. SRC-04 says the DoR applies "before being considered for estimation or inclusion into a sprint". It also calls a story feasible only if it fits one sprint, and otherwise it must be split.
3. SRC-06 lists "Story has been given points" as a readiness item.
4. SRC-01 includes INVEST, which contains Estimable, among its user-story criteria (§IV).
5. Agreement: readiness is judged against the team's ability to estimate, not against the document's form.
6. Gap: no source gives a graded verdict ("estimable with contingency"). No source routes a "not estimable" outcome anywhere.

**INS-03 — Explicit scope boundaries and exclusions.**
1. SRC-05 requires that "any explicit exclusions are documented" as out of scope or handled by other stories.
2. SRC-06 requires that everyone understands "goal, scope, and expected outcome". It does not require exclusions to be listed.
3. Gap: only one source asks for exclusions explicitly, and only at story level.

**INS-04 — Dependencies identified before commitment.**
1. SRC-03 asks whether the story is blocked by other work or another team's deliverable.
2. SRC-05 requires known dependencies to be documented, but they need not be resolved before the sprint.
3. SRC-06 requires dependencies identified as "blocked by" relations.
4. Disagreement: SRC-03 treats a blocked story as not ready. SRC-05 accepts a documented but unresolved dependency.

**INS-05 — Tailorable quality framework for agile requirements.**
1. SRC-01 groups criteria into Completeness, Uniformity, and Consistency & Correctness. It instantiates them for feature requests and user stories.
2. SRC-01 says each team should decide which criteria apply (§IV).
3. Limit: only the feature-request version was validated, with 8 practitioners (SRC-01 §VIII-D).

**INS-06 — Problem-coverage check against the upstream analysis.**
1. SRC-02 found that user-story requirements covered on average 33% of 30 stakeholder issues. A problem-oriented benchmark reply covered 29 (§5.1).
2. Practitioners still said their replies covered everything (SRC-02 §5.1).
3. Implication: an author's own sense that a document is complete is not reliable evidence. An external coverage check finds gaps that statement-level checks miss.
4. Limit: one case and 8 participants. The authors state the result does not generalise (SRC-02 §7).

**INS-07 — Template conformance ("As a … I want … so that …").**
1. SRC-01 adds "follow the standard user voice form" as a criterion for user stories.
2. SRC-02 reports that "so that" clauses were often hard to verify or trivial (§5.3, §6.1).
3. Disagreement: SRC-01 treats conformance as quality. SRC-02 shows conformant stories can still be inadequate.

**INS-08 — Graded (ordinal) criterion scores.**
1. SRC-01 Table II scores some criteria yes/no and others "very much / a little bit / not at all".
2. Gap: SRC-01 defers its scoring algorithm to future quantitative study. No included source tests a worst-of aggregation or a blocking subset.

**INS-09 — Testable acceptance criteria as a readiness item.**
1. SRC-03 asks for "clear and complete acceptance criteria" and asks whether they can be measured.
2. SRC-04 calls an item testable when acceptance criteria give an effective way to check it.
3. SRC-05 requires testable acceptance criteria covering all cases.
4. Agreement across all three. SRC-06 asks for a defined testing strategy instead.

**Cross-cutting gaps (PICOC):**
1. Population: no included source addresses initiative-, PRD- or milestone-level adequacy. All evidence is at story level.
2. Comparison: no source compares a quality-only judgement with a sufficiency-for-decision judgement.
3. Outcome: no source measures estimation accuracy or rework against instrument use.

---

## 6. Adoption Verdicts

Confidence uses CERQual-style levels (Lewin et al. 2018, A8). These are applied to verdicts — a declared adaptation of the mode. The basis is CERQual's four components: methodological limitations, coherence, adequacy and relevance.

| INS-NN | Instrument / approach | Verdict | Confidence | Rationale | SRC refs |
|---|---|---|---|---|---|
| INS-01 | Definition of Ready | adapt | low | Evidence: 4 RISK grey sources (use only) and 1 CAUTION academic. Coherent but story-level only. Fit: a stage-specific readiness check in Review mode serves `BusinessGoals.ProcessOptimisation` in `Workflows.EngineeringDocumentation`. Change: define readiness per decision point, not one team checklist. Cost: low (prose in a mode file) | SRC-01, SRC-03, SRC-04, SRC-05, SRC-06 |
| INS-02 | Readiness = enough to estimate | adapt | low | Evidence: 3 grey sources and 1 academic source agree. None is quality-strong. Fit: matches survey D2. Change: add the three-value estimability verdict and the routing that no source provides. Cost: medium (structural, with handoff wiring) | SRC-01, SRC-03, SRC-04, SRC-06 |
| INS-03 | Explicit exclusions | adapt | very low | Evidence: one grey source, story level only. Fit: same goal and workflow. Change: require an out-of-scope list at Brief, Epic and SRS level. Cost: low | SRC-05, SRC-06 |
| INS-04 | Dependencies identified | adopt | low | Evidence: 3 grey sources. They disagree on blocked vs documented dependencies. Fit: feeds ARB scoping. Adopt "documented"; let the reviewer decide whether a dependency blocks. Cost: low | SRC-03, SRC-05, SRC-06 |
| INS-05 | Tailorable agile quality framework | adapt | low | Evidence: one CAUTION academic source with a small validation. Fit: the three quality areas map onto existing OVR checks. Change: reuse the tailoring principle, not the feature-request criteria. Cost: low | SRC-01 |
| INS-06 | Problem-coverage check | adapt | low | Evidence: one COVERED academic case study, n = 8, one case. Fit: directly tests "adequate for a tech lead". Change: make the reviewer trace each upstream problem statement to downstream content. Cost: medium | SRC-02 |
| INS-07 | Template conformance as quality | reject | low | Evidence: SRC-02 shows conformant stories can be inadequate. SRC-01 offers no outcome evidence. Fit: form-checking does not answer the RQ. Cost of rejecting: none | SRC-01, SRC-02 |
| INS-08 | Graded ordinal scores | adapt | very low | Evidence: one source uses ordinal scales but has not validated them. Fit: supports a direction for survey R4, not its detail. Cost: medium | SRC-01 |
| INS-09 | Testable acceptance criteria | adopt | low | Evidence: 3 grey sources agree. Fit: already covered for SRS by OVR-14 stimulus/response; extend the check to Epic. Cost: low | SRC-03, SRC-04, SRC-05 |

**Delta against survey §6 (acceptance check):**

| Survey rec | This review | Basis |
|---|---|---|
| R1 non-goals / out-of-scope | **confirm (weak)** | INS-03 (SRC-05, SRC-06). Story level only. The survey's design-doc and Shape Up sources were not reached by these strings |
| R2 three-value estimability verdict | **confirm** | INS-02 (SRC-01, SRC-03, SRC-04, SRC-06). The graded verdict and its routing are new; no source has them |
| R3 "top three reasons this fails" | **not assessed** | No included source. PR/FAQ is outside this search's strings |
| R4 0–3, worst-of, blocking subset | **not confirmed** | INS-08 supports graded scores only (SRC-01). No evidence on worst-of or blocking |
| R5 alternatives considered | **not assessed** | No included source |
| R6 ARB outcome as ADR | **not assessed** | No included source. ADR source is a blog (EC2) |
| R7 stale ARB line | **out of scope** | An internal defect, not a literature question |
| New N1 | **new** — problem-coverage check in the Review mode | INS-06 (SRC-02) |
| New N2 | **new** — readiness items: documented dependencies and testable acceptance criteria at Epic level | INS-04, INS-09 |
| New N3 | **revise** — do not treat template conformance as adequacy | INS-07 (SRC-01, SRC-02) |

---

## 7. Limitations & Threats to Validity

1. **Time box.** One session, against a D21 spike default of ≥ 2 weeks. The method stays `mlr`, but coverage is that of a reduced search.
2. **Search coverage.** The strings target families A and B of the survey (requirements quality, readiness gates). Families C to E were not searched: narrative decision instruments, architecture evaluation and operational readiness. Because of this, R3, R5 and R6 are "not assessed", not "rejected".
3. **Database coverage.** Only OpenAlex and arXiv were used. ACM DL, IEEE Xplore and Scopus were not queried. Semantic Scholar was rate-limited (HTTP 429).
4. **Effort cap.** Only the top 25 OpenAlex records per string were screened, out of 164 and 56 reported hits.
5. **Retrieval.** 22 of 41 sought reports were not retrieved, through paywalls, bot challenges, repository timeouts and one repository serving the wrong PDF. The losses include likely key studies: Lucassen et al. 2016 (QUS), Power 2014 (DoR at Cisco) and Heck & Zaidman 2016 (SLR).
6. **Snowballing truncated.** One backward and one forward iteration from a one-paper start set. New candidates were still appearing, so the Wohlin stop rule was not met.
7. **Tier-3 exclusion.** Wake's INVEST article (found by backward snowballing) is a blog and was excluded at screening. The same rule would exclude several of the survey's own sources.
8. **Grey quality blocks.** All 14 assessed grey sources failed the Methodology block. Four were included by author override (§4). Without the override, the review has no grey evidence.
9. **Single reviewer.** There was no second screener and no inter-rater check. Author decisions were simulated.
10. **Impact not measured.** No impact metrics were collected, so every grey source scores Impact 0 (RISK).
11. **ARB-06.** Does not fire. No verdict recommends a path materially different from the survey. The review confirms or leaves unassessed; it does not contradict.

---

## 8. Recommendations / Next Steps

1. Proceed with survey R2 (INS-02). Add the three-value estimability verdict and its routing, which no source provides.
2. Proceed with R1 (INS-03), and note the evidence is weak. Re-run the search with family-C strings (design doc, non-goals, pitch, PR/FAQ) before relying on it.
3. Add a problem-coverage check to the Review mode (N1, INS-06). Trace each upstream problem statement to downstream content.
4. Add documented dependencies and testable acceptance criteria as Epic readiness items (N2, INS-04, INS-09).
5. Hold R4. Graded scoring has thin support (INS-08). Worst-of and blocking have none in this review.
6. Run a second `mlr` iteration before R3, R5 or R6 are treated as evidence-backed. Use the missed databases, family C–E strings, retrieval of the 22 missing reports, and snowballing to the stop rule.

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
| BusinessGoals | `BusinessGoals.ProcessOptimisation`; `BusinessGoals.OperationalEfficiency` |
| Workflow ID | `Workflows.EngineeringDocumentation` |
| Verdict summary | Adapt DoR and "enough to estimate" (low); adopt dependencies and testable AC (low); new problem-coverage check (low); reject template conformance as adequacy (low); survey R2 confirmed, R1 weakly confirmed, R4 not confirmed, R3/R5/R6 not assessed |
| Upstream provided | docs/research/SURVEY-reviewer-checklists.md (v1, 2026-10-09) |
| Produces | default-review, default-brief, default-srs |
| ClickUp URL | not published |
| Canonical version | governance-canonical.md — Glossary v0.4, Domains v0.3, generated 2026-10-07, commit e9e1022 |
| Status | Draft |

---

## Appendix A — Terms & Definitions

| Term | Definition |
|---|---|
| `SRC-NN` | Source identifier. Assigned to every full-text-assessed report, so each disposition can be traced. Only included sources are cited in synthesis |
| `INS-NN` | Instrument or approach identifier, assigned on extraction |
| PICOC | Population · Intervention · Comparison · Outcome · Context. Framing structure (Kitchenham & Charters 2007, A2, §5.3; attributed to Petticrew & Roberts) |
| Search log | Record of every search actually executed: query, source, date, hit count (Appendix B.2) |
| Grey literature | Sources not peer-reviewed. Documents from standards bodies are tier-1 grey literature (a local rule; Garousi's tiers do not list standards) |
| PRISMA 2020 | Reporting standard (checklist + flow diagram). Page et al. (2021), DOI 10.1136/bmj.n71 |
| DoR | Definition of Ready: a team-agreed checklist that a work item must meet before planning or estimation |
| Evidence of use | A first-party record showing that an organisation uses an instrument. It says nothing about the instrument's effect |
| Top-N cap | Effort-bounded stop rule: only the first N relevance-ordered records are taken from a search (Garousi Guideline 8) |

---

## Appendix B — References (SRC-NN)

### B.1 Sources

| SRC-NN | Full reference | Link / DOI | Type | Tier (grey) | Rubric status | Disposition |
|---|---|---|---|---|---|---|
| SRC-01 | Heck, P., Zaidman, A. (2014). A Quality Framework for Agile Requirements: A Practitioner's Perspective. TU Delft TUD-SERG-2014-006, arXiv:1406.4692 | [arXiv:1406.4692](https://arxiv.org/abs/1406.4692) | academic (tech report) | N/A | CAUTION | included |
| SRC-02 | Kuhail, M. A., Lauesen, S. (2022). User Story Quality in Practice: A Case Study. *Software* 1(3), 223–243 | [10.3390/software1030010](https://doi.org/10.3390/software1030010) | academic | N/A | COVERED | included |
| SRC-03 | Microsoft. Engineering Fundamentals Playbook — Definition of Ready. Last update 2025-09-26 | [microsoft.github.io/…/definition-of-ready](https://microsoft.github.io/code-with-engineering-playbook/agile-development/team-agreements/definition-of-ready/) | grey | 2 | RISK | included — override |
| SRC-04 | GitLab. The GitLab Handbook — Definition of Ready (Professional Services Delivery Methodology). Last modified 2026-09-24 | [handbook.gitlab.com/…/definition-of-ready](https://handbook.gitlab.com/handbook/customer-experience/professional-services-engineering/professional-services-delivery-methodology/definition-of-ready/) | grey | 2 | RISK | included — override |
| SRC-05 | HHS Head-Start-TTADP project. Definition of Ready (GitHub wiki). Last edited 2020-08-28 | [github.com/HHS/Head-Start-TTADP/wiki/Definition-of-Ready](https://github.com/HHS/Head-Start-TTADP/wiki/Definition-of-Ready) | grey | 2 | RISK | included — override |
| SRC-06 | NL Wallet. Way of working — Definition of Ready. Docs 0.8.0-dev, © 2025 | [minbzk.github.io/nl-wallet/…/definition-of-ready.html](https://minbzk.github.io/nl-wallet/main/way-of-working/definition-of-ready.html) | grey | 2 | RISK | included — override |
| SRC-07 | Heck, P., Zaidman, A. (2015). Quality criteria for just-in-time requirements: just enough, just-in-time? *JIT RE 2015*, 1–4. IEEE | [10.1109/JITRE.2015.7330170](https://doi.org/10.1109/JITRE.2015.7330170); text: [TU Delft repository](https://repository.tudelft.nl/record/uuid:d542076d-d635-4a38-b9d5-abe06c706570) | academic | N/A | CAUTION | excluded — blocking (Design, Conclusions) |
| SRC-08 | Wang, T., Wang, C., Li, T., Liu, Z., Zhai, Y. (2022). User Story Quality Assessment Based on Multi-dimensional Perspective: A Preliminary Framework. iStar'22, CEUR Vol-3231 | [ceur-ws.org/Vol-3231/iStar22_paper_2.pdf](https://ceur-ws.org/Vol-3231/iStar22_paper_2.pdf) | academic | N/A | not scored | excluded — EC3 |
| SRC-09 | Xu, X., Dou, Y., Qian, L., et al. (2023). A Requirement Quality Assessment Method Based on User Stories. *Electronics* 12(10), 2155 | [10.3390/electronics12102155](https://doi.org/10.3390/electronics12102155) | academic | N/A | not scored | excluded — EC3 |
| SRC-10 | Rubin, K. S. *Essential Scrum* — excerpt on Definition of Ready. InformIT, 2012-07-25 | [informit.com/articles/article.aspx?p=1928232&seqNum=5](https://www.informit.com/articles/article.aspx?p=1928232&seqNum=5) | grey | 1 | RISK | excluded — Methodology |
| SRC-11 | Jama Software. How to Write an Effective Product Requirements Document (PRD). Undated | [jamasoftware.com/…](https://www.jamasoftware.com/requirements-management-guide/writing-requirements/how-to-write-an-effective-product-requirements-d) | grey | 2 | RISK | excluded — Methodology |
| SRC-12 | Gupta, A. (2024-08-13). Ditch the PRD template and embrace the PRD checklist. Mind the Product | [mindtheproduct.com/…](https://www.mindtheproduct.com/ditch-the-prd-template-and-embrace-the-prd-checklist/) | grey | 2 | RISK | excluded — Methodology |
| SRC-13 | What should a proper Ready for Sprint definition contain? Software Engineering SE, 2013-07-23 | [SE q/205796](https://softwareengineering.stackexchange.com/questions/205796/what-should-a-proper-ready-for-sprint-definition-contain) | grey | 2 | RISK | excluded — Methodology |
| SRC-14 | Definition of Ready (DoR). Project Management SE, 2020-02-24 | [PM q/28234](https://pm.stackexchange.com/questions/28234/definition-of-ready-dor) | grey | 2 | RISK | excluded — Methodology |
| SRC-15 | How to incorporate UX/UI in sprint correctly when mockups are required to estimate a story? PM SE, 2021-05-20 | [PM q/31614](https://pm.stackexchange.com/questions/31614/how-to-incorporate-ux-ui-in-sprint-correctly-when-mockups-are-required-to-estima) | grey | 2 | RISK | excluded — Methodology |
| SRC-16 | Definition of Ready and Done in a Waterfall-Scrum Process. PM SE, 2019-08-14 | [PM q/27007](https://pm.stackexchange.com/questions/27007/definition-of-ready-and-done-in-a-waterfall-scrum-process-global-definition-as) | grey | 2 | RISK | excluded — Methodology |
| SRC-17 | How to write DoD or definition of ready for ML tasks? PM SE, 2023-01-12 | [PM q/34605](https://pm.stackexchange.com/questions/34605/how-to-write-dod-definition-of-done-or-definition-of-ready-for-ml-tasks) | grey | 2 | RISK | excluded — Methodology |
| SRC-18 | Approval gates in Agile delivery teams. PM SE, 2020-03-10 | [PM q/28353](https://pm.stackexchange.com/questions/28353/approval-gates-in-agile-delivery-teams) | grey | 2 | RISK | excluded — Methodology |
| SRC-19 | Definition of Done/Definition of Ready — Shared for the whole organization? SE, 2019-08-29 | [SE q/396679](https://softwareengineering.stackexchange.com/questions/396679/definition-of-done-definition-of-ready-shared-for-the-whole-organization) | grey | 2 | RISK | excluded — Methodology |

Stack Exchange threads (SRC-13 to SRC-19) were read through the Stack Exchange API (`/questions/{id}` and `/answers`, `filter=withbody`). The WebFetch tool is blocked on those domains.

### B.2 Search log

All searches ran on 2026-12-08. "Hit count" is as reported by the tool. "Taken" is the number of records that entered PRISMA.

| # | Query | Source | Date | Hit count | Taken | Purpose |
|---|---|---|---|---|---|---|
| L1 | `"definition of ready" requirements` | Semantic Scholar API | 2026-12-08 | none — HTTP 429 | 0 | availability probe |
| L2 | `all:"definition of ready"` | arXiv API | 2026-12-08 | 0 | 0 | availability probe |
| L3 | `search="definition of ready"` | OpenAlex API (all fields) | 2026-12-08 | 767 | 0 | availability probe; superseded by L4 |
| L4 | S1 | OpenAlex `title_and_abstract.search` | 2026-12-08 | 164 | 25 | identification |
| L5 | S2 | OpenAlex `title_and_abstract.search` | 2026-12-08 | 56 | 25 | identification |
| L6 | S1 as `abs:` fields | arXiv API | 2026-12-08 | 8 | 8 | identification |
| L7 | S2 as `abs:` fields | arXiv API | 2026-12-08 | 1 | 1 | identification |
| L8 | S3 | Web search (WebSearch tool) | 2026-12-08 | not reported by tool | 20 (links returned) | identification |
| L9 | S4 | Web search (WebSearch tool) | 2026-12-08 | not reported by tool | 17 (links returned) | identification |
| L10 | S5 | Stack Exchange API, pm.stackexchange | 2026-12-08 | 9 | 9 | identification |
| L11 | S5 | Stack Exchange API, softwareengineering | 2026-12-08 | 2 | 2 | identification |
| L12 | S6 | Stack Exchange API, pm.stackexchange | 2026-12-08 | 0 | 0 | identification |
| L13 | S6 | Stack Exchange API, softwareengineering | 2026-12-08 | 0 | 0 | identification |
| L14 | Reference list of SRC-01 (backward, iteration 1) | SRC-01 full text | 2026-12-08 | 37 references | 37 | citation searching |
| L15 | `cites:W1496446822` (SRC-01; forward, iteration 1) | OpenAlex API | 2026-12-08 | 40 | 40 | citation searching |
| L16 | `"Ready for a sprint? Comparing Literature & Practice for the 'Definition of Ready'"` | Web search | 2026-12-08 | not reported by tool | 0 | retrieval lookup only |
| L17 | 16 known-item lookups (DOI, title or work ID) for open-access locations | OpenAlex API | 2026-12-08 | n/a | 0 | retrieval lookup only |
| L18 | Preprint and node lookups for `526fj` | OSF API | 2026-12-08 | n/a | 0 | retrieval lookup only |

**Trace to PRISMA:** databases 59 = L4 + L5 + L6 + L7 (25 + 25 + 8 + 1). Websites 48 = L8 + L9 + L10 + L11 + L12 + L13 (20 + 17 + 9 + 2 + 0 + 0). Citation searching 77 = L14 + L15 (37 + 40).

### B.3 Screening log

Record numbers are each search's result order (L4 #1 = first OpenAlex record for S1).

**Duplicates (10):** L7 #1 = L4/L5 record "A Quality Framework for Agile Requirements" (L5 #12). L8 #2 = L8 #4 (same Microsoft playbook page on two hosts). L8 #17 = L8 #4 (third-party copy; manual review, same title and text). L9 #5 = L9 #4 (same file, versioned URL). L14 [35] = L5 #3 (Heck figshare dataset). L15 #9, #16, #23, #37, #39 = L5 #5, #23, #15, #1, #6.

**Screen 1 — excluded (133):**

| Search | Records | Reason |
|---|---|---|
| L4 | #3–8, #10, #13–22, #24, #25 (19) | EC1 off-topic (energy, mining, medicine, tourism, chemistry, management) |
| L4 | #9 | IC1 non-English (Portuguese) |
| L5 | #1, #2, #4, #7, #9, #11, #13, #16, #22 (9) | EC3 automated (LLM, NLP, ML) assessment |
| L5 | #3, #19 | EC4 dataset; tutorial |
| L5 | #8, #18, #20, #21, #23, #24, #25 (7) | EC1 not an adequacy-judging instrument |
| L6 | #1–8 (8) | EC1 off-topic |
| L8 | #3 | EC2 unattributed document export |
| L8 | #5, #7, #9, #12, #13, #14, #16, #20 (8) | EC2 tier 3 (vendor or personal blogs, gist, forum post, personal gitbook) |
| L8 | #11 | EC5 student course page |
| L8 | #19 | EC1 off-topic by title ("Overview of Features") |
| L9 | #1–4, #6–12, #14–16 (14) | EC2 tier 3 (blogs, dev.to, self-published agent skill or prompt files, npm package notes) |
| L10 | #4, #5, #6, #7 (4) | EC1 off-topic (Jira DoD, Stacey matrix, motivation, predictions) |
| L14 | [32] Wake 2003 INVEST (xp123) | EC2 tier 3 (blog). Opened during snowballing; excluded by rule |
| L14 | [11] Génova et al. 2013 | EC3 automated (citing context) |
| L14 | [12] Knauss & El Boustani 2008 | EC4 two-page poster |
| L14 | 26 others | EC1 off-topic (OSS process, requirements evolution, bug reports, glossary and certification models, SMART goals) |
| L15 | #3, #5, #7, #8, #11, #14, #15, #17, #24, #26, #36 (11) | EC3 automated |
| L15 | #22, #25, #30, #31, #32, #40 (6) | IC1 non-English |
| L15 | #34 | EC5 teaching |
| L15 | #10, #12, #13, #19, #20, #21, #27, #28, #29, #35, #38 (11) | EC1 writing, specification or tooling method, not an adequacy instrument |

Totals: databases 20 + 18 + 8 = 46. Websites 11 + 14 + 4 = 29. Citation 29 (L14) + 29 (L15) = 58. All 133.

**Screen 2 — not retrieved (22):**

| Record | Reason |
|---|---|
| L4 #1 Dalton 2018, *Definition of Ready* (Apress) | No OA location (OpenAlex); paywall |
| L4 #2 Power 2014, DoR at Cisco (LNBIP 179) | No OA location; Springer returned a bot-challenge page |
| L4 #11 Wagenaar 2024, *Ready for a sprint?* (OSF) | OSF node holds only supplementary files (literature list, interview protocol, extraction form), not the report |
| L4 #12 van Riesen & Wagenaar 2024 (Utrecht) | Repository timed out (three attempts) |
| L4 #23 Diebold et al. 2018, ICSSP | No OA; Fraunhofer repository bot protection |
| L5 #10 Hallmann 2020, LNBIP | OA per OpenAlex; Springer bot-challenge page |
| L5 #14 Scott et al. 2021, LNBIP | No OA location |
| L5 #15 Tona et al. 2022, *Scrumlity* | No OA location |
| L8 #1 EG A/S Confluence DoR | Login wall |
| L8 #18 de Beer & Guernsey, *Ready* (Leanpub sample) | DoR chapters 17–19 not in sample |
| L14 [8] IIBA BABOK; [9] Agile Extension to BABOK | No free full text; not attempted (time box) |
| L14 [10] IEEE Std 830-1998 | Paywalled standard; not attempted (time box) |
| L14 [13] Kamata & Tamai 2007, RE | No OA location |
| L14 [28] Philippo et al. 2013 | Leiden repository served a different paper's PDF |
| L14 [33] Pichler 2010 (book) | No free full text; not attempted (time box) |
| L14 [34] Davis et al. 1993 | No OA location |
| L15 #1 Lucassen et al. 2016, QUS (REJ) | OA per OpenAlex; Springer bot challenge; Utrecht mirror timed out |
| L15 #2 Lucassen et al. 2015, RE | Utrecht repository timed out |
| L15 #4 Heck & Zaidman 2016, SLR (SQJ) | No OA location |
| L15 #6 Medeiros et al. 2018, JSS | No OA location |
| L15 #33 Tona et al. 2023, *Scrumlity* | Publisher download timed out |

**Screen 2 — assessed and excluded (13):** SRC-07 (blocking), SRC-08 and SRC-09 (EC3, found at full text), SRC-10 to SRC-19 (Methodology block, not overridden).

### B.4 Rubric scores

**Grey (Garousi Table 7 criteria; mode Anchor 4.2).** Order of scores: Authority · Methodology · Objectivity · Date · Position · Novelty · Impact · Outlet.

| SRC | Scores | Status | Methodology justification (blocking) |
|---|---|---|---|
| SRC-03 | 2 · 1 · 1 · 3 · 1 · 1 · 0 · 1 | RISK | Aim stated ("enough detail to estimate"); caveats stated; no method. Objectivity 1: cites only Microsoft tooling docs |
| SRC-04 | 2 · 1 · 2 · 3 · 0 · 1 · 0 · 1 | RISK | Aim stated; no method or limits; no references |
| SRC-05 | 2 · 1 · 2 · 3 · 0 · 1 · 0 · 1 | RISK | Aim stated; no method; wiki revision history makes the date traceable |
| SRC-06 | 2 · 1 · 2 · 3 · 0 · 1 · 0 · 1 | RISK | Aim stated; no method; versioned docs (older versions kept) |
| SRC-10 | 2 · 1 · 2 · 2 · 0 · 1 · 0 · 2 | RISK | Aim stated; checklist labelled "an example"; no method in excerpt |
| SRC-11 | 1 · 1 · 0 · 0 · 0 · 0 · 0 · 1 | RISK | Aim stated; no method; vendor promotes own product; undated |
| SRC-12 | 2 · 1 · 1 · 2 · 1 · 1 · 0 · 1 | RISK | Aim stated; method is "what's worked for me", anecdotal; limits stated |
| SRC-13 – SRC-19 | 1 · 1 · 1 · 2 · 1 · 1 · 0 · 1 (each) | RISK | Question states an aim; answers give opinion or experience with no method. SRC-14 and SRC-16 answers cite third parties only in passing |

**Academic (Kitchenham & Charters groupings; mode Anchor 4.2).** Order of scores: Design · Conduct · Analysis · Conclusions.

| SRC | Scores | Status | Design / Conclusions justification (blocking) |
|---|---|---|---|
| SRC-01 | 2 · 2 · 1 · 2 | CAUTION | Design: framework derived from literature plus a stated practitioner validation (8). Conclusions follow and limits are stated (§VIII-D). Analysis of feedback not justified |
| SRC-02 | 2 · 2 · 2 · 2 | COVERED | Design: qualitative case study stated (§3). Conclusions tied to case data, with limits in §7. No replication data, so Analysis is not 3 |
| SRC-07 | 1 · 1 · 1 · 1 | CAUTION | Design: study only sketched (83 students, 570 requests; details deferred to another report). Conclusions mostly claims and open questions — blocks |

All proposed scores were confirmed by the author proxy (AD-11).

### B.5 Extraction records (included sources)

| SRC | Source type | Key findings related to PICOC | Instruments | Limitations noted by the source |
|---|---|---|---|---|
| SRC-01 | academic | Three quality areas (Completeness, Uniformity, Consistency & Correctness). User stories add INVEST and the user-voice template. Teams pick the criteria that apply. Criteria "could be incorporated into the team's 'Definition of Ready'" (§IV). Table II mixes yes/no and three-level ordinal scores | INS-01, INS-02, INS-05, INS-07, INS-08 | Only 8 participants; possible positive bias (§VIII-D); only the feature-request version was validated; scoring algorithm left to future work |
| SRC-02 | academic | Eight practitioners wrote requirements from one analysis report. User-story replies covered on average 33% of 30 issues; the benchmark covered 29 (§5.1). Practitioners believed their replies were complete. "So that" clauses were often hard to verify (§5.3). None traced business goals (§5.4) | INS-06, INS-07 | Single case, small sample, author bias; not generalisable (§7) |
| SRC-03 | grey t2 | DoR is a team agreement that a story has "enough detail to estimate". Items: input details, clear and complete acceptance criteria, business need, measurable criteria, size, blocked-by | INS-01, INS-02, INS-04, INS-09 | Keep items broadly applicable; update the list when missing information keeps affecting planning |
| SRC-04 | grey t2 | DoR is the criteria a story meets "before being considered for estimation or inclusion into a sprint". Ready means clear, testable and feasible (fits one sprint, else split). DoR is story-level; DoD is sprint- or release-level | INS-01, INS-02, INS-09 | None stated |
| SRC-05 | grey t2 | Testable acceptance criteria covering all cases. UI designs linked. Scope boundaries clear, with explicit exclusions documented. Known dependencies documented but not necessarily resolved | INS-01, INS-03, INS-04, INS-09 | Judged "to the satisfaction of the team" |
| SRC-06 | grey t2 | Story pointed. Goal, scope and expected outcome understood. Testing strategy defined. Design assets available. Dependencies identified as "blocked by" | INS-01, INS-02, INS-03, INS-04 | None stated; story level only |

### B.6 Method and upstream references (not review sources)

1. Garousi, V., Felderer, M., Mäntylä, M. V. (2019). *IST* 106, 101–121. DOI 10.1016/j.infsof.2018.09.006 — verified-references A1.
2. Kitchenham, B., Charters, S. (2007). EBSE-2007-01, v2.3 — A2.
3. Wohlin, C. (2014). EASE '14, Article 38. DOI 10.1145/2601248.2601268 — A3.
4. Page, M. J., et al. (2021). PRISMA 2020. *BMJ* 372, n71. DOI 10.1136/bmj.n71 — A6.
5. Ralph, P., et al. (2021). Empirical Standards for SE Research, "Systematic Reviews". arXiv:2010.03525 — A7.
6. Lewin, S., et al. (2018). GRADE-CERQual. *Implementation Science* 13(S1), 2. DOI 10.1186/s13012-017-0688-3 — A8.
7. Upstream: docs/research/SURVEY-reviewer-checklists.md (v1, 2026-10-09).

---

## Appendix C — Diagram Scripts

### PRISMA 2020 Flow

```mermaid
flowchart TD
  %% Counts from Appendix B.2 search log; reconciled in §3.
  subgraph DB ["Via databases and registers (academic)"]
    A["Records identified\nDatabases n=59 (OpenAlex 50 · arXiv 9) · Registers n=0\n(reported hits 229; top-25 cap on OpenAlex)"]
    B["Records removed before screening\nDuplicates n=1 · Other n=0"]
    C["Records screened n=58"]
    D["Records excluded n=46"]
    E["Reports sought for retrieval n=12"]
    F["Reports not retrieved n=8"]
    G["Reports assessed for eligibility n=4"]
    H["Reports excluded\nEC3 automated technique n=2"]
  end
  subgraph OTHER ["Via other methods (grey / snowballing)"]
    P["Records identified\nWebsites n=48 (grey) · Citation searching n=77 (academic)\nDuplicates removed n=9 · Excluded at title screen n=87"]
    Q["Reports sought n=29"]
    R["Reports not retrieved n=14"]
    S["Reports assessed n=15"]
    T["Reports excluded n=11\nGrey: Methodology < 2 n=10\nAcademic: Design/Conclusions < 2 n=1"]
  end
  A --> B --> C
  C --> D
  C --> E
  E --> F
  E --> G
  G --> H
  G --> incl["Studies included n=6\nAcademic n=2 · Grey n=4\nReports of included studies n=6"]
  P --> Q --> R
  Q --> S --> T
  S --> incl
```

---

## Appendix D — TODO List

1. Retrieve the 22 "not retrieved" reports through an institutional route. Priority: Lucassen et al. 2016 (QUS), Power 2014, Heck & Zaidman 2016 (SLR), Medeiros et al. 2018.
2. Run family C–E search strings (design doc, non-goals, PR/FAQ, pitch, ATAM, launch checklist) before treating R3, R5 or R6 as evidence-backed.
3. Query ACM DL, IEEE Xplore or Scopus. Retry Semantic Scholar with an API key.
4. Continue snowballing from SRC-02 and newly included papers until the Wohlin stop rule is met.
5. The real author should take the OVR-13 grilled review pass. Confirm or revise every simulated author decision.

---

## Output Schema (F7)

| # | Rule | Check | Result | Evidence |
|---|---|---|---|---|
| 1 | OVR-01 | ≥ 1 `BusinessGoals.*` term | **pass** | Metadata, Handoff, §6 |
| 2 | OVR-02 | ≥ 1 Workflow ID | **pass** | `Workflows.EngineeringDocumentation` |
| 3 | OVR-06 | Handoff, all fields populated | **pass** | Handoff (ClickUp = "not published", as the template allows) |
| 4 | OVR-12 | mlr body ≤ 8 pages; B and C excluded | **pass** | `wc -w` gives 3,299 words from Metadata to the end of Appendix A (mermaid excluded) plus 106 for Appendix D: about 3,400 words, or 6.8 pages. With the §3 diagram (1 page) the total is about 7.8 pages, which is ≤ 8. The Output Schema is not counted (finding 27) |
| 5 | OVR-13 | Grilled review pass offered | **pass (simulated)** | Offered to the author proxy, who declined (AD-13). Must be offered to the real author (Appendix D item 5) |
| 6 | OVR-16 | Appendices A B C D present, in order | **pass** | All four present; D lists open items |
| 7 | OVR-17 | Every claim cites `SRC-NN`; every `SRC-NN` in Appendix B | **pass** | §5 and §6 cite SRC-01 to SRC-06; B.1 lists SRC-01 to SRC-19; method references in B.6 |
| 8 | OVR-18 | Short sentences; lists; no paragraph > 4 lines | **pass** | Body is in lists and tables |
| 9 | OVR-20 | Protocol recorded | **pass** | §1 PICOC; §2 strings, sources, IC/EC, method |
| 10 | OVR-21 | PRISMA flow, counts at every stage, academic vs grey split | **pass** | §3; Appendix C; B.2 trace line. "Other methods" boxes extended (finding 9) |
| 11 | OVR-22 | Scored 0–3, worst-of, blocking sources excluded, disposition recorded | **fail (strict)** | Scores, statuses and dispositions recorded (B.4, §4). SRC-03 to SRC-06 are blocked but included by author override. The check text "blocking sources excluded" is not met. Mode Anchor 4 drill-in allows the override (finding 15) |
| 12 | OVR-23 | Every `INS-NN` has a verdict and confidence | **pass** | §6, INS-01 to INS-09 |
| 13 | OVR-24 | Mapping only | **n/a** | Method is mlr |
| 14 | OVR-25 | SIGSOFT 8 Essential self-check | **pass** | Table below |
| 15 | OVR-26 | Every `SRC-NN` has a retrievable link/DOI; every count traces to the log | **pass** | B.1 links were all opened on 2026-12-08. B.2 trace line. Not-retrieved records have no SRC-NN |

**ACM SIGSOFT "Systematic Reviews" — 8 Essential attributes (A7):**

| # | Essential attribute | Present? | Evidence |
|---|---|---|---|
| 1 | identifies type of review (e.g. case survey, critical review, meta-analysis, meta-synthesis, scoping review) | **pass** | Multivocal literature review (mlr), Metadata and §2 |
| 2 | presents step-by-step, systematic, replicable description of search process including search terms | **pass** | §2 strings and sources; B.2 log with endpoints, fields, caps and dates |
| 3 | defines clear selection criteria | **pass** | §2 IC1–IC4, EC1–EC6; B.3 applies them per record |
| 4 | specifies the data extracted from each primary study; explains relationships to research questions | **pass** | B.5 fields (findings related to PICOC, instruments, limitations) |
| 5 | describes in detail how data were extracted and synthesized (can be qualitative or quantitative) | **pass** | §5 method line: single reviewer, narrative synthesis by INS-NN, no vote-counting |
| 6 | describes coding scheme(s) and their use | **pass (thin)** | INS-NN coding: one code per distinct instrument, shared across sources (§5, Appendix A). No second-level codes |
| 7 | clear chain of evidence from the extracted data to the answers to the research question(s) | **pass** | B.5 → §5 INS → §6 verdicts with SRC refs → §6 delta table |
| 8 | presents conclusions or recommendations for practitioners/non-specialists | **pass** | §8 |

PRISMA flow (OVR-21) and quality assessment (OVR-22) are Desirable in SIGSOFT, not Essential. This mode requires both (declared extension).

---
---

# Outside the review proper

## Simulated author decisions

No live author was present. A Claude author proxy took each decision below, using the survey's framing. The user should review them.

| # | Mode step | Decision | Basis |
|---|---|---|---|
| AD-01 | Opening | Research question taken verbatim from the survey's purpose; keywords: definition of ready, readiness, requirements quality, user story quality, PRD review, non-goals | Survey metadata "Purpose" |
| AD-02 | Opening | Origin = spike; originating request recorded verbatim as given in the task | Task brief |
| AD-03 | Opening | `BusinessGoals.ProcessOptimisation` (primary), `BusinessGoals.OperationalEfficiency` | Canonical lines 274–279: "replace a manual step with a governed, automated one"; "better context to make faster, better decisions" |
| AD-04 | Opening | Workflow `Workflows.EngineeringDocumentation` [engdocs] | Canonical line 381/1113; the only OperX docs workflow |
| AD-05 | Anchor 1 | PICOC as in §1. Comparison = quality-only judgement vs sufficiency-for-decision (survey §2) | Survey §2 |
| AD-06 | Anchor 2 | Accept `mlr` (D21 spike default) despite a one-session time box | Task brief: keep the method mlr |
| AD-07 | Anchor 2 | Sources: OpenAlex + arXiv (academic), web search + Stack Exchange (grey); top-25 cap; one snowball iteration each way from SRC-01 | Tools available; time box |
| AD-08 | Anchor 3 | All screen-1 and screen-2 decisions confirmed as proposed, including tier calls: vendor blogs tier 3, organisation docs and wikis tier 2, Mind the Product tier 2, InformIT book excerpt tier 1 | Garousi Table 7 nearest category |
| AD-09 | Anchor 4 | Override the Methodology block for SRC-03 to SRC-06: first-party organisational records; cited for evidence of use only | RQ asks what organisations use |
| AD-10 | Anchor 4 | No override for SRC-07 (workshop position paper) or SRC-10 to SRC-19 (not first-party records) | Evidence-of-use rule in AD-09 |
| AD-11 | Anchor 4 | All proposed rubric scores confirmed | — |
| AD-12 | Anchor 6 | Verdicts and confidence levels in §6 confirmed | — |
| AD-13 | OVR-13 | Grilled review pass offered and declined by the proxy; deferred to the real author | No live author |
| AD-14 | Anchor 3.5 | Snowball start set = SRC-01 only (SRC-02 not snowballed) | Time box |

## Mode test findings

Line numbers refer to `modes/investigations/systematic-literature-review.md` at HEAD c4a2fed.

| # | Mode section / line | Problem | What I did | Suggested fix |
|---|---|---|---|---|
| 1 | Before you begin L13–14, L26; Grilling L84–85; Opening L101–102; L872–877 | **unclear** — stale text says Anchors 3–6, the rubric and OVR-01 extension are "defined in a later step". They now exist, and config already lists the mode under OVR-01 | Ignored the stale notes | Delete "defined in later steps" and the OVR-01 remark; trim the step 6/7 placeholder to what is still pending |
| 2 | Output L563–564 | **contradictory** — artefact name `slr-[topic-slug]-[method]-v[N].md` vs TODO step 5 path `slr-reviewer-checklists-mlr.md` | Used the TODO path | Align one to the other; say whether `-vN` is mandatory |
| 3 | Web-access check L12–19; L249–250 | **missing** — the check covers "web search" only. It does not cover academic APIs, rate limits (Semantic Scholar 429) or paywalls. Probing tools before the protocol is fixed technically breaks "no search before protocol" | Logged three probes (L1–L3) separately; kept them out of PRISMA | Allow pre-protocol availability probes, logged with purpose "probe" and excluded from counts |
| 4 | Search log L255–261 | **missing** — only "Hit count". There is no field for records actually taken when a tool caps results or an effort-bounded stop rule applies. So it is unclear whether PRISMA Identification means reported hits or records taken | Added "Taken" and "Purpose" columns; PRISMA uses "taken" and shows reported hits in the box | Add both columns; require the stop rule (Garousi Guideline 8) in the protocol |
| 5 | L259 | **unclear** — the web search tool reports no total | Recorded "not reported by tool" plus links returned | State this convention in the mode |
| 6 | L249–263 | **missing** — "every search" is logged, but lookups to locate full text (title or DOI lookups) are not identification searches | Logged as "retrieval lookup only" (L16–L18) | Distinguish identification, snowball and retrieval rows |
| 7 | L263 | **unclear** — "never add sources not in the protocol" — retrieval needed publisher and repository sites outside the protocol | Treated retrieval hosts as outside the rule | Scope the rule to identification sources |
| 8 | L289–290, L659 | **unclear** — the academic vs grey split has no stated basis (channel or source type). OpenAlex returned theses and book chapters (grey by Garousi); arXiv returned a tech report | Split by channel at Identification, by type at Included; classed the tech report as academic | Define the basis; add a rule for tech reports, theses and preprints |
| 9 | Template L627–656 vs Anchor 3.2/3.3, L300 | **contradictory** — the PRISMA "other methods" column has no dedup or screening boxes (true to PRISMA), but the mode requires dedup and title screening of grey and snowball records. Counts cannot reconcile on the template alone | Put dedup and screen-out counts into box P | Add the two counts to box P in the template, as a declared PRISMA extension |
| 10 | Output template L568–806 | **missing** — no place for the search log, screening log, per-criterion rubric scores or extraction records, though Anchors 3–5 and OVR-21/22/26 require them | Put them in Appendix B.2–B.5 (excluded from budget) | Add explicit appendix subsections and state their budget treatment |
| 11 | L62–63 vs L756–758, L415 | **contradictory** — "SRC-NN — sources included" vs an Appendix B with an included/excluded Disposition column | Gave an SRC-NN to every full-text-assessed report; cited only included ones in synthesis | Say SRC-NN is assigned at full-text assessment |
| 12 | L283–286, L829 | **unclear** — "without a retrievable link/DOI" conflates having a DOI with having accessible text. 22 reports had DOIs or links but no accessible text | Treated as "not retrieved"; no SRC-NN | Reword to "no accessible full text" |
| 13 | L410–413, L373 | **unworkable for mlr** — tier 3 is an unconditional exclusion. Practitioner instruments are often published on blogs: Wake's INVEST (found by snowballing) was excluded, and the survey's ADR and Google design-doc sources would be too. Garousi scores outlet type (tier 3 = 0); it does not exclude on it. This clashes with the mode's own MLR definition (L53) | Applied the rule; recorded the loss in §7 | Make outlet a scored criterion, or exempt first-party records by the instrument's originator |
| 14 | L404–408 | **unworkable** — the Methodology block (< 2) stopped all 14 assessed grey sources. DoR pages, Q&A and vendor guides state an aim but no method. Without override the `mlr` has zero grey sources, so it is effectively an `slr` | Author override for four first-party records (AD-09); evidence of use only | Separate evidence-of-use claims (no methodology block) from evidence-of-effect claims (block applies) |
| 15 | L415–417 vs L423, L825 | **contradictory** — disposition "included = passed blocking" vs drill-in "does the author want to override?". The Output Schema row "blocking sources excluded" then fails automatically on any override | Overrode; marked OVR-22 fail (strict) | State whether override-to-include is allowed. If it is, change the OVR-22 check to "excluded or override recorded with reason" |
| 16 | L372, L389–397 | **unworkable** — Impact 0 = "no impact metrics available". Collecting backlinks or alt-metrics per source is impractical, so worst-of makes every grey source RISK and the status stops discriminating | Scored 0; noted in §7 | Allow Impact "n/a" (excluded from worst-of) when metrics cannot be obtained |
| 17 | L373 | **unclear** — Outlet 3 = "academic peer-reviewed venue" in a grey-only rubric; a grey source cannot reach 3, and tier 2 caps at CAUTION | Scored by tier (t1 = 2, t2 = 1) | Re-anchor outlet type to tiers only |
| 18 | L382–387 | worked well — the academic rubric anchors were clear, and the blocking subset gave a decisive, defensible result (SRC-07) | — | — |
| 19 | L511–520 | **missing** — CERQual levels are given, but there is no rule for mapping evidence strength, fit and cost to a level, and CERQual's four components are not mentioned | Used the four components informally (stated in §6) | Add a short mapping, e.g. one level down per serious concern on a component |
| 20 | L505–507 | **unclear** — Madgicx fit does not discriminate for a docs-tooling topic: every INS maps to the same goal and workflow | Stated fit once per verdict | Allow "fit" to name the consuming mode or OVR instead |
| 21 | L136–138 | **missing** — building strings from Intervention synonyms steered the search to DoR and requirements quality. It missed families C–E that the upstream survey had already found | Recorded as limitation; R3/R5/R6 "not assessed" | Add a known-item test: the strings must retrieve key sources already named upstream, or those sources join the start set |
| 22 | L160, L167–171 | **unclear** — D21 maps spike → mlr assuming ≥ 2 weeks, with no guidance when the time box is much shorter. There is no declared-deviation route for mlr (only for rapid) | Kept mlr; declared reductions in §2 and §7 | Add an mlr "reduced" deviation list, or suggest rapid when the time box is under N days |
| 23 | L304–305, L328 | **unworkable under time box** — "snowballing complete" is required, but the Wohlin stop rule needs open-ended iterations | One iteration each way; declared | Allow a declared truncation with the iteration count |
| 24 | L300–302 | worked — "Google Scholar or equivalent" let OpenAlex `cites:` stand in (Scholar has no API) | — | Name OpenAlex or Semantic Scholar as acceptable equivalents |
| 25 | L685 | **typo** — "See §6 Limitations" should be §7 | — | Fix the reference |
| 26 | L817 (OVR-13) | **unworkable without an author** — interactive by design | Simulated; deferred to the real author | None needed; note that worked examples must record it as simulated |
| 27 | L818, config OVR-12 | **unclear** — the budget does not say whether the Handoff, F5, Output Schema and appendices A and D count, or whether a diagram replaces its section's text or adds to it | Counted Handoff, F5 and Appendices A and D; excluded the Output Schema; diagram as +1 page. Result is about 7.8 pages, close to the limit | List exactly which sections count |
| 28 | L7–10 | worked — the prior-artefact check was clear. The survey has no `## Handoff`, so nothing was pre-loaded | — | — |
| 29 | L2–3, L106–112, Anchors 1–2 | worked well — protocol-first order, PICOC drill-ins and the PRISMA reconciliation drill-in (L317) made the counts auditable. The "never fabricate" rules (L19, L285, L855) gave clear direction when retrieval failed | — | — |
| 30 | L441–451 | worked — the extraction form fields were enough. The only gap is placement (finding 10) | — | — |
