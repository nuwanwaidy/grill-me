# Verified References — Systematic Literature Review mode

Date: 2026-12-07. Purpose: the source of record for every citation, criterion, count and scale the `systematic-literature-review` mode may use (TODO step 2). Anything not listed here as verified must not enter the mode.

**Status legend**

| Status | Meaning |
|---|---|
| verified | Primary (or author-hosted / publisher-registered) text opened; claim matches |
| correction needed | Source exists, but a cited detail or claim is wrong or imprecise; the correction is stated |
| unverifiable | Primary text could not be reached; the claim must not be used until it is |

Every link below was opened on 2026-12-07. DOI metadata was confirmed against the Crossref API (`api.crossref.org/works/<doi>`).

---

## A. Method sources

### A1. Garousi, Felderer & Mäntylä 2019 — MLR guidelines

| Field | Value |
|---|---|
| Reference | Garousi, V., Felderer, M., Mäntylä, M. V. (2019). Guidelines for including grey literature and conducting multivocal literature reviews in software engineering. *Information and Software Technology* 106, 101–121. |
| DOI | [10.1016/j.infsof.2018.09.006](https://doi.org/10.1016/j.infsof.2018.09.006) (Crossref: vol 106, pp 101–121, Feb 2019) |
| Text opened | Accepted-manuscript preprint [arXiv:1707.02553](https://arxiv.org/pdf/1707.02553). Publisher page (ScienceDirect) returns 403. Section/table numbers below are the preprint's. |
| Status | verified |

**Content the mode may use**

1. Three phases adopted from Kitchenham & Charters: planning, conducting, reporting the review (§3.4, Table 3). Typical MLR process diagram: Figure 7.
2. Planning (§4): establish the need for an MLR (§4.2); set the goal and research questions (§4.3).
3. Conducting (§5), five phases: search process (§5.1), source selection (§5.2), study quality assessment (§5.3), data extraction (§5.4), data synthesis (§5.5). Reporting: §6.
4. Grey-literature search routes (Guideline 7): general web search engines, specialised databases and websites, backlinks, contacting individuals directly.
5. Stopping criteria for grey-literature search (Guideline 8, §5.1.2): (1) theoretical saturation — no new concepts emerge; (2) effort bounded — only the top N search-engine hits; (3) evidence exhaustion — extract all the evidence.
6. Guideline 9: combine grey-literature inclusion/exclusion criteria with the quality criteria of Table 7. Guideline 10: integrate grey and formal source-selection processes.
7. Guideline 11: "Apply and adapt the criteria authority of the producer, methodology, objectivity, date, novelty, impact, as well as outlet control (e.g., see Table 7)"; no one-size-fits-all model.
8. **Table 7 — Quality assessment checklist of grey literature for software engineering** (20 questions):

| Criterion | Questions (verbatim) |
|---|---|
| Authority of the producer | Is the publishing organization reputable? E.g., the Software Engineering Institute (SEI) · Is an individual author associated with a reputable organization? · Has the author published other work in the field? · Does the author have expertise in the area? (e.g. job title principal software engineer) |
| Methodology | Does the source have a clearly stated aim? · Does the source have a stated methodology? · Is the source supported by authoritative, contemporary references? · Are any limits clearly stated? · Does the work cover a specific question? · Does the work refer to a particular population or case? |
| Objectivity | Does the work seem to be balanced in presentation? · Is the statement in the sources as objective as possible? Or, is the statement a subjective opinion? · Is there vested interest? E.g., a tool comparison by authors that are working for particular tool vendor · Are the conclusions supported by the data? |
| Date | Does the item have a clearly stated date? |
| Position w.r.t. related sources | Have key related GL or formal sources been linked to / discussed? |
| Novelty | Does it enrich or add something unique to the research? · Does it strengthen or refute a current position? |
| Impact | Normalize all the following impact metrics into a single aggregated impact metric (when data are available): Number of citations, Number of backlinks, Number of social media shares (the so-called "alt-metrics"), Number of comments posted for a specific online entries like a blog post or a video, Number of page or paper views |
| Outlet type | 1st tier GL (measure=1): High outlet control/ High credibility: Books, magazines, theses, government reports, white papers · 2nd tier GL (measure=0.5): Moderate outlet control/ Moderate credibility: Annual reports, news articles, presentations, videos, Q/A sites (such as StackOverflow), Wiki articles · 3rd tier GL (measure=0): Low outlet control/ Low credibility: Blogs, emails, tweets |

9. **Scoring** (§5.3, Tables 8–9): per-question 3-point scale cited from da Silva et al. — yes = 1, partly = 0.5, no = 0; outlet type scored by tier (1 / 0.5 / 0). Scores are summed; "a total quality score of 20 (the total number of individual criteria in Table 7)". Worked example threshold: 10 (20/2) — sources above are included, below excluded. The threshold is illustrative, not prescribed.

**Discrepancies**

- The preprint's §3.4 says the phases are "presented in Sections 3, 4 and 5"; they are actually §4, §5, §6 (internal typo).
- Table 7 scoring is additive 0–1 per question, **not** a 0–3 worst-of scale (see C.2 item 4).

### A2. Kitchenham & Charters 2007 — SLR guidelines

| Field | Value |
|---|---|
| Reference | Kitchenham, B., Charters, S. (2007). *Guidelines for performing Systematic Literature Reviews in Software Engineering*, Version 2.3. EBSE Technical Report EBSE-2007-01, Keele University and University of Durham, 9 July 2007. |
| DOI | None (technical report) |
| Text opened | [legacyfileshare.elsevier.com/promis_misc/525444systematicreviewsguide.pdf](https://legacyfileshare.elsevier.com/promis_misc/525444systematicreviewsguide.pdf) (redirect from `elsevier.com/__data/promis_misc/525444systematicreviewsguide.pdf`). Full report, title page "Version 2.3 … EBSE-2007-01 … 9 July, 2007". No Keele or Durham-hosted copy was reached. |
| Status | verified (mirror; full text matches title page) |

**Content the mode may use**

1. Three phases and their stages (§4). Planning: identification of the need for a review (§5.1); commissioning a review (§5.2); specifying the research question(s) (§5.3); developing a review protocol (§5.4); evaluating the review protocol (§5.5). Conducting: identification of research (§6.1); selection of primary studies (§6.2); study quality assessment (§6.3); data extraction and monitoring (§6.4); data synthesis (§6.5). Reporting: specifying dissemination mechanisms (§7.1); formatting the main report (§7.2); evaluating the report (§7.3).
2. All stages mandatory except commissioning (commercial reviews only), evaluating the protocol and evaluating the report (optional) (§4).
3. **PICOC** (§5.3): "Petticrew and Roberts suggest using the PICOC (Population, Intervention, Comparison, Outcome, Context) criteria to frame research questions". SE readings: Population — a role, category of engineer, application area or industry group; Intervention — the methodology/tool/technology/procedure addressing the issue; Comparison — what the intervention is compared with ("not using the intervention" is inadequate); Outcomes — factors important to practitioners (reliability, cost, time to market), avoid surrogate measures; Context — academia or industry, participants, task scale.
4. Search sources (§6.1.1) include reference lists, journals, "grey literature (i.e. technical reports, work in progress)", conference proceedings, research registers, the Internet. Publication bias is countered by scanning grey literature (§6.1.2).
5. Quality definition (§6.3, Table 3): quality = extent the study minimises bias and maximises internal and external validity.
6. **Quality checklists** (§6.3.2): Table 5 "Summary Quality Checklist for Quantitative Studies" (questions grouped Design / Conduct / Analysis / Conclusions, by study type); Table 6 "Checklist for qualitative studies" (18 numbered questions, e.g. 1 "How credible are the findings?", 14 "How clear are the links between data, interpretation and conclusions", 18 "How adequately has the research process been documented?"). Authors: "We do not suggest that anyone uses all the questions"; select questions fit for the research questions and "construct a measurement scale for each item since sometimes a simple Yes/No answer may be misleading".
7. Use of quality data (§6.3.3): (1) to assist primary-study selection, or (2) to assist analysis and synthesis.

**Discrepancies:** none. PICOC is Petticrew & Roberts' framing, adopted by Kitchenham & Charters — cite both if attributing it.

### A3. Wohlin 2014 — snowballing

| Field | Value |
|---|---|
| Reference | Wohlin, C. (2014). Guidelines for snowballing in systematic literature studies and a replication in software engineering. *Proceedings of the 18th International Conference on Evaluation and Assessment in Software Engineering (EASE '14)*, Article 38, pp. 1–10. ACM. |
| DOI | [10.1145/2601248.2601268](https://doi.org/10.1145/2601248.2601268) (Crossref: pp 1–10, 13 May 2014) |
| Text opened | Author-hosted PDF [wohlin.eu/ease14.pdf](https://www.wohlin.eu/ease14.pdf) |
| Status | verified |

**Content the mode may use**

1. **Start set** (§3.1): tentative start set from a search (Google Scholar suggested, to avoid publisher bias); the actual start set is only those papers finally included. Characteristics: cover different communities; not too small (size depends on breadth); if too many hits, pick relevant highly cited papers; diverse publishers, years, authors; formulated from research-question keywords plus synonyms.
2. **Iterations** (§3.2): a paper must be finally included (full paper examined) before it is used for snowballing, else rollback is needed.
3. **Backward snowballing** (§3.2.1): use the reference list; first exclude on basic criteria (language, year, publication type), remove already-examined papers; judge on title, venue, authors, then the citing context; then read abstract and other parts until include/exclude.
4. **Forward snowballing** (§3.2.2): papers citing the examined paper, via Google Scholar; screen on Scholar info, then abstract, then citing context, then full text.
5. New papers from an iteration form the pile for the next iteration; one iteration at a time for traceability (§3.2.3).
6. **Stop rule** (§3.3): "Once no new papers are found in the iterations using both backward and forward snowballing, the loop is ended." Then contact authors of included papers; any new paper restarts the procedure.

**Discrepancies:** none. Page range: Crossref and ACM give Article 38, pp. 1–10 (some indexes print 38:1–38:10).

### A4. Cartaxo, Pinto & Soares — rapid reviews

| # | Reference | DOI / link | Status |
|---|---|---|---|
| A4a | Cartaxo, B., Pinto, G., Soares, S. (2020). Rapid Reviews in Software Engineering. In Felderer, M., Travassos, G. H. (eds.), *Contemporary Empirical Methods in Software Engineering*, pp. 357–384. Springer. | [10.1007/978-3-030-32489-6_13](https://doi.org/10.1007/978-3-030-32489-6_13) (Crossref confirmed); text opened: preprint [arXiv:2003.10006v1](https://arxiv.org/pdf/2003.10006). Springer page login-redirects. | verified |
| A4b | Cartaxo, B., Pinto, G., Soares, S. (2018). The Role of Rapid Reviews in Supporting Decision-Making in Software Engineering Practice. *Proceedings of the 22nd International Conference on Evaluation and Assessment in Software Engineering (EASE 2018)*, pp. 24–34. ACM. | [10.1145/3210459.3210462](https://doi.org/10.1145/3210459.3210462) (Crossref); [Durham EBSE listing](https://ebse.webspace.durham.ac.uk/ebse-bibliography/the-role-of-rapid-reviews-in-supporting-decision-making-in-software-engineering-practice/) | **correction needed** — venue is **EASE 2018**, not ESEM |

**Content the mode may use** (chapter A4a, preprint section numbers)

1. Definition (Abstract, §1): RRs are "lightweight secondary studies focused on delivering evidence to practitioners in a timely manner"; "RRs omit or simplify some steps of SRs".
2. **Table 1** "Comparison of Rapid Reviews with Systematic Reviews methodological characteristics" — RR column: Protocol — "Must have a document formalizing the protocol" (same as SR); Stakeholders — close collaboration with practitioners; Time frame — days or weeks (SR: months or years); Search — few or one source, may limit by year, language, study design; Selection — can be one person, may use more restrictive criteria; Quality appraisal — "Conducted by a single person, or not conducted at all"; Extraction — usually one person; Synthesis — narrative summaries most common; Report — alternative mediums (e.g. Evidence Briefings).
3. Search shortcuts (§4.2.1): single search engine (Scopus or Google Scholar); optionally limit by date, language, geography, research method. Snowballing to complement the search "has also shown to be a viable option". Any shortcut's threats to validity "must be transparently reported".
4. Selection (§4.2.2): restrictive context-matched inclusion criteria; single reviewer, or second reviewer on a sample; optional three sub-steps (title only, abstract, full text).
5. Quality appraisal (§4.2.3): may be skipped entirely (threats reported); or restrict to rigorously peer-reviewed venues; or single reviewer / sampled pairs.
6. Extraction (§4.2.4): single reviewer; studies with missing data may be excluded (reported) rather than contacting authors.
7. Synthesis (§4.2.5): lightweight methods such as narrative synthesis; give conclusions and recommendations, not findings only.

### A5. Petersen, Feldt, Mujtaba & Mattsson 2008 — mapping studies

| # | Reference | DOI / link | Status |
|---|---|---|---|
| A5a | Petersen, K., Vakkalanka, S., Kuzniarz, L. (2015). Guidelines for conducting systematic mapping studies in software engineering: An update. *Information and Software Technology* 64, 1–18. | [10.1016/j.infsof.2015.03.007](https://doi.org/10.1016/j.infsof.2015.03.007) — Crossref confirms vol 64, pp 1–18, Aug 2015. Full text: ScienceDirect 403; Unpaywall and Semantic Scholar report closed access; no author copy found. | **unverifiable** — cited for bibliography only; no content used (decision D-a, 2026-12-07) |
| A5b | Petersen, K., Feldt, R., Mujtaba, S., Mattsson, M. (2008). Systematic Mapping Studies in Software Engineering. *12th International Conference on Evaluation and Assessment in Software Engineering (EASE 2008)*. BCS eWiC. | [10.14236/ewic/ease2008.8](https://doi.org/10.14236/ewic/ease2008.8) (Crossref); author-hosted PDF [cse.chalmers.se/~feldt/…/petersen_ease08_sysmap_studies_in_se.pdf](https://www.cse.chalmers.se/~feldt/publications/petersen_ease08_sysmap_studies_in_se.pdf) | verified — **adopted as mapping method source** (decision D-a, 2026-12-07); Petersen et al. 2015 (A5a) cited for bibliography only |

**Content the mode may use (decision D-a): A5b only. A5a is bibliography only; no content from it is used.**

1. Process (§2, Figure 1): definition of research questions (research scope) → conduct search (all papers) → screening of papers (relevant papers) → keywording of abstracts (classification scheme) → data extraction and mapping (systematic map).
2. Classification scheme by keywording (§2.4, Figure 2): read abstracts for keywords and context, combine keywords into categories; read introduction/conclusion when abstracts are poor; scheme is updated during extraction. Research-type facet (Table 3, from Wieringa et al.): validation research, evaluation research, solution proposal, philosophical papers, opinion papers, experience papers.
3. Map vs review (§3.2): maps aim at classification, thematic analysis and identifying publication fora; "In maps, the articles are not evaluated regarding their quality"; broader and shallower; reviews establish the state of evidence.

**Discrepancy:** the Durham EBSE listing gives volume 65 in its Details field; Crossref and its own BibTeX give **64**. Use 64.

### A6. PRISMA 2020 statement

| Field | Value |
|---|---|
| Reference | Page, M. J., McKenzie, J. E., Bossuyt, P. M., Boutron, I., Hoffmann, T. C., Mulrow, C. D., et al. (2021). The PRISMA 2020 statement: an updated guideline for reporting systematic reviews. *BMJ* 372, n71. |
| DOI | [10.1136/bmj.n71](https://doi.org/10.1136/bmj.n71) (Crossref, 29 Mar 2021) |
| Text opened | Full text via Europe PMC API for PMC8005924 (bmj.com and pmc.ncbi.nlm.nih.gov blocked automated fetch); flow template [PRISMA_2020_flow_diagram_new_SRs_v2](https://www.prisma-statement.org/prisma-2020-flow-diagram) (.docx, CC BY 4.0) |
| Status | verified |

**Content the mode may use**

1. "The PRISMA 2020 checklist includes seven sections with 27 items, some of which include sub-items (table 1)." Sections: Title, Abstract, Introduction, Methods, Results, Discussion, Other information. A separate 12-item PRISMA 2020 for Abstracts checklist (Table 2).
2. Four flow-diagram templates: new / updated reviews × "databases and registers only" / "databases, registers and other sources".
3. **Flow boxes** (new review, with other sources). Stages: Identification · Screening · Included. Column "Identification of studies via databases and registers": Records identified from: Databases (n = ), Registers (n = ) → Records removed before screening: Duplicate records removed, Records marked as ineligible by automation tools, Records removed for other reasons → Records screened → Records excluded → Reports sought for retrieval → Reports not retrieved → Reports assessed for eligibility → Reports excluded: Reason 1, Reason 2, Reason 3, etc. → Studies included in review / Reports of included studies. Column "Identification of studies via other methods": Records identified from: **Websites**, **Organisations**, **Citation searching**, etc. → Reports sought for retrieval → Reports not retrieved → Reports assessed for eligibility → Reports excluded (reasons). The other-methods column has **no "Records screened" box**.
4. **Items reasonable for a non-health, mostly qualitative review** (item numbers and short names are PRISMA's; the applicability call is this file's judgement, not PRISMA's):

| Use | Items |
|---|---|
| Applicable as written | 1 Title · 2 Abstract · 3 Rationale · 4 Objectives · 5 Eligibility criteria · 6 Information sources · 7 Search strategy · 8 Selection process · 9 Data collection process · 10b Data items (other variables) · 13a, 13c, 13d Synthesis methods · 15 Certainty assessment · 16a, 16b Study selection · 17 Study characteristics · 20a Results of syntheses (characteristics) · 22 Certainty of evidence · 23a–23d Discussion · 24a–24c Registration and protocol (state "not registered" where true) · 25 Support · 26 Competing interests · 27 Availability of data, code and other materials |
| Adapt (rename to quality assessment) | 11 Study risk of bias assessment · 18 Risk of bias in studies · 10a Data items (outcomes) |
| Usually N/A without quantitative synthesis | 12 Effect measures · 13b, 13e, 13f · 14 Reporting bias assessment · 19 Results of individual studies (effect estimates) · 20b–20d · 21 Reporting biases |

### A7. ACM SIGSOFT Empirical Standards — "Systematic Reviews"

| Field | Value |
|---|---|
| Reference | Ralph, P., et al. (2021). *Empirical Standards for Software Engineering Research*. arXiv:2010.03525 [cs.SE] (v2, 4 Mar 2021). Standard: **"Systematic Reviews"**. |
| Links | [arxiv.org/abs/2010.03525](https://arxiv.org/abs/2010.03525); standard source [github.com/acmsigsoft/EmpiricalStandards/…/docs/standards/SystematicReviews.md](https://github.com/acmsigsoft/EmpiricalStandards/blob/master/docs/standards/SystematicReviews.md) at last-changed commit `d131d72` (2025-02-19). `acmsigsoft.github.io/EmpiricalStandards` now 301-redirects to `www2.sigsoft.org/EmpiricalStandards`. |
| Version | No version number on the standard. Repo `HowToCite.md`: cite "Paul Ralph et al. (2021) … arXiv:2010.03525" and "Please do not cite this repo by URL." |
| Status | verified |

**Content the mode may use**

1. Definition: "A study that appraises, analyses, and synthesizes primary or secondary literature to provide a complete, exhaustive summary of current evidence regarding one or more specific topics or research questions". Applies to secondary and tertiary studies; not to ad-hoc reviews, case surveys or advanced qualitative synthesis (e.g. meta-ethnography).
2. **Essential attributes** (verbatim, 8 items):
   1. identifies type of review (e.g. case survey, critical review, meta-analysis, meta-synthesis, scoping review)
   2. presents step-by-step, systematic, replicable description of search process including search terms
   3. defines clear selection criteria
   4. specifies the data extracted from each primary study; explains relationships to research questions
   5. describes in detail how data were extracted and synthesized (can be qualitative or quantitative)
   6. describes coding scheme(s) and their use
   7. clear chain of evidence from the extracted data to the answers to the research question(s)
   8. presents conclusions or recommendations for practitioners/non-specialists
3. **Desirable attributes** (summarised): supplementary materials (protocol, search terms/results, dataset, scripts, coding scheme); mitigates sampling and publication bias (manual + automated search, backward/forward snowballing, prolific-author profiles, databases and indexes, dissertations, preprint servers, soliciting unpublished work, contacting authors); search rigour fit for goals; **assesses quality of primary studies** with an a priori scheme; assesses coverage; 2+ independent analysts with IRR (positivist) or reflexivity (interpretivist); tables/diagrams; **"includes a PRISMA flow diagram (cf. Moher et al. 2009)"**; conceptual framework; appropriate meta-analysis, no vote counting; integrates with prior theory; practical guidelines; separates evidence from interpretation.
4. Antipatterns: laundry-list descriptions instead of synthesis; venue as proxy for study quality; reviewing an area with too few high-quality primary studies. Invalid criticisms: non-identical queries across databases; "should be more qualitative/quantitative".

**Discrepancies:** PRISMA flow diagram and quality assessment are **Desirable, not Essential**; the standard cites PRISMA **2009**, not 2020.

### A8. GRADE-CERQual

| Field | Value |
|---|---|
| Reference | Lewin, S., Booth, A., Glenton, C., Munthe-Kaas, H., Rashidian, A., Wainwright, M., Bohren, M. A., Tunçalp, Ö., et al. (2018). Applying GRADE-CERQual to qualitative evidence synthesis findings: introduction to the series. *Implementation Science* 13(Suppl 1), 2. |
| DOI | [10.1186/s13012-017-0688-3](https://doi.org/10.1186/s13012-017-0688-3) (Crossref: vol 13, issue S1, article 2, Jan 2018) |
| Text opened | Full text PMC5791040 via NCBI E-utilities (publisher page login-redirects) |
| Status | verified |

**Content the mode may use**

1. Four components (Table 2): **Methodological limitations** — concerns about the design or conduct of the primary studies contributing to a finding; **Coherence** — how clear and cogent the fit is between primary-study data and the review finding; **Adequacy of data** — degree of richness and quantity of data supporting a finding; **Relevance** — extent the supporting evidence applies to the context in the review question. A fifth component, dissemination bias, "is being explored".
2. Confidence levels (Table 3): **High** — "It is highly likely that the review finding is a reasonable representation of the phenomenon of interest"; **Moderate** — "It is likely …"; **Low** — "It is possible …"; **Very low** — "It is not clear whether …".
3. Unit of assessment: each individual **review finding**, reported in a Summary of Qualitative Findings (SoQF) table.

**Not extracted:** the rule for the starting level and downgrading lives in later papers of the series, which were not opened. Do not state it from this file.

### A9. Microsoft hve-core ISO 29148 quality gate

| Field | Value |
|---|---|
| Reference | Microsoft. *BRD ISO 29148 Quality Gate Overlay*, hve-core repository. CC BY 4.0. |
| Link | [github.com/microsoft/hve-core/…/references/brd/iso-29148-quality-gate.md](https://github.com/microsoft/hve-core/blob/main/.github/skills/project-planning/requirements-author/references/brd/iso-29148-quality-gate.md); last-changed commit `a4769a0` (2026-06-29). Pin: `https://github.com/microsoft/hve-core/blob/a4769a029bccc1720fb8d5ac50950dfea5e4d917/.github/skills/project-planning/requirements-author/references/brd/iso-29148-quality-gate.md` |
| Status | **correction needed** (precision of the aggregation claim) |

**Exact wording found**

1. "For each `FR`, `NFR`, and `CON` item in the BRD, the BRD Quality Reviewer scores all nine shared characteristics on a 0-3 scale."
2. Scale: `0` Absent → `RISK`; `1` Implied → `CAUTION`; `2` Explicit → `COVERED`; `3` Traceable → `COVERED`.
3. "The row-level status is the worst status across the nine characteristic statuses."
4. Gate: "Every requirement must score at least `2` on `necessary`, `unambiguous`, `singular`, and `verifiable`." "A score below `2` on any of those four characteristics blocks the gate". "The other five characteristics, `appropriate`, `complete`, `feasible`, `correct`, and `conforming`, are reported in reviewer findings but do not by themselves block the gate."
5. Characteristic names come from the sibling file `_shared/iso-29148-quality-attrs.md`, which labels them as ISO/IEC/IEEE 29148:2018 §5.2.5 names paired with Microsoft's own criteria.

**Survey claim vs source:** 0–3 scale, anchor names, four blocking characteristics — match. "A requirement's status is the **worst** of its nine scores" — imprecise: worst-of runs over the three **statuses**, and scores 2 and 3 both map to `COVERED`; blocking is a threshold (≥ 2) on four characteristics, not the worst-of value. The gate is a BRD overlay for requirements, not a source-quality rubric.

---

## B. Survey references (`SURVEY-reviewer-checklists.md` §7)

| # | Reference | Link checked | Status | Claim checked | Verdict / correction |
|---|---|---|---|---|---|
| 1 | Wiegers, K. *Checklist for Requirements Specification Reviews* (2001) | [cs.toronto.edu …/reqts_checklist.pdf](https://www.cs.toronto.edu/~sme/CSC340F/2005/assignments/inspections/reqts_checklist.pdf) — 1 page, "Copyright © 2001 by Karl E. Wiegers" | verified | 24 questions in five categories: 8 / 8 / 3 / 2 / 3 | Exact. First heading reads "Organization and Completeness". Quoted questions match verbatim |
| 2 | Wiegers, K. *Writing Quality Requirements* (1999) | [processimpact.com/articles/qualreqs.pdf](https://www.processimpact.com/articles/qualreqs.pdf) | verified | Statement characteristics (correct, feasible, necessary, prioritized, unambiguous, verifiable) vs specification characteristics (complete, consistent, modifiable, traceable) | Exact. Originally published in *Software Development*, May 1999 |
| 3 | ISO/IEC/IEEE 29148:2018 | [iTeh sample PDF](https://cdn.standards.iteh.ai/samples/72089/62bb2ea1ef8b4f33a80d984f826267c1/ISO-IEC-IEEE-29148-2018.pdf) — Second edition 2018-11; also VDE preview | **unverifiable** | Nine characteristics per requirement: necessary, appropriate, unambiguous, complete, singular, feasible, verifiable, correct, conforming | Clause 5.2.5 "Characteristics of individual requirements" (p. 12) exists per the TOC, but neither free sample includes its text. The nine names match hve-core's `_shared/iso-29148-quality-attrs.md` (secondary only). Names accepted via hve-core as secondary source (decision D-b, 2026-12-07); label as "secondary source" wherever cited. |
| 4 | Microsoft hve-core — ISO 29148 quality gate | GitHub link opens (200); content via GitHub API | correction needed | 0–3, worst-of, four blocking characteristics | See A9: worst-of is over statuses (2 and 3 both `COVERED`); block = score < 2 on four characteristics. Pin commit `a4769a0` |
| 5 | Wake, B. *INVEST in Good Stories, and SMART Tasks* (2003) | [xp123.com](https://xp123.com/invest-in-good-stories-and-smart-tasks/) — posted 17 Aug 2003 | verified | INVEST letters; Estimable relative to the team; SMART "T" = time-boxed; "can we mark it as done?" | Exact. Estimable: "A good story can be estimated… just enough to help the customer rank and schedule"; estimability is "a function of the team" |
| 6 | *Lean Business Case: How to Evaluate and Prioritize Effectively* | [agility-at-scale.com](https://agility-at-scale.com/safe/lpm/lean-business-case/) | **correction needed** | MVP = "the smallest increment that produces enough learning to make a continue-or-pivot decision" (survey: "adopt verbatim") | Quote not in source. Source: "The MVP is the minimum scope to validate the hypothesis: not a scaled-down version of the full solution." Site is third-party (byline Morné Wiggins, "Agility at Scale"), not Scaled Agile Inc.; official [framework.scaledagile.com/epic](https://framework.scaledagile.com/epic) is login-walled. Last LBC section is "Go/No-Go recommendation"; length "1-2 pages" / "Keep the LBC to one page" |
| 7 | *The Amazon Working Backwards PR/FAQ Process* | [workingbackwards.com](https://workingbackwards.com/concepts/working-backwards-pr-faq-process/) — Working Backwards LLC | verified | 15–20 min silent reading, ~40 min discussion; "top three reasons" in internal FAQ | Matches. Exact FAQ wording: "What are the top three reasons this product will not succeed?" |
| 8 | Singer, R. *Shape Up*, Ch. 6 *Write the Pitch* (2019) | [basecamp.com/shapeup/1.5-chapter-06](https://basecamp.com/shapeup/1.5-chapter-06) | verified | Five ingredients: Problem, Appetite, Solution, Rabbit holes, No-gos | Exact; "A problem without a solution is unshaped work." verbatim |
| 9 | *Design Docs at Google* | [industrialempathy.com](https://www.industrialempathy.com/posts/design-docs-at-google/) — Malte Ubl, 6 Jul 2020 | verified | "Do you need one" test: design doc warranted if 3+ of 5 conditions hold | Exact: "If you answer yes to 3 or more of these questions". Length 10–20 pages; 1–3 page mini design doc. Add author/date to the citation |
| 10 | Nygard, M. *Documenting Architecture Decisions* (2011) | [cognitect.com](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) — 15 Nov 2011 | verified | Sections Title · Context · Decision · Status · Consequences; statuses proposed/accepted/deprecated/superseded | Exact; "We will …" and blind accept / blind change passages present |
| 11 | Kazman, Klein, Clements. *ATAM: Method for Architecture Evaluation* (SEI, 2000) | Primary [SEI PDF](https://www.sei.cmu.edu/documents/629/2000_005_001_13706.pdf) opened (CMU/SEI-2000-TR-004, Aug 2000); CIO Wiki mirror returns 200 | correction needed (minor) | Nine steps across two phases; step names | Nine steps and two phases verified (§3, §8, §9). Corrections: cite report number CMU/SEI-2000-TR-004; "risk theme" does not appear in TR-004 (drop from ATAM vocabulary or cite a later SEI source); the survey note that the SEI primary is robots-disallowed is wrong — it fetched |
| 12 | The Open Group. *TOGAF — Architecture Compliance* | Mirror [coe.qualiware.com](https://coe.qualiware.com/resources/togaf/9-1/part7-capabilityframework/architecture-compliance/) (TOGAF 9.1, Ch. 48); primary pubs.opengroup.org redirects to a login page | verified (mirror only) | 12-step process; step 5 "tailor the checklists to the business requirements" | 12 steps; step 5 "Tailor checklists." — "To address the business requirements". Eight checklist categories (48.5.1–48.5.8) and the four-part "in accordance with" definition match. Survey's primary link (`togaf9-doc/m/chap42.html`) could not be opened; mirror is 9.1 Ch. 48 — cite the 9.1 chapter |
| 13 | Beyer, B. et al. *Site Reliability Engineering*, App. E *Launch Coordination Checklist* (2016) | [sre.google/sre-book/launch-checklist](https://sre.google/sre-book/launch-checklist/) | **correction needed** | Appendix E; category list; four representative items | Appendix E and all four items verified. Category list is paraphrased wrongly. Actual headings: Architecture · Machines and datacenters · Volume estimates, capacity, and performance · System reliability and failover · Monitoring and server management · Security · Automation and manual tasks · Growth issues · External dependencies · Schedule and rollout planning |

---

## C. Summary

### C.1 Counts

| Section | verified | correction needed | unverifiable | Rows |
|---|---|---|---|---|
| A (method sources; A4 and A5 split into a/b) | 8 | 2 (A4b, A9) | 1 (A5a) | 11 |
| B (survey §7) | 8 | 4 (B4, B6, B11, B13) | 1 (B3) | 13 |
| **Total** | **16** | **6** | **2** | **24** |

**Unverifiable**

- **A5a** Petersen, Vakkalanka & Kuzniarz 2015 — closed access; bibliography confirmed, content not read. Cited for bibliography only by decision D-a (2026-12-07); A5b (Petersen et al. 2008) adopted as the mapping method source.
- **B3** ISO/IEC/IEEE 29148:2018 §5.2.5 — nine characteristic names confirmed only via hve-core (secondary). Names accepted via hve-core as secondary source by decision D-b (2026-12-07); label as "secondary source" wherever cited.

**Correction needed**

- **A4b** Cartaxo et al. 2018 — EASE 2018 (DOI 10.1145/3210459.3210462), not ESEM.
- **A9 / B4** hve-core — worst-of is over statuses (2 and 3 both `COVERED`); blocking = score < 2 on four characteristics.
- **B6** Lean Business Case — MVP quote not in source; third-party site, not SAFe.
- **B11** ATAM — cite CMU/SEI-2000-TR-004; "risk theme" not in that report; SEI primary is fetchable.
- **B13** SRE Appendix E — category headings are wrong in the survey.

### C.2 Plan claims the sources do not support

| # | Plan claim | Source says | Required change | Resolution |
|---|---|---|---|---|
| 1 | CONTEXT.md, TODO step 7: `slr` = peer-reviewed sources only | Kitchenham & Charters §6.1.1 list grey literature as a search source; §6.1.2 scans it to counter publication bias | Present peer-reviewed-only as this mode's restriction, not Kitchenham's | resolved — CONTEXT.md (SLR entry), TODO.md (step 7) |
| 2 | CONTEXT.md: Rapid Review = "reduced-protocol" review | Cartaxo Table 1: RR "Must have a document formalizing the protocol"; steps are simplified, not the protocol | Reword to "simplified-procedure" or similar; keep the protocol mandatory | resolved — CONTEXT.md (Rapid Review entry) |
| 3 | TODO step 7 `rapid`: "no snowballing", "single-pass screening", "confidence ceiling" | Cartaxo §4.2.1: snowballing to complement search "has also shown to be a viable option"; §4.2.2: single reviewer and an optional three-sub-step selection (title, abstract, full text); no confidence ceiling in the source | Mark all three as mode design choices, declared as deviations; do not attribute to Cartaxo | resolved — CONTEXT.md (Rapid Review entry), TODO.md (step 7) |
| 4 | D5 / OVR-22: sources scored on the 0–3 rubric, worst-of | Garousi Table 7: 20 questions scored 1 / 0.5 / 0, summed (max 20), illustrative threshold 10; Kitchenham: select questions, build own scale. The 0–3 worst-of scale comes only from hve-core's requirement gate | State the 0–3 rubric as an adaptation; define how each Garousi criterion and Kitchenham question maps to 0–3 and which form the blocking subset | resolved — ADR-0001, TODO.md (D5, OVR-22, step 4) |
| 5 | ADR-0001: 0–3 "worst-of aggregation … per the hve-core ISO 29148 gate" | hve-core takes worst of three statuses (`RISK` / `CAUTION` / `COVERED`); 2 and 3 are equal for aggregation | ADR wording holds only loosely; the mode's raw-score worst-of is stricter than hve-core. Pin commit `a4769a0` | resolved — ADR-0001 |
| 6 | OVR-25: SIGSOFT "essential-attributes self-check"; D4: PRISMA 2020 for every method | SIGSOFT Essential list has 8 items; PRISMA flow and quality assessment are **Desirable**; it cites PRISMA 2009 | Self-check must use the 8 Essential items verbatim; PRISMA 2020 and quality assessment are this mode's additions | resolved — TODO.md (OVR-21, OVR-25) |
| 7 | OVR-23: adopt/adapt/reject verdict per `INS-NN` with confidence high/moderate/low/very low | CERQual levels rate an individual **review finding** via four components | Label as "CERQual-style levels applied to adoption verdicts"; assess via the four components or state the substitute basis | resolved — TODO.md (OVR-23) |
| 8 | CONTEXT.md: grey literature includes "standards" | Garousi Table 7 tiers do not list standards (1st tier: books, magazines, theses, government reports, white papers) | Note standards as a local classification, or place them in a tier explicitly | resolved — CONTEXT.md (Grey literature entry) |

### C.3 Decisions (2026-12-07)

| # | Decision | Recorded in |
|---|---|---|
| D-a | Mapping method source = Petersen, Feldt, Mujtaba & Mattsson (2008), EASE (A5b, verified). Petersen et al. 2015 (A5a) cited for bibliography only; no content from it is used. | A5 rows above; TODO.md Context |
| D-b | ISO/IEC/IEEE 29148 characteristic names accepted via hve-core, labelled "secondary source" wherever stated. Clause 5.2.5 text remains unverifiable. | B3 above |
