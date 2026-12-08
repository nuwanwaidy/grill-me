# Systematic Literature Review: Architecture Decision Records and Architecture Decision Documentation

> **Status:** Demonstration for TODO "Step 6 — Mapping slice + demonstration". Test of the `mapping` path of `modes/investigations/systematic-literature-review.md` at HEAD `e809d01`. No live author: a Claude author proxy took every author decision (listed after the review). Mode-test results follow at the end.
>
> **D34 re-score appended (TODO Step 7, mode at f579942):** see "Re-score under D34 (abstract-only classification)" after the review proper. Sections above it are the original run, unchanged except E.1 rows L34–L42.

## Metadata

| Field | Value |
|---|---|
| Review method | mapping |
| Time box | One session; search and retrieval capped at ~25 min (D26-style limitations, §7). Actual: 12:58–13:12 search and retrieval, then write-up |
| Origin | standalone |
| Originating request | docs/research/slr-reviewer-checklists-mlr.md INS-07 |
| BusinessGoals | `BusinessGoals.OperationalEfficiency`; `BusinessGoals.ProcessOptimisation` |
| Workflow ID | `Workflows.EngineeringDocumentation` |
| Date | 2026-12-08 |
| Author | Claude (author proxy, simulated; no live author) |

---

## 1. Research Question & PICOC

**Research question:** What literature exists on architecture decision records (ADRs) and architecture decision documentation — what research types and topics does it cover?

| PICOC component | Statement |
|---|---|
| Population | Software architects, developers and teams who record architectural decisions |
| Intervention | Documenting architectural (design) decisions: ADR templates, decision models and viewpoints, capture and management tools, automated or LLM-assisted generation and recovery |
| Comparison | None — a mapping study classifies; it does not compare (Petersen et al. 2008, A5b §3.2). Baseline noted for follow-up reviews: undocumented or ad-hoc decisions |
| Outcome | Coverage of the literature by research type and topic; gaps and clusters |
| Context | Industry and academia; any domain of software; any date |

---

## 2. Protocol

**Review method:** mapping (Petersen, Feldt, Mujtaba & Mattsson 2008, A5b). One reviewer. No quality assessment.

**Search strings** (per-channel syntax in Appendix E.1):
1. AS1: `"architecture decision record(s)" OR "architectural decision record(s)"`
2. AS2: `("architectural design decision(s)" OR "architecture design decisions") AND (documentation OR documenting OR capture OR capturing)`
3. AS3: `"architectural knowledge" AND decision AND (documentation OR management OR sharing)`
4. AS4 (widened, known-item check): `("architecture decisions" OR "architectural decisions" OR "architectural design decisions") AND "software architecture"`
5. AS5 (widened, known-item check): `("architecture decisions" OR "architectural decisions") AND (documenting OR documentation OR template OR records)`
6. GS1–GS3 (web): `architecture decision records ADR practice experience`; `documenting architecture decisions template Nygard MADR Y-statement`; `Nygard "Documenting Architecture Decisions" 2011` (widened).
7. Q1–Q2 (Stack Exchange): `architecture decision record`; `document architecture decisions`.

**Sources searched:**
1. OpenAlex (`title_and_abstract.search`, relevance order, top 15).
2. arXiv API (`abs:` fields, top 10).
3. Crossref (`query.bibliographic`, top 5; bag-of-words).
4. Web search (top 10 links per string).
5. Stack Exchange API, `softwareengineering` (top 10).
6. Snowballing (Wohlin 2014): start set SRC-08, SRC-01, SRC-06. One backward and one forward iteration via OpenAlex `referenced_works` and `cites:` (forward top 10 by citations).
7. Semantic Scholar probed: HTTP 429. Not used.

**Inclusion criteria** (broad, per A5b §3.2; no quality criterion):
1. IC1 English. IC2 Any date. IC3 Any literature: academic or grey of any tier.
2. IC4 Primary subject is documenting, capturing, recording, managing, recovering or using records of architectural decisions, including ADRs and decision-centred architectural knowledge.

**Exclusion criteria:**
1. EC1 Off-topic: primary subject is decision-making method, general architecture or documentation, or another domain; decisions incidental.
2. EC2 Not literature: dataset, supplementary material, conference abstract, peer-review letter, listing or index page.
3. EC3 An instance, not a report: a single project ADR, template fork, or gist.
4. EC4 No identifiable title or producer at screening.
5. EC5 Same content as a record already assessed (found only after retrieval).
6. No accessible full text: "not retrieved" (OVR-26); not an exclusion reason.

**Known-item check (D24).** Author proxy named four items.

| # | Known item | First pass (L6–L18) | After widening |
|---|---|---|---|
| K1 | Nygard 2011, "Documenting Architecture Decisions" | not found (template mentions only) | found — L20#7 (SRC-23) |
| K2 | MADR | found — L6#2 (SRC-01), L18#1 | — |
| K3 | Jansen & Bosch 2005, "Software architecture as a set of architectural design decisions" | not found | found — L19#1 (not retrieved) |
| K4 | Tyree & Akerman 2005, "Architecture decisions: demystifying architecture" | not found | found — L21#2 (not retrieved) |

**Time-box limitations declared (D26-style):** ACM DL, IEEE Xplore, Scopus, Google Scholar not searched; Semantic Scholar rate-limited. Top-N caps per string. Open-access full text only. Snowballing: one iteration each way; Wohlin stop rule not met.

---

## 3. PRISMA 2020 Flow

Counts trace to Appendix E.1 (search log) and E.2 (screening log). Mermaid script also in Appendix C.

```mermaid
flowchart TD
  subgraph DB ["Via databases and registers"]
    A["Records identified\nDatabases n=116 (OpenAlex 75 · arXiv 26 · Crossref 15) · Registers n=0"]
    B["Records removed before screening\nDuplicates n=17 · Other n=0"]
    C["Records screened n=99"]
    D["Records excluded n=31\nEC1 n=23 · EC2 n=8"]
    E["Reports sought for retrieval n=68"]
    F["Reports not retrieved n=51"]
    G["Reports assessed for eligibility n=17"]
    H["Reports excluded n=2\nEC1 n=2"]
  end
  subgraph OTHER ["Via other methods (websites / citation searching)"]
    P["Records identified\nWebsites n=49 (web 30 · Q&A 19) · Citation searching n=94 (backward 64 · forward 30)\nDuplicates removed n=26 · Excluded at title screen n=88"]
    Q["Reports sought n=29"]
    R["Reports not retrieved n=17"]
    S["Reports assessed n=12"]
    T["Reports excluded n=1\nEC5 n=1"]
  end
  A --> B --> C
  C --> D
  C --> E
  E --> F
  E --> G
  G --> H
  G --> incl["Studies included n=26\nAcademic n=11 · Grey n=15\nReports of included studies n=26"]
  P --> Q --> R
  Q --> S --> T
  S --> incl
```

**Reconciliation:** 259 identified − 43 duplicates = 216 screened. 216 − 119 title exclusions = 97 sought. 97 − 68 not retrieved = 29 assessed (SRC-01–SRC-29). 29 − 3 excluded = 26 included.

**Academic vs grey (included, by peer review, §3.3):** academic 11 (SRC-01–08, 24–26); grey 15 (SRC-09–14 unreviewed preprints t1; SRC-15 magazine column t1; SRC-16–23 web t2/t3).

---

## 6M. Classification Map

**Classification scheme.** Two facets, built by keywording of abstracts (A5b §2.4). Abstracts were read from the opened full text; introductions were read where abstracts were poor (SRC-05, SRC-15, grey pages).
1. Research type — six categories (A5b Table 3, Wieringa et al.).
2. Topic — five categories from keywording:
   1. **T1 Templates & formats** — ADR templates, Markdown records, Y-statements, template comparison.
   2. **T2 Decision models & frameworks** — conceptual models, viewpoints, documentation frameworks.
   3. **T3 Tools & visualisation** — non-AI capture, management, visualisation tooling.
   4. **T4 AI/LLM-assisted** — generation, recovery from commits or meetings, violation checking.
   5. **T5 Practice & guidance** — use in projects, adoption, best-practice advice, agile integration.

**Frequency table:**

| Facet | Category | Count |
|---|---|---|
| Research type | Validation research | 10 |
| Research type | Evaluation research | 2 |
| Research type | Solution proposal | 7 |
| Research type | Philosophical paper | 0 |
| Research type | Opinion paper | 6 |
| Research type | Experience paper | 1 |
| Topic | T1 Templates & formats | 6 |
| Topic | T2 Decision models & frameworks | 2 |
| Topic | T3 Tools & visualisation | 2 |
| Topic | T4 AI/LLM-assisted | 8 |
| Topic | T5 Practice & guidance | 8 |

**Cross-tab (research type × topic):**

| | T1 | T2 | T3 | T4 | T5 | Total |
|---|---|---|---|---|---|---|
| Validation research | 1 | 0 | 0 | 8 | 1 | 10 |
| Evaluation research | 0 | 1 | 0 | 0 | 1 | 2 |
| Solution proposal | 4 | 1 | 2 | 0 | 0 | 7 |
| Philosophical paper | 0 | 0 | 0 | 0 | 0 | 0 |
| Opinion paper | 1 | 0 | 0 | 0 | 5 | 6 |
| Experience paper | 0 | 0 | 0 | 0 | 1 | 1 |
| **Total** | 6 | 2 | 2 | 8 | 8 | **26** |

_Cross-tab counts sum to 26 included sources — matches PRISMA included count 26._ Per-source values in Appendix E.4.

**Findings — clusters:**
1. C1 Validation × AI/LLM: 8 of 26 (SRC-02, 06, 09, 10, 11, 12, 13, 26). All dated 2024–2026. Five share one author group (SRC-06, 09, 11, 12, 13).
2. C2 Opinion × practice & guidance: 5 (SRC-15, 17, 18, 19, 22). All grey.
3. C3 Solution proposal × templates: 4 (SRC-01, 04, 20, 23).

**Findings — gaps:**
1. G1 Evaluation research is sparse: 2 of 26 (SRC-03, SRC-08). No included source evaluates the effect of ADRs on project outcomes in industry. Four records whose titles suggest such studies were not retrieved (L6#1, L6#3, L6#4, L6#15). The gap may be a retrieval artefact.
2. G2 Templates: one lab comparison (SRC-14). No in-practice comparison of templates.
3. G3 AI/LLM × evaluation research: 0. No study of LLM-assisted ADRs in real teams.
4. G4 Decision models and tools (T2, T3): 4 included. The 2005–2014 architectural-knowledge literature was mostly not retrieved (e.g. L7#1–#12, L8#1–#11, SB#30, SB#78). Likely a retrieval artefact.
5. G5 Philosophical papers 0; experience papers 1 (SRC-16).

**Next:** Follow-up `systematic-literature-review` (mlr or slr) with a scoped question per gap (§8, D14).

---

## 7. Limitations & Threats to Validity

1. Open-access full text only. 68 of 97 sought reports (70%) were not retrieved: paywalls, bot challenges, landing pages without PDFs. The map over-represents arXiv and recent LLM work (C1). G1 and G4 may reflect access, not the literature.
2. Channels: no ACM DL, IEEE Xplore, Scopus or Google Scholar. Semantic Scholar rate-limited. Top-N caps (15 / 10 / 5).
3. Snowballing truncated: one backward and one forward iteration from three start papers; forward capped at 10 per paper; Wohlin stop rule not met.
4. Single reviewer (author proxy); no second classifier. Research-type calls are judgement; borderline calls are noted in E.4.
5. Wieringa categories fit grey pages poorly (template catalogues, FAQs, repositories). Those were forced into solution proposal or opinion.
6. Stack Exchange `q=` searches returned only off-topic questions (19 of 19 EC1).
7. Known items K3 and K4 were found but not retrieved, so they are absent from the map.

---

## 8. Recommendations / Next Steps

No adoption verdicts (mapping). Follow-up reviews, one per gap:
1. G1 → `slr` with library access: "What effects do ADRs have on onboarding, rework and decision quality in industrial projects?" Start from L6#1, L6#3, L6#4, L6#15. This is the follow-up that bears on INS-07 in the originating MLR.
2. G2 → `rapid`: "Which ADR template best supports comprehension and adoption?" Start from SRC-14.
3. G3 → `mlr`: "How do teams use LLMs to draft or check ADRs, and with what results?" Start from C1; add grey practice reports.
4. G4 → `slr` with library access, reusing the mapping study L19#4 ("Past and future of software architectural decisions", 2014) as a tertiary source.
5. G5 → `mlr` focused on practitioner experience reports (grey tiers 1–2).

---

## Security Policy Reference (F5)

> "No security surface identified for this research topic. OVR-03 does not apply to this mode."

---

## Handoff

| Field | Value |
|---|---|
| Artefact | Systematic Literature Review |
| Title | Architecture Decision Records and Architecture Decision Documentation |
| Review method | mapping |
| Origin | standalone |
| Originating request | docs/research/slr-reviewer-checklists-mlr.md INS-07 |
| BusinessGoals | `BusinessGoals.OperationalEfficiency`; `BusinessGoals.ProcessOptimisation` |
| Workflow ID | `Workflows.EngineeringDocumentation` |
| Verdict summary | classification map: 26 sources; clusters in validation research × AI/LLM-assisted (8) and opinion × practice & guidance (5); gaps in evaluation research (2), AI/LLM × evaluation (0), decision models and tools (4), philosophical (0) |
| Upstream provided | docs/research/slr-reviewer-checklists-mlr.md |
| Produces | systematic-literature-review × 5 (one per gap G1–G5, §8) |
| ClickUp URL | not published |
| Canonical version | governance-canonical.md generated 2026-10-07, commit e9e1022 (Glossary v0.4, Domains v0.3) |
| Status | Draft |

---

## Appendix A — Terms & Definitions

| Term | Definition |
|---|---|
| ADR | Architecture decision record: a short document recording one architectural decision, its context and consequences (SRC-23) |
| `SRC-NN` | Source identifier, assigned at full-text eligibility. SRC-01–26 included; SRC-27–29 excluded at eligibility |
| Classification scheme | Facets and categories used to classify included sources; built by keywording of abstracts (A5b §2.4) |
| Facet | One dimension of the scheme; each source gets one value per facet |
| Research type | Wieringa et al. categories as recorded in A5b Table 3 |
| `L<n>#<k>` | Record ID: search-log row `L<n>`, result rank `k` |
| `SB#<k>` | Snowballing record, index `k` in the snowballing result set (E.2) |
| Known-item check | Author names 3–5 must-find items; misses widen the search (D24) |

---

## Appendix B — References (SRC-NN)

Rubric status = N/A for every row (no quality assessment, A5b §3.2).

| SRC-NN | Full reference | Link / DOI | Text opened at | Type | Tier (grey) | Rubric status | Disposition |
|---|---|---|---|---|---|---|---|
| SRC-01 | Kopp, O., Armbruster, A., Zimmermann, O. (2018). Markdown Architectural Decision Records: Format and Tool Support. ZEUS 2018, CEUR-WS 2072, 55–62 | http://ceur-ws.org/Vol-2072/paper9.pdf | same | academic | N/A | N/A | included |
| SRC-02 | Da Silva, L. D. C., da Gama, K. S. (2026). GADR: Gathering Architecture Decision Records from Meeting Transcriptions. SBES 2026, 1090–1096 | [10.5753/sbes.2026.27527](https://doi.org/10.5753/sbes.2026.27527) | arxiv.org/pdf/2608.17694v1 | academic | N/A | N/A | included |
| SRC-03 | Miccio Palermo, N., Tommasel, A., Diaz-Pace, J. A. (2026). A Text Mining and Classification Approach for Analyzing Architecture Decision Records. LNCS, 181–198 | [10.1007/978-3-032-39236-7_13](https://doi.org/10.1007/978-3-032-39236-7_13) | arxiv.org/pdf/2609.07375v1 | academic | N/A | N/A | included |
| SRC-04 | Kopp, O., Armbruster, A. (2019). Generalized Markdown Architectural Decision Records: Capturing the Essence of Decisions (short paper). CEUR-WS 2339, 55–57 | https://ceur-ws.org/Vol-2339/paper11.pdf | same | academic | N/A | N/A | included |
| SRC-05 | de Boer, R. C., Lago, P., Telea, A., van Vliet, H. (2009). Ontology-Driven Visualization of Architectural Design Decisions. WICSA/ECSA 2009, 51–60 | [10.1109/WICSA.2009.5290791](https://doi.org/10.1109/WICSA.2009.5290791) | pure.rug.nl/ws/files/14402129/2009ProcWICSAdeBoer.pdf | academic | N/A | N/A | included |
| SRC-06 | Dhar, R., Vaidhyanathan, K., Varma, V. (2024). Can LLMs Generate Architectural Design Decisions? An Exploratory Empirical Study. ICSA 2024, 79–89 | [10.1109/ICSA59870.2024.00016](https://doi.org/10.1109/ICSA59870.2024.00016) | arxiv.org/pdf/2403.01709v1 | academic | N/A | N/A | included |
| SRC-07 | Roldán, M. L., Gonnet, S., Leone, H. (2013). A model for documenting architectural decisions. 14th Argentine Symposium on Software Engineering (ASSE 2013) | https://sedici.unlp.edu.ar/bitstream/handle/10915/76490/Documento_completo.pdf | same | academic | N/A | N/A | included |
| SRC-08 | van Heesch, U., Avgeriou, P., Hilliard, R. (2012). A documentation framework for architecture decisions. JSS 85(4), 795–820 | [10.1016/j.jss.2011.10.017](https://doi.org/10.1016/j.jss.2011.10.017) | www.mit.edu/~richh/writings/doc-framework-decisions.pdf (article-in-press copy) | academic | N/A | N/A | included |
| SRC-09 | Dhar, R., Vaidhyanathan, K., Varma, V. (2026). AgenticAKM: Enroute to Agentic Architecture Knowledge Management. arXiv:2602.04445 | https://arxiv.org/abs/2602.04445 | arxiv.org/pdf/2602.04445v1 | grey (preprint) | 1 | N/A | included |
| SRC-10 | Su, R., Bakhtin, A., Ahmad, N., Esposito, M., Lenarduzzi, V., et al. (2026). Evaluating Large Language Models for Detecting Architectural Decision Violations. arXiv:2602.07609 | https://arxiv.org/abs/2602.07609 | arxiv.org/pdf/2602.07609v1 | grey (preprint) | 1 | N/A | included |
| SRC-11 | Dhar, R., Kakran, A., Karan, A., Varma, V., Vaidhyanathan, K. (2025). DRAFT-ing Architectural Design Decisions using LLMs. arXiv:2504.08207 | https://arxiv.org/abs/2504.08207 | arxiv.org/pdf/2504.08207v2 | grey (preprint) | 1 | N/A | included |
| SRC-12 | Gupta, A., Dhar, R., Feitosa, D., Vaidhyanathan, K. (2026). Context Matters: Evaluating Context Strategies for Automated ADR Generation Using LLMs. arXiv:2604.03826 | https://arxiv.org/abs/2604.03826 | arxiv.org/pdf/2604.03826v2 | grey (preprint) | 1 | N/A | included |
| SRC-13 | Karan, A., Dhar, R., Soliman, M., Vaidhyanathan, K. (2026). Can LLMs Extract Architectural Design Decisions from Source Code Commits? arXiv:2609.03721 | https://arxiv.org/abs/2609.03721 | arxiv.org/pdf/2609.03721v1 | grey (preprint) | 1 | N/A | included |
| SRC-14 | Nogueira, F., Silva, N., Conte, T. (2026). One Size Fits All? An Empirical Comparison of ADR Templates regarding Comprehension, Usability, and Ease of Adoption. arXiv:2604.27333 | https://arxiv.org/abs/2604.27333 | arxiv.org/pdf/2604.27333v1 | grey (preprint) | 1 | N/A | included |
| SRC-15 | Keeling, M. (2022). Love Unrequited: The Story of Architecture, Agile, and How Architecture Decision Records Brought Them Together. IEEE Software 39(4), 90–93 (column) | [10.1109/MS.2022.3166266](https://doi.org/10.1109/MS.2022.3166266) | ieeexplore.ieee.org/ielx7/52/9801712/09801811.pdf | grey (magazine column) | 1 | N/A | included |
| SRC-16 | Goby, D., Kappey, C. Master architecture decision records (ADRs): Best practices for effective decision-making. AWS Architecture Blog (date not captured) | https://aws.amazon.com/blogs/architecture/master-architecture-decision-records-adrs-best-practices-for-effective-decision-making/ | same | grey | 3 | N/A | included |
| SRC-17 | Red Hat (2021-12-16). Why you should be using architecture decision records to document your project | https://www.redhat.com/architect/architecture-decision-records | same | grey | 3 | N/A | included |
| SRC-18 | Taylor, T.; updated by Garn, D. (2020; updated 2025). 8 best practices for creating architecture decision records. TechTarget | https://www.techtarget.com/it-infrastructure/tip/8-best-practices-for-creating-architecture-decision-records | same | grey | 2 | N/A | included |
| SRC-19 | raphaelmansuy. architecture-decision-record (GitHub repository README, n.d.) | https://github.com/raphaelmansuy/architecture-decision-record | same | grey | 3 | N/A | included |
| SRC-20 | ADR GitHub organization. ADR Templates (n.d.) | https://adr.github.io/adr-templates | same | grey | 2 | N/A | included |
| SRC-21 | arc42 FAQ. Question C-9-3: What's an "Architecture Decision Record" (ADR)? (n.d.) | https://faq.arc42.org/questions/C-9-3/ | same | grey | 2 | N/A | included |
| SRC-22 | Fowler, M. Architecture Decision Record. martinfowler.com bliki (date not captured) | https://www.martinfowler.com/bliki/ArchitectureDecisionRecord.html | same | grey | 3 | N/A | included |
| SRC-23 | Nygard, M. (2011-11-15). Documenting Architecture Decisions. Cognitect blog | https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions | same | grey | 3 | N/A | included |
| SRC-24 | Schubanz, M., Lewerentz, C. (2020). What Matters to Students — A Rationale Management Case Study in Agile Software Development. CEUR-WS 2531, 17–26 | http://ceur-ws.org/Vol-2531/paper04.pdf | same | academic | N/A | N/A | included |
| SRC-25 | Schubanz, M. (2021). Custom-MADE — Leveraging Agile Rationale Management by Employing Domain-Specific Languages. CEUR-WS 2839, 34–41 | http://ceur-ws.org/Vol-2839/paper7.pdf | same | academic | N/A | N/A | included |
| SRC-26 | Zhou, X., Li, R., Liang, P., Zhang, B., Shahin, M., et al. (2026). Using LLMs in Generating Design Rationale for Software Architecture Decisions. ACM TOSEM 35(8), 1–38 | [10.1145/3785010](https://doi.org/10.1145/3785010) | arxiv.org/pdf/2504.20781 | academic | N/A | N/A | included |
| SRC-27 | Krijgsman, J., Maillette de Buy Wenniger, G., Maathuis, C. (2026). Capturing Design Intent Before The Code. arXiv:2611.35056 | https://arxiv.org/abs/2611.35056 | arxiv.org/pdf/2611.35056v1 | grey (preprint) | 1 | N/A | excluded — EC1 (artefact traceability framework; decisions one of several artefacts) |
| SRC-28 | Lemos, D., Aguiar, A., Harrison, N. B. (2025). Requirements for Active Assistance of Natural Questions in Software Architecture. arXiv:2506.23898 | https://arxiv.org/abs/2506.23898 | arxiv.org/pdf/2506.23898v1 | grey (preprint) | 1 | N/A | excluded — EC1 (subject is design questions, not decision records) |
| SRC-29 | TechTarget. 4 best practices for creating architecture decision records | https://techtarget.com/searchapparchitecture/tip/4-best-practices-for-creating-architecture-decision-records | redirected to SRC-18 page | grey | 2 | N/A | excluded — EC5 (byte-identical text to SRC-18) |

---

## Appendix C — Diagram Scripts

### PRISMA 2020 Flow

```mermaid
flowchart TD
  subgraph DB ["Via databases and registers"]
    A["Records identified\nDatabases n=116 (OpenAlex 75 · arXiv 26 · Crossref 15) · Registers n=0"]
    B["Records removed before screening\nDuplicates n=17 · Other n=0"]
    C["Records screened n=99"]
    D["Records excluded n=31\nEC1 n=23 · EC2 n=8"]
    E["Reports sought for retrieval n=68"]
    F["Reports not retrieved n=51"]
    G["Reports assessed for eligibility n=17"]
    H["Reports excluded n=2\nEC1 n=2"]
  end
  subgraph OTHER ["Via other methods (websites / citation searching)"]
    P["Records identified\nWebsites n=49 (web 30 · Q&A 19) · Citation searching n=94 (backward 64 · forward 30)\nDuplicates removed n=26 · Excluded at title screen n=88"]
    Q["Reports sought n=29"]
    R["Reports not retrieved n=17"]
    S["Reports assessed n=12"]
    T["Reports excluded n=1\nEC5 n=1"]
  end
  A --> B --> C
  C --> D
  C --> E
  E --> F
  E --> G
  G --> H
  G --> incl["Studies included n=26\nAcademic n=11 · Grey n=15\nReports of included studies n=26"]
  P --> Q --> R
  Q --> S --> T
  S --> incl
```

---

## Appendix D — TODO List

1. Grilled review pass (OVR-13) offered to the author proxy and declined (AD-12); offer again to a live author.
2. Re-run retrieval with institutional access for the 68 not-retrieved reports; re-classify and check whether G1 and G4 persist.
3. Second classifier for the research-type facet on SRC-03, SRC-08, SRC-15, SRC-20 (borderline calls, E.4).

---

## Appendix E — Review Records

### E.1 Search log

All rows dated 2026-12-08. Records taken = records entering PRISMA.

| # | Purpose | Query | Source | Date | Hits reported | Records taken |
|---|---|---|---|---|---|---|
| L1 | probe | `search="architecture decision record"` | OpenAlex API | 2026-12-08 | 798 | 0 |
| L2 | probe | `abs:"architecture decision"` | arXiv API | 2026-12-08 | 200 | 0 |
| L3 | probe | `query.bibliographic=architecture decision records` | Crossref API | 2026-12-08 | 1,523,085 | 0 |
| L4 | probe | `architecture decision records` | Semantic Scholar API | 2026-12-08 | none — HTTP 429 | 0 |
| L5 | probe | `architecture decision record` (pagesize 1) | Stack Exchange API | 2026-12-08 | 9 | 0 |
| L6 | identification | AS1 | OpenAlex `title_and_abstract.search` | 2026-12-08 | 152 | 15 |
| L7 | identification | AS2 | OpenAlex | 2026-12-08 | 206 | 15 |
| L8 | identification | AS3 | OpenAlex | 2026-12-08 | 227 | 15 |
| L9 | identification | AS1 as `abs:"…"` OR-list (4 phrases) | arXiv API | 2026-12-08 | 15 | 10 |
| L10 | identification | AS2 as `(abs:… OR …) AND (abs:documentation OR abs:documenting OR abs:capture)` | arXiv API | 2026-12-08 | 6 | 6 |
| L11 | identification | AS3 as `abs:"architectural knowledge" AND abs:decision AND (…)` | arXiv API | 2026-12-08 | 11 | 10 |
| L12 | identification | `architecture decision records` | Crossref `query.bibliographic` | 2026-12-08 | 1,523,085 | 5 |
| L13 | identification | `documenting architectural design decisions` | Crossref | 2026-12-08 | 2,870,501 | 5 |
| L14 | identification | `architectural knowledge management decisions` | Crossref | 2026-12-08 | 5,366,904 | 5 |
| L15 | identification | Q1 `architecture decision record` | Stack Exchange `softwareengineering` | 2026-12-08 | 9 | 9 |
| L16 | identification | Q2 `document architecture decisions` | Stack Exchange `softwareengineering` | 2026-12-08 | 10 | 10 |
| L17 | identification | GS1 | Web search | 2026-12-08 | not reported by tool (10 links) | 10 |
| L18 | identification | GS2 | Web search | 2026-12-08 | not reported by tool (14 links; top 10 taken) | 10 |
| L19 | identification | AS4 (widened for K3/K4) | OpenAlex | 2026-12-08 | 671 | 15 |
| L20 | identification | GS3 (widened for K1) | Web search | 2026-12-08 | not reported by tool (18 links; top 10 taken) | 10 |
| L21 | identification | AS5 (widened for K4) | OpenAlex | 2026-12-08 | 776 | 15 |
| L22 | probe | `title.search:demystifying architecture` (post-protocol known-item lookup; see mode finding F5) | OpenAlex | 2026-12-08 | 76 | 0 |
| L23 | snowballing | backward from SRC-08 (`referenced_works`; 31 refs, 29 resolved) | OpenAlex | 2026-12-08 | 31 | 29 |
| L24 | snowballing | forward `cites:` SRC-08, sort cited_by_count, top 10 | OpenAlex | 2026-12-08 | 142 | 10 |
| L25 | snowballing | backward from SRC-01 | OpenAlex | 2026-12-08 | 8 | 8 |
| L26 | snowballing | forward `cites:` SRC-01, top 10 | OpenAlex | 2026-12-08 | 28 | 10 |
| L27 | snowballing | backward from SRC-06 | OpenAlex | 2026-12-08 | 27 | 27 |
| L28 | snowballing | forward `cites:` SRC-06, top 10 | OpenAlex | 2026-12-08 | 100 | 10 |
| L29 | retrieval | OA full text for 68 sought DB records (OpenAlex `oa_url`, arXiv PDF, OpenAlex DOI lookup for Crossref-only rows) | publisher / repository / arXiv hosts | 2026-12-08 | n/a | 0 |
| L30 | retrieval | 12 grey URLs (11 sought + L20#4 as host for L21#1) | source sites | 2026-12-08 | n/a | 0 |
| L31 | retrieval | PDF links on 4 research.rug.nl landing pages (L7#6, L8#12, L21#4, L21#9) — all returned HTML challenge | research.rug.nl | 2026-12-08 | n/a | 0 |
| L32 | retrieval | https retry of corrupt PDF (L6#14) | ceur-ws.org | 2026-12-08 | n/a | 0 |
| L33 | retrieval | OA full text for 8 snowball records with `oa_url` | repository / arXiv hosts | 2026-12-08 | n/a | 0 |
| L34 | retrieval | D34 re-score: `works/{id}` or `works/doi:{doi}` for the 66 not-retrieved bibliographic records; field `abstract_inverted_index` | OpenAlex API | 2026-12-08 | n/a — 66 lookups, 66 HTTP 200, 52 abstracts | 0 |
| L35 | retrieval | D34 re-score: `works/{doi}` field `abstract` for the 14 records without an OpenAlex abstract (13 DOIs; L19#11 no DOI) | Crossref API | 2026-12-08 | n/a — 13 HTTP 200, 0 abstracts | 0 |
| L36 | retrieval | D34 re-score: `doi.org` redirect (or OpenAlex landing URL) for the same 14 records; meta description | publisher landing pages (Springer, Elsevier, Taylor & Francis, research.rug.nl) | 2026-12-08 | n/a — 7 Springer pages gave truncated snippets only; L8#2 full book description; 6 none | 0 |
| L37 | retrieval | D34 re-score: Springer chapter pages, abstract section (8 records) | link.springer.com | 2026-12-08 | n/a — 6 full abstracts (L6#3, L8#4, L8#8, SB#11, SB#24, SB#25); SB#26 none; L8#2 front matter only | 0 |
| L38 | retrieval | D34 re-score: `paper/batch` `fields=title,abstract` for 6 DOIs (L19#4, L13#5, L7#2, L8#1, SB#78, SB#26) | Semantic Scholar API | 2026-12-08 | n/a — HTTP 200; 5 titles, 0 abstracts | 0 |
| L39 | retrieval | D34 re-score: article pages for L19#4, L19#11, L13#5 | sciencedirect.com · research.rug.nl · taylorfrancis.com | 2026-12-08 | n/a — 403 · 404 · 403 | 0 |
| L40 | retrieval | D34 re-score: repository locations listed by OpenAlex (L8#1 ×3, L19#4, L7#2, SB#26, SB#78) | eprints.lancs.ac.uk · digital.library.adelaide.edu.au · researchrepository.ul.ie · research.rug.nl · jglobal.jst.go.jp | 2026-12-08 | n/a — 3 abstracts (L19#4, L7#2, SB#26 via research.rug.nl); others timeout, 302, no abstract or 503 | 0 |
| L41 | retrieval | D34 re-score: research.rug.nl by UUID for L8#1, L19#11 | research.rug.nl | 2026-12-08 | n/a — 2 abstracts | 0 |
| L42 | retrieval | D34 re-score: retry of the two grey not-retrieved URLs (L18#2, L20#9) | medium.com · slideshare.net | 2026-12-08 | n/a — 403 client challenge · Cloudflare challenge | 0 |

**Identification totals:** databases L6–L14, L19, L21 = 75 + 26 + 15 = 116. Websites L15–L18, L20 = 19 + 30 = 49. Citation searching L23–L28 = 64 backward + 30 forward = 94. Total 259.

### E.2 Screening log

**Deduplication (databases, 17):** L21#7, L12#1 = L6#1 · L21#10 = L6#2 · L21#11 = L6#3 · L9#5, L12#5 = L6#7 · L9#2, L11#1 = L6#8 · L10#5, L11#9 = L9#9 · L11#2 = L9#1 · L11#3 = L7#15 · L11#5 = L10#2 · L11#7 = L10#3 · L13#1 = L7#9 · L13#2 = L7#5 · L13#3 = L7#2. (L12#2 and L12#3 are distinct DOIs, not duplicates.)

**Deduplication (other methods, 26):**
1. Websites (6): L17#3 (amazonaws.cn mirror of L17#1) · L17#9 (redhat.com/en/blog = L17#5) · L18#4 (same Medium post as L18#2) · L20#1 = L17#5 · L20#5 = L17#4 · L20#4 (author copy of L21#1; kept as retrieval host for L21#1).
2. Citation (20): already in database set — SB#8, 9, 15, 18, 19, 20, 23, 48, 49, 50, 55, 68, 70, 74, 76, 77; repeated within snowballing — SB#40, 42, 59, 71.

**Title/abstract screen — databases (99 screened; 31 excluded):**

| Row | Sought | Excluded (reason) |
|---|---|---|
| L6 | #1, 2, 3, 4, 5, 7, 8, 9, 14, 15 | #6, 10 datasets; #11, 12 conference abstracts; #13 supplementary (EC2) |
| L7 | #1–#15 | — |
| L8 | #1–#15 | — |
| L9 | #1, 4, 7, 9, 10 | #3 GenAI guardrails; #6 SLM reasoning; #8 knowledge-loss risk (EC1) |
| L10 | #2, 3 | #1 requirements debt; #4 speech quality; #6 web parallelism (EC1) |
| L11 | #6 | #4 CPS security; #8 cloud design assistant; #10 decision-making practices (EC1) |
| L12 | #4 | #2, 3 peer-review letters (EC2) |
| L13 | #4, 5 | — |
| L14 | #1, 2, 4, 5 | #3 building information management (EC1) |
| L19 | #1, 4, 11 | #2, 3, 5–10, 12–15 decision-making methods (EC1) |
| L21 | #1–#6, 8, 9, 12, 14 | #13 dataset (EC2); #15 NFRs in decision making (EC1) |

**Title screen — websites (43 screened; 32 excluded):**
1. L15#1–9, L16#1–10: EC1 (general design questions; none on decision records).
2. EC2: L17#2 (AWS guide "Next steps and resources" listing page) · L18#3 (dataset HTML file) · L18#5 (search-index page).
3. EC3: L17#10, L18#9, L18#10 (repository forks) · L18#6, L20#8 (single project ADRs) · L18#7, L18#8 (gists) · L20#6 (project ADR folder index).
4. EC4: L17#4 (agilealliance.org/?p=8045735, no title in result) · L20#10 (hub.packtpub.com/?p=19256).
5. Sought (11): L17#1, 5, 6, 7, 8 · L18#1, 2 · L20#2, 3, 7, 9.

**Title screen — citation (74 new; 56 excluded EC1; 18 sought).** SB indices are positions in the combined L23–L28 result set.
1. Sought: SB#11, 14, 16, 24, 25, 26, 27, 28, 30, 43, 44, 52, 53, 56, 78, 80, 82, 92.
2. EC1 — research-method texts: SB#0, 1, 4, 5, 7, 10, 13, 39, 65, 67. NLP/ML foundations: SB#57, 58, 60–64, 66, 69, 72, 73, 75, 79, 81. Other architecture topics or domains: SB#2, 3, 12, 17, 21, 22, 29, 31–35, 38, 41, 51, 84–86, 88, 89, 91. Decision-making, not documentation: SB#6, 45, 47, 54, 83, 87, 90, 93. General documentation: SB#36, 37, 46.

**Retrieval and full-text eligibility:**

| Stream | Retrieved and assessed | Not retrieved (reason) |
|---|---|---|
| Databases (68 sought) | L6#2, 7, 8, 14 · L7#13, 15 · L21#1 (via L20#4), 5 · L9#1, 4, 7, 9, 10 · L10#2, 3 · L11#6 · L12#4 = 17 | 51 — tally below |
| Websites (11 sought) | L17#1, 5, 6, 7, 8 · L18#1 · L20#2, 3, 7 = 9 | 2 — L18#2 (Medium 403) · L20#9 (SlideShare, no text) |
| Citation (18 sought) | SB#52, 56, 92 = 3 | 15 — no OA URL (10): SB#11, 14, 25, 26, 27, 43, 44, 78, 80, 82 · bot challenge, 403 or empty response (5): SB#16, 24, 28, 30, 53 |

**Database not-retrieved tally (51):** no OA URL 39 (L6#1, 3, 5, 9, 15; L7#1, 3, 4, 5, 7, 8, 9, 11, 14; L8#2, 3, 4, 5, 6, 7, 9, 10, 11, 14, 15; L19#1, 4, 11; L21#2, 3, 6, 8, 12, 14; L13#4, 5; L14#1, 2, 5) · publisher 403/404 or blocked handle 5 (L6#4, L7#2, L7#10, L8#1, L8#13) · bot challenge or landing page without PDF 7 (L7#6, L7#12, L8#8, L8#12, L21#4, L21#9, L14#4). 39 + 5 + 7 = 51.

**Full-text exclusions (3):** SRC-27 (L9#7) EC1 · SRC-28 (L11#6) EC1 · SRC-29 (L17#8) EC5.

### E.3 Per-criterion rubric scores

Not applicable for `mapping` (Petersen et al. 2008, A5b §3.2).

### E.4 Classification records

| SRC-NN | Research-type facet | Topic facet | Keywords (from abstract / intro) |
|---|---|---|---|
| SRC-01 | solution proposal | T1 Templates & formats | Markdown template; decision capturing tool; early validation in one OSS project |
| SRC-02 | validation research | T4 AI/LLM-assisted | multi-agent; meeting transcripts; Nygard-format drafts; feasibility study |
| SRC-03 | evaluation research | T5 Practice & guidance | ADRs in ≈550 OSS repos; decision taxonomies; MADR compliance. *Borderline: also proposes a mining approach* |
| SRC-04 | solution proposal | T1 Templates & formats | generalised MADR; reuse of decision knowledge |
| SRC-05 | solution proposal | T3 Tools & visualisation | ontology-driven visualisation; product audits; real-world examples |
| SRC-06 | validation research | T4 AI/LLM-assisted | LLM ADR generation; exploratory empirical study |
| SRC-07 | solution proposal | T2 Decision models & frameworks | operational model of design decisions; rationale capture |
| SRC-08 | evaluation research | T2 Decision models & frameworks | ISO/IEC/IEEE 42010 viewpoints; industrial case study. *Borderline: novel framework, evaluated in industry* |
| SRC-09 | validation research | T4 AI/LLM-assisted | agentic AKM; ADR generation from repositories |
| SRC-10 | validation research | T4 AI/LLM-assisted | decision violations; 980 ADRs; multi-LLM agreement |
| SRC-11 | validation research | T4 AI/LLM-assisted | fine-tuned and retrieval-augmented ADR drafting |
| SRC-12 | validation research | T4 AI/LLM-assisted | context strategies; 750 repos; ADR generation fidelity |
| SRC-13 | validation research | T4 AI/LLM-assisted | design decisions from commits; recovery |
| SRC-14 | validation research | T1 Templates & formats | five templates; DESMET; controlled experiment |
| SRC-15 | opinion paper | T5 Practice & guidance | history; agile and architecture; ADRs as bridge. *Borderline: author's experience* |
| SRC-16 | experience paper | T5 Practice & guidance | 200+ ADRs across AWS projects; lessons |
| SRC-17 | opinion paper | T5 Practice & guidance | why use ADRs; onboarding; distributed projects |
| SRC-18 | opinion paper | T5 Practice & guidance | best practices; status lifecycle; tools list |
| SRC-19 | opinion paper | T5 Practice & guidance | how to start; decision identification; examples |
| SRC-20 | solution proposal | T1 Templates & formats | template catalogue (MADR, Nygard, Y-statement). *Borderline: catalogue page* |
| SRC-21 | opinion paper | T1 Templates & formats | Nygard format fields; status values |
| SRC-22 | opinion paper | T5 Practice & guidance | store in repo; lightweight markup; scope |
| SRC-23 | solution proposal | T1 Templates & formats | proposes the ADR format; title, context, decision, status, consequences |
| SRC-24 | validation research | T5 Practice & guidance | rationale management in Scrum; student case study |
| SRC-25 | solution proposal | T3 Tools & visualisation | DSL-based rationale management; agile workflow tooling |
| SRC-26 | validation research | T4 AI/LLM-assisted | LLM-generated design rationale for decisions |

Count check: 26 rows = PRISMA included 26.

---

## Output Schema (F7)

| # | Rule | Check | Result | Evidence |
|---|---|---|---|---|
| 1 | OVR-01 | ≥ 1 `BusinessGoals.*` | **pass** | Metadata, Handoff (canonical lines 1040, 1042) |
| 2 | OVR-02 | ≥ 1 Workflow ID | **pass** | `Workflows.EngineeringDocumentation` (canonical line 1113) |
| 3 | OVR-06 | Handoff, all fields | **pass** | ClickUp = "not published" |
| 4 | OVR-12 | mapping ≤ 5 pages | **pass** | ≈ 1,900 words body + App. A + App. D (≈ 3.8 pages) + 1 diagram page ≈ 4.8 ≤ 5. Estimate by word count; tables counted as words |
| 5 | OVR-13 | Grilled review pass offered | **pass (simulated)** | Offered to proxy; declined (AD-12); Appendix D item 1 |
| 6 | OVR-16 | A B C D in order; E present; E.3 n/a; E.4 classification | **pass** | All present |
| 7 | OVR-17 | Claims cite SRC-NN; all in Appendix B | **pass** | §6M findings cite SRC-NN; Appendix B lists SRC-01–29. Record IDs (L6#1 etc.) cite unretrieved records by search-log row |
| 8 | OVR-18 | Short sentences, lists | **pass** | Body in lists and tables |
| 9 | OVR-20 | Protocol recorded | **pass** | §1, §2 |
| 10 | OVR-21 | PRISMA counts at every stage, reconcile | **pass** | §3; E.1 totals; E.2 tallies. Academic/grey split shown at Included (not required for mapping) |
| 11 | OVR-22 | Rubric | **n/a** | mapping |
| 12 | OVR-23 | Verdicts | **n/a** | mapping; no verdicts present |
| 13 | OVR-24 | Scheme, E.4, frequency table, cross-tab sum, gaps/clusters, no verdicts | **pass** | §6M; E.4 (26 rows); cross-tab total 26 = included 26 |
| 14 | OVR-25 | SIGSOFT 8 Essential | **pass** | Table below |
| 15 | OVR-26 | SRC-NN has opened full text; counts trace | **pass** | Every SRC opened (Appendix B "Text opened at"); 68 not-retrieved records have no SRC-NN |

**ACM SIGSOFT "Systematic Reviews" — 8 Essential attributes (A7):**

| # | Essential attribute | Present? | Evidence |
|---|---|---|---|
| 1 | identifies type of review (e.g. case survey, critical review, meta-analysis, meta-synthesis, scoping review) | **pass** | Systematic mapping study (Metadata, §2) |
| 2 | presents step-by-step, systematic, replicable description of search process including search terms | **pass** | §2; E.1 per-channel syntax, caps, dates |
| 3 | defines clear selection criteria | **pass** | §2 IC1–IC4, EC1–EC5 |
| 4 | specifies the data extracted from each primary study; explains relationships to research questions | **pass** | E.4: two facets plus keywords; RQ asks for types and topics |
| 5 | describes in detail how data were extracted and synthesized (can be qualitative or quantitative) | **pass** | §6M scheme method; counts and cross-tab |
| 6 | describes coding scheme(s) and their use | **pass** | §6M classification scheme; E.4 |
| 7 | clear chain of evidence from the extracted data to the answers to the research question(s) | **pass** | E.4 → frequency table → cross-tab → findings |
| 8 | presents conclusions or recommendations for practitioners/non-specialists | **pass (thin)** | §8 follow-up reviews; no practitioner guidance by design (mapping) |

PRISMA flow and quality assessment are Desirable in SIGSOFT; this mode requires the PRISMA flow (declared extension). Quality assessment is not performed in mapping.

---
---

# Outside the review proper

## Simulated author decisions

| # | Mode step | Decision | Basis |
|---|---|---|---|
| AD-01 | Opening | RQ verbatim from the task brief; keywords: ADR, architectural design decision, architectural knowledge, decision documentation | Task brief |
| AD-02 | Opening | Origin standalone; originating request recorded verbatim | Task brief, D16 |
| AD-03 | Opening | `BusinessGoals.OperationalEfficiency`, `BusinessGoals.ProcessOptimisation`; `Workflows.EngineeringDocumentation` | Canonical lines 1040, 1042, 1113; same as originating MLR |
| AD-04 | Anchor 1 | Comparison recorded as "none — mapping" with a follow-up baseline | A5b §3.2; mode Anchor 1 has no mapping variant |
| AD-05 | Anchor 2 | Method `mapping` (standalone: free choice). Time box ~25 min search and retrieval; D26-style limitations declared | D21, task brief |
| AD-06 | Anchor 2 | Grey channels included (web, Stack Exchange) although mode's mapping source list names only databases and snowballing | Task brief; A5b broad inclusion |
| AD-07 | Anchor 2 | Known items K1–K4 as in §2 | Task brief, D24 |
| AD-08 | Anchor 2 | Caps: OpenAlex 15, arXiv 10, Crossref 5, web 10, Stack Exchange 10; forward snowballing top 10 by citations | Time box |
| AD-09 | Anchor 3 | Open-access full text only; landing pages and bot challenges = not retrieved | OVR-26; time box |
| AD-10 | Anchor 3 | All screening decisions as proposed. Arxiv preprints without a confirmed peer-reviewed version = grey t1. IEEE Software column = grey t1 (magazine, not peer-reviewed). CEUR workshop papers = academic | §3.3 |
| AD-11 | Anchor 3.5 | Start set SRC-08 (most-cited included academic), SRC-01 (known item K2), SRC-06 (most-cited recent) | §3.5 |
| AD-12 | OVR-13 | Review pass offered; declined by proxy; deferred to a real author | No live author |
| AD-13 | Anchor 6M | Topic categories T1–T5 and all facet values as in E.4; borderline calls flagged | Keywording |

---

## Re-score under D34 (abstract-only classification)

> Test of decision D34 on this run's data (TODO Step 7). Mode at f579942: for `mapping`, an opened abstract suffices to classify (§3.3 "Screen 2 — Classification"); abstract-only records sit in box G, not box F. No new identification searches. Protocol, IC1–IC4, EC1–EC5 and topic categories T1–T5 unchanged. Author proxy as before; one classifier.

### R.1 Retrieval under D34

1. Scope: the 68 records recorded as not retrieved (E.2): 51 database, 2 website, 15 citation.
2. Lookups L34–L42 (E.1), 13:51–14:06, about 15 minutes. Public identifiers only (OpenAlex ID, DOI, URL).
3. Abstracts obtained: 64 of 68. OpenAlex 52 · Springer pages 7 (6 chapter abstracts + 1 book description) · research.rug.nl 5.
4. Two opened abstracts were too poor to screen or classify, and full text stayed inaccessible. They stay in box F (see finding R1):
   1. SB#16 "The Decision View's Role in Software Architecture Practice" (IEEE Software 2009). The abstract is about software complexity in general; it never mentions decisions or documentation.
   2. L21#12 "Architectural Decisions as Reusable Design Assets" (IEEE Software 2011). The abstract covers only which decisions are key; it cannot tell IC4 from EC1.
5. No accessible text at all (4): L13#5 (Taylor & Francis 403; no abstract in OpenAlex, Crossref or Semantic Scholar) · SB#78 (Elsevier; no abstract anywhere; jglobal 503) · L18#2 (Medium 403) · L20#9 (SlideShare, Cloudflare challenge).
6. So 62 records moved to box G: 49 database, 13 citation. Website records gained none.
7. Host note: research.rug.nl returned bot challenges at L31 but served abstract pages at L40–L41. Some of the original "not retrieved" results depended on when the host was asked.

### R.2 Eligibility of the 62 newly assessed records

Applied against the existing IC/EC from the abstract alone. Rule used for AS3-type architectural-knowledge (AK) records: include only when the abstract treats AK as design decisions and their rationale. Otherwise EC1.

1. Included: 53 (SRC-30–SRC-82). Database 42, citation 11.
2. Excluded: 9 (SRC-83–SRC-91).
   1. EC1, 8: L8#3, L8#5, L8#11, L8#15, L14#2, L14#5, SB#28, SB#43.
   2. IC1, 1: L14#4. The opened abstract is French only, and the language of the thesis was not confirmed.
3. Reasons per record are in the Appendix B rows below.
4. Known items: K3 (Jansen & Bosch, L19#1 → SRC-62) and K4 (Tyree & Akerman, L21#2 → SRC-65) are now in the map. This closes §7 item 7.

### R.3 Updated PRISMA 2020 counts

| Box | Databases — original | Databases — D34 | Other methods — original | Other methods — D34 |
|---|---|---|---|---|
| Identified | 116 | 116 | 143 (websites 49 · citation 94) | 143 |
| Duplicates removed | 17 | 17 | 26 | 26 |
| Screened | 99 | 99 | 117 | 117 |
| Excluded at title/abstract | 31 | 31 | 88 | 88 |
| E Sought for retrieval | 68 | 68 | 29 | 29 |
| F Not retrieved | 51 | **2** (L13#5, L21#12) | 17 | **4** (L18#2, L20#9, SB#16, SB#78) |
| G Assessed for eligibility | 17 | **66** | 12 | **25** |
| H Excluded at eligibility | 2 (EC1 2) | **9** (EC1 8 · IC1 1) | 1 (EC5 1) | **3** (EC5 1 · EC1 2) |
| Included | 15 | **57** | 11 | **22** |

**Arithmetic:**
1. Databases: 116 − 17 = 99 screened. 99 − 31 = 68 sought. 68 − 2 = 66 assessed (17 + 49). 66 − 9 = 57 included (15 + 42).
2. Other methods: 143 − 26 = 117 screened. 117 − 88 = 29 sought. 29 − 4 = 25 assessed (12 + 13). 25 − 3 = 22 included (11 + 11).
3. Total: 259 identified − 43 duplicates = 216 screened. 216 − 119 = 97 sought. 97 − 6 not retrieved = 91 assessed. 91 − 12 excluded = **79 included** (26 + 53).
4. Studies vs reports: 79 reports. Four groups report the same work: SRC-44/45/46 (Triple View Model), SRC-51/53 (EAGLE), SRC-66/69 (ABB add-in), SRC-50/76 (book and its chapter). That gives 79 − 5 = **74 studies**. Each report is classified on its own abstract, so the map below counts reports.

```mermaid
flowchart TD
  subgraph DB ["Via databases and registers"]
    A["Records identified\nDatabases n=116 (OpenAlex 75 · arXiv 26 · Crossref 15) · Registers n=0"]
    B["Records removed before screening\nDuplicates n=17 · Other n=0"]
    C["Records screened n=99"]
    D["Records excluded n=31\nEC1 n=23 · EC2 n=8"]
    E["Reports sought for retrieval n=68"]
    F["Reports not retrieved n=2"]
    G["Reports assessed for eligibility n=66\nFull text n=17 · Abstract only n=49"]
    H["Reports excluded n=9\nEC1 n=8 · IC1 n=1"]
  end
  subgraph OTHER ["Via other methods (websites / citation searching)"]
    P["Records identified\nWebsites n=49 (web 30 · Q&A 19) · Citation searching n=94 (backward 64 · forward 30)\nDuplicates removed n=26 · Excluded at title screen n=88"]
    Q["Reports sought n=29"]
    R["Reports not retrieved n=4"]
    S["Reports assessed n=25\nFull text n=12 · Abstract only n=13"]
    T["Reports excluded n=3\nEC5 n=1 · EC1 n=2"]
  end
  A --> B --> C
  C --> D
  C --> E
  E --> F
  E --> G
  G --> H
  G --> incl["Studies included n=74\nReports of included studies n=79\nFull text n=26 · Abstract only n=53"]
  P --> Q --> R
  Q --> S --> T
  S --> incl
```

### R.4 Abstract-only vs full-text split (D34)

1. Included 79: full text 26 (33%, SRC-01–26), abstract only 53 (67%, SRC-30–82).
2. By type, new 53: academic 41, grey 9 (6 theses, 1 book, 1 book chapter, 1 workshop item with unconfirmed venue), undetermined 3. Combined with the original 26: academic 52, grey 24, undetermined 3.
3. "Undetermined" means three IEEE Software items (SRC-30, 65, 67). A feature article and a column (§3.3) cannot be told apart from the abstract (finding R5).

### R.5 D34 retrieval-gap rule

- Rule: if more than 50% of sought records (box E) have no accessible text (box F), note a retrieval gap.
- Result: box F = 6 of box E = 97, or 6.2% (databases 2/68 = 2.9%; other methods 4/29 = 13.8%). Under 50%, so **no retrieval gap**.
- Under the original full-text rule, box F was 68/97 = 70%, which would have triggered the note.
- §7 item 1 now applies only to full-text depth: two thirds of the map rests on abstracts.

### R.6 Updated frequency table (79 sources)

| Facet | Category | Original (26) | New (53) | D34 total (79) |
|---|---|---|---|---|
| Research type | Validation research | 10 | 13 | 23 |
| Research type | Evaluation research | 2 | 7 | 9 |
| Research type | Solution proposal | 7 | 21 | 28 |
| Research type | Philosophical paper | 0 | 8 | 8 |
| Research type | Opinion paper | 6 | 4 | 10 |
| Research type | Experience paper | 1 | 0 | 1 |
| Topic | T1 Templates & formats | 6 | 2 | 8 |
| Topic | T2 Decision models & frameworks | 2 | 21 | 23 |
| Topic | T3 Tools & visualisation | 2 | 19 | 21 |
| Topic | T4 AI/LLM-assisted | 8 | 5 | 13 |
| Topic | T5 Practice & guidance | 8 | 6 | 14 |

**Topic scheme:** no new topic category was needed; every new abstract fitted T1–T5. There was one point of strain: two decision-recovery techniques that do not use AI (SRC-37 ADDRA, SRC-39 RecovAr) were placed in T3, and are flagged in E.4. Machine-learning recovery (SRC-81, SRC-82) went to T4. Two sources do not justify a sixth category; if a later run adds more non-AI recovery work, a "recovery & mining" topic should be considered.

### R.7 Updated cross-tab (research type × topic)

| | T1 | T2 | T3 | T4 | T5 | Total |
|---|---|---|---|---|---|---|
| Validation research | 2 | 5 | 3 | 12 | 1 | 23 |
| Evaluation research | 1 | 2 | 2 | 0 | 4 | 9 |
| Solution proposal | 4 | 10 | 13 | 1 | 0 | 28 |
| Philosophical paper | 0 | 6 | 2 | 0 | 0 | 8 |
| Opinion paper | 1 | 0 | 1 | 0 | 8 | 10 |
| Experience paper | 0 | 0 | 0 | 0 | 1 | 1 |
| **Total** | 8 | 23 | 21 | 13 | 14 | **79** |

_Cross-tab counts sum to 79 included sources, which matches the PRISMA reports of included studies (79)._ The cells are the original cross-tab (§6M) plus the new E.4 rows below.

### R.8 Clusters and gaps after re-score

**Clusters:**
1. New, largest: solution proposal × T3 tools, 13 (SRC-05, 25, 36, 37, 38, 43, 51, 53, 54, 58, 68, 75, 77).
2. C1 validation × T4 AI/LLM: 8 → 12, adding SRC-33, 34, 56, 81. Still all dated 2020 or later.
3. New: solution proposal × T2 decision models, 10. Mostly 2005–2014.
4. C2 opinion × T5: 5 → 8, adding SRC-30, 52, 65.
5. C3 solution proposal × T1: 4, unchanged.
6. Time shape: the original map was skewed to 2024–2026. The new sources are mostly 2005–2014 (36 of 53). The map now has two humps: 2005–2014 decision models, tools and AK work, and 2023–2026 ADR and LLM work.

**Gaps:**
1. **G1 Evaluation research: partly an access artefact.**
   - Count rose from 2 of 26 (8%) to 9 of 79 (11%).
   - Three of the four records G1 named turned out to be evaluation research: L6#3 → SRC-31 (action research introducing ADRs at a company), L6#4 → SRC-32 (MSR study of ADR adoption), L6#15 → SRC-35 (921 open-source repositories; ADR variables show small correlations with quality and productivity). L6#1 → SRC-30 is an opinion paper.
   - The claim "no included source evaluates the effect of ADRs on project outcomes in industry" no longer holds. SRC-31 is one industrial case; SRC-35 is open-source and correlational only.
   - Evaluation research is still well behind validation research (23) and solution proposals (28). The gap is narrower but not closed.
2. **G4 Decision models and tools (T2, T3): an access artefact.**
   - Count rose from 4 of 26 (15%) to 44 of 79 (56%). T2 and T3 are now the two largest topics.
   - The 2005–2014 architectural-knowledge literature (L7, L8, L19, L21, snowballing) was paywalled, not absent.
   - G4 is withdrawn. The follow-up in §8 item 4 is no longer a gap review. The mapping study SRC-63 (L19#4, 144 papers, 2002–2012) already covers this ground.
3. **G2 template comparison in practice: persists.** The new T1 sources are SRC-60 (a lab experiment on which rationale categories to record) and SRC-80 (ADR-E, an extended template in two industrial cases). Neither compares templates in practice.
4. **G3 AI/LLM × evaluation research: persists, still 0.** All 13 T4 sources are validation research or solution proposals.
5. **G5: half artefact.**
   - Philosophical papers 0 → 8, all 2004–2014 conceptual work (e.g. SRC-62 K3, SRC-73 decision ontology). That half was an artefact.
   - Experience papers still 1 (SRC-16). That half persists.
6. **New gap G6 — Practice & guidance × validation or solution research: 1 and 0.** The T5 evidence is opinion (8) or evaluation (4). No validated guidance intervention appears beyond SRC-24.
7. §8 items 1–3 and 5 stand. Item 4 (G4) is withdrawn. Item 1 (G1) can start from SRC-31 and SRC-35 rather than from unretrieved records.

### R.9 Appendix B — additional rows (SRC-30–SRC-91)

Text opened at = "abstract only", with the host where the abstract was read. Rubric status N/A (mapping). Full references use the author names as OpenAlex returns them (OpenAlex `works`, retrieved at L34).

| SRC-NN | Full reference | Link / DOI | Text opened at | Type | Tier (grey) | Rubric status | Disposition |
|---|---|---|---|---|---|---|---|
| SRC-30 | Michael Keeling (2022). The Psychology of Architecture Decision Records. IEEE Software 39(6), 114–117 | [10.1109/ms.2022.3198195](https://doi.org/10.1109/ms.2022.3198195) | abstract only (OpenAlex) | undetermined | — | N/A | included |
| SRC-31 | Bardha Ahmeti, Maja Linder, Raffaela Groner, et al. (2024). Architecture Decision Records in Practice: An Action Research Study. Lecture notes in computer science, 333–349 | [10.1007/978-3-031-70797-1_22](https://doi.org/10.1007/978-3-031-70797-1_22) | abstract only (Springer page) | academic | N/A | N/A | included |
| SRC-32 | Georg Buchgeher, Stefan Schöberl, Verena Geist, et al. (2023). Using Architecture Decision Records in Open Source Projects—An MSR Study on GitHub. IEEE Access 11, 63725–63740 | [10.1109/access.2023.3287654](https://doi.org/10.1109/access.2023.3287654) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-33 | Niclas Soika (2026). Derivation of Architecture Decision Records for RCEnvironment and their Validation using jQAssistant. elib (German Aerospace Center) | https://openalex.org/W7161105475 | abstract only (OpenAlex) | grey (thesis) | 1 | N/A | included |
| SRC-34 | Aleksei Karetnikov, Lisa Ehrlinger, Georg Buchgeher, et al. (2024). Semantic Modeling of Architecture Decision Records to Enable AI-based Analysis. IEEE International Conference on Software Analysis, Evolution and Reengineering (SANER), 62–66 | [10.1109/saner60148.2024.00014](https://doi.org/10.1109/saner60148.2024.00014) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-35 | E. G. Santana, Gustavo B. Figueiredo, Maycon Leone Maciel Peixoto, et al. (2026). Architecture Decision Records: Adoption, Impact, and Developer Engagement in Open-Source Software. IEEE International Conference on Software Architecture (ICSA), 335–345 | [10.1109/icsa66085.2026.00040](https://doi.org/10.1109/icsa66085.2026.00040) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-36 | Larix Lee, Philippe B. Kruchten (2007). Capturing Software Architectural Design Decisions. Conference proceedings - Canadian Conference on Electrical and Computer Engineering, 686–689 | [10.1109/ccece.2007.176](https://doi.org/10.1109/ccece.2007.176) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-37 | Anton Jansen, Jan Bosch, Paris Avgeriou (2007). Documenting after the fact: Recovering architectural design decisions. Journal of Systems and Software 81(4), 536–557 | [10.1016/j.jss.2007.08.025](https://doi.org/10.1016/j.jss.2007.08.025) | abstract only (research.rug.nl) | academic | N/A | N/A | included |
| SRC-38 | Larix Lee, Philippe B. Kruchten (2008). Customizing the capture of software architectural design decisions. Conference proceedings - Canadian Conference on Electrical and Computer Engineering, 000693–000698 | [10.1109/ccece.2008.4564624](https://doi.org/10.1109/ccece.2008.4564624) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-39 | Arman Shahbazian, Youn Kyu Lee, Duc Le, et al. (2018). Recovering Architectural Design Decisions. IEEE International Conference on Software Architecture (ICSA), 95–9509 | [10.1109/icsa.2018.00019](https://doi.org/10.1109/icsa.2018.00019) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-40 | Rafael Capilla, Francisco Nava, Juan Carlos Dueñas (2007). Modeling and Documenting the Evolution of Architectural Design Decisions. venue not given, 9 | [10.1109/shark-adi.2007.9](https://doi.org/10.1109/shark-adi.2007.9) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-41 | A. Jansen (2008). Architectural design decisions. University of Groningen research database (University of Groningen / Centre for Information Technology) | https://openalex.org/W1591328856 | abstract only (OpenAlex) | grey (thesis) | 1 | N/A | included |
| SRC-42 | Mojtaba Shahin, Peng Liang, Mohammad Reza Khayyambashi (2009). Architectural design decision: Existing models and tools. Working IEEE/IFIP Conference on Software Architecture (WICSA), 293–296 | [10.1109/wicsa.2009.5290823](https://doi.org/10.1109/wicsa.2009.5290823) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-43 | Rafael Capilla, Francisco Nava, Sandra Rodríguez Pérez, et al. (2006). A web-based tool for managing architectural design decisions. ACM SIGSOFT Software Engineering Notes 31(5), 4 | [10.1145/1163514.1178644](https://doi.org/10.1145/1163514.1178644) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-44 | Meiru Che (2013). An approach to documenting and evolving architectural design decisions. ACM/IEEE International Conference on Software Engineering: Companion Proceedings (ICSE-Companion), 1373–1376 | [10.1109/icse.2013.6606720](https://doi.org/10.1109/icse.2013.6606720) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-45 | Meiru Che (2014). Managing architectural design decision documentation and evolution. Texas ScholarWorks (Texas Digital Library) | https://openalex.org/W1883099681 | abstract only (OpenAlex) | grey (thesis) | 1 | N/A | included |
| SRC-46 | Meiru Che, Dewayne E. Perry (2011). Scenario-Based Architectural Design Decisions Documentation and Evolution. IEEE International Conference and Workshop on the Engineering of Computer-Based Systems (ECBS), 216–225 | [10.1109/ecbs.2011.16](https://doi.org/10.1109/ecbs.2011.16) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-47 | Larix Lee (2009). Tool-based capture and exploration of software architectural design decisions. cIRcle (University of British Columbia) | [10.14288/1.0066995](https://doi.org/10.14288/1.0066995) | abstract only (OpenAlex) | grey (thesis) | 1 | N/A | included |
| SRC-48 | Salvador Trujillo, Maider Azanza, Óscar Díaz, et al. (2007). Exploring Extensibility of Architectural Design Decisions. venue not given, 10 | [10.1109/shark-adi.2007.8](https://doi.org/10.1109/shark-adi.2007.8) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-49 | Antony Tang, Paris Avgeriou, Anton Jansen, et al. (2009). A comparative study of architecture knowledge management tools. Journal of Systems and Software 83(3), 352–370 | [10.1016/j.jss.2009.08.032](https://doi.org/10.1016/j.jss.2009.08.032) | abstract only (research.rug.nl) | academic | N/A | N/A | included |
| SRC-50 | Muhammad Ali Babar, Torgeir Dingsøyr, Patricia Lago, et al. (2009). Software Architecture Knowledge Management: Theory and Practice. Springer eBooks | [10.1007/978-3-642-02374-3](https://doi.org/10.1007/978-3-642-02374-3) | abstract only (Springer page (publisher description)) | grey (book) | 1 | N/A | included |
| SRC-51 | Rik Farenhorst, Patricia Lago, Hans van Vliet (2007). Effective Tool Support for Architectural Knowledge Sharing. Lecture notes in computer science, 123–138 | [10.1007/978-3-540-75132-8_11](https://doi.org/10.1007/978-3-540-75132-8_11) | abstract only (Springer page) | academic | N/A | N/A | included |
| SRC-52 | Hans van Vliet (2008). Software Architecture Knowledge Management. Australasian Software Engineering Conference (ASWEC), 24–31 | [10.1109/aswec.2008.4483186](https://doi.org/10.1109/aswec.2008.4483186) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-53 | Rik Farenhorst, Patricia Lago, HANS VAN VLIET (2007). EAGLE: EFFECTIVE TOOL SUPPORT FOR SHARING ARCHITECTURAL KNOWLEDGE. International Journal of Cooperative Information Systems 16(03n04), 413–437 | [10.1142/s0218843007001706](https://doi.org/10.1142/s0218843007001706) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-54 | Rafael Capilla, Rodi Jolak, Michel R. V. Chaudron, et al. (2020). Design Decisions by Voice: The Next Step of Software Architecture Knowledge Management. Lecture notes in computer science LNCS-12481, 166–177 | [10.1007/978-3-030-64266-2_10](https://doi.org/10.1007/978-3-030-64266-2_10) | abstract only (Springer page) | academic | N/A | N/A | included |
| SRC-55 | Elena Navarro, Carlos E. Cuesta, Dewayne E. Perry, et al. (2013). ANTIPATTERNS FOR ARCHITECTURAL KNOWLEDGE MANAGEMENT. International Journal of Information Technology & Decision Making 12(03), 547–589 | [10.1142/s0219622013500211](https://doi.org/10.1142/s0219622013500211) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-56 | Rudra Dhar, Karthik Vaidhyanathan, Vasudeva Varma (2024). Leveraging Generative AI for Architecture Knowledge Management. IEEE International Conference on Software Architecture Companion (ICSA-C), 163–166 | [10.1109/icsa-c63560.2024.00034](https://doi.org/10.1109/icsa-c63560.2024.00034) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-57 | Peng Liang, Anton Jansen, Paris Avgeriou (2009). Sharing architecture knowledge through models: quality and cost. The Knowledge Engineering Review 24(3), 225–244 | [10.1017/s0269888909990038](https://doi.org/10.1017/s0269888909990038) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-58 | María Luciana Roldán, Silvio Gonnet, Horacio Leone (2018). An Ontology-based Approach for Sharing, Integrating, and Retrieving Architectural Knowledge. Electronic Notes in Theoretical Computer Science 339, 43–62 | [10.1016/j.entcs.2018.06.004](https://doi.org/10.1016/j.entcs.2018.06.004) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-59 | Bojan Orlić, Rudolf H. Mak, Ionut David, et al. (2011). Concepts and diagram elements for architectural knowledge management. European Conference on Software Architecture, 1–10 | [10.1145/2031759.2031763](https://doi.org/10.1145/2031759.2031763) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-60 | Davide Falessi, Rafael Capilla, Giovanni Cantone (2008). A value-based approach for documenting design decisions rationale: a replicated experiment. Sharing and Reusing Architectural Knowledge 1, 63–70 | [10.1145/1370062.1370079](https://doi.org/10.1145/1370062.1370079) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-61 | Qing Gu, Patricia Lago (2008). SOA process decisions: new challenges in architectural knowledge modeling. Sharing and Reusing Architectural Knowledge, 3–10 | [10.1145/1370062.1370065](https://doi.org/10.1145/1370062.1370065) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-62 | Anton Jansen, Jan Bosch (2006). Software Architecture as a Set of Architectural Design Decisions. Working IEEE/IFIP Conference on Software Architecture (WICSA), 109–120 | [10.1109/wicsa.2005.61](https://doi.org/10.1109/wicsa.2005.61) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-63 | Dan Tofan, Matthias Galster, Paris Avgeriou, et al. (2014). Past and future of software architectural decisions – A systematic mapping study. Information and Software Technology 56(8), 850–872 | [10.1016/j.infsof.2014.03.009](https://doi.org/10.1016/j.infsof.2014.03.009) | abstract only (research.rug.nl) | academic | N/A | N/A | included |
| SRC-64 | Dan Tofan (2015). Understanding and Supporting Software Architectural Decisions. venue not given | https://openalex.org/W2505785493 | abstract only (research.rug.nl) | grey (thesis) | 1 | N/A | included |
| SRC-65 | J. Tyree, A. Akerman (2005). Architecture Decisions: Demystifying Architecture. IEEE Software 22(2), 19–27 | [10.1109/ms.2005.27](https://doi.org/10.1109/ms.2005.27) | abstract only (OpenAlex) | undetermined | — | N/A | included |
| SRC-66 | Christian Manteuffel, Dan Tofan, Heiko Koziolek, et al. (2014). Industrial Implementation of a Documentation Framework for Architectural Decisions. Working IEEE/IFIP Conference on Software Architecture (WICSA), 225–234 | [10.1109/wicsa.2014.32](https://doi.org/10.1109/wicsa.2014.32) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-67 | Neil B. Harrison, Paris Avgeriou, Uwe Zdun (2007). Using Patterns to Capture Architectural Decisions. IEEE Software 24(4), 38–45 | [10.1109/ms.2007.124](https://doi.org/10.1109/ms.2007.124) | abstract only (OpenAlex) | undetermined | — | N/A | included |
| SRC-68 | Anton Jansen, Jan Salvador van der Ven, Paris Avgeriou, et al. (2007). Tool Support for Architectural Decisions. Working IEEE/IFIP Conference on Software Architecture (WICSA), 4 | [10.1109/wicsa.2007.47](https://doi.org/10.1109/wicsa.2007.47) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-69 | Christian Manteuffel, S Ioakeimidis (2013). Tool-support for Architecture Decision Documentation. venue not given | https://openalex.org/W3152274365 | abstract only (OpenAlex) | grey (thesis) | 1 | N/A | included |
| SRC-70 | Uwe van Heesch, Paris Avgeriou, Rich Hilliard (2012). Forces on Architecture Decisions - A Viewpoint. Working IEEE/IFIP Conference on Software Architecture (WICSA), 101–110 | [10.1109/wicsa-ecsa.212.18](https://doi.org/10.1109/wicsa-ecsa.212.18) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-71 | Milena Guessi, Flávio Oquendo, Elisa Yumi Nakagawa (2014). An Approach for Capturing and Documenting Architectural Decisions of Reference Architectures. HAL, 162–167 | https://openalex.org/W2404623299 | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-72 | Philippe B. Kruchten, Patricia Lago, Hans van Vliet (2006). Building Up and Reasoning About Architectural Knowledge. Lecture notes in computer science, 43–58 | [10.1007/11921998_8](https://doi.org/10.1007/11921998_8) | abstract only (Springer page) | academic | N/A | N/A | included |
| SRC-73 | Philippe B. Kruchten (2004). An Ontology of Architectural Design Decisions in Software-Intensive Systems. venue not given | https://openalex.org/W16155167 | abstract only (OpenAlex) | grey (venue unconfirmed) | 1 | N/A | included |
| SRC-74 | Juan Carlos Dueñas, Rafael Capilla (2005). The Decision View of Software Architecture. Lecture notes in computer science, 222–230 | [10.1007/11494713_15](https://doi.org/10.1007/11494713_15) | abstract only (Springer page) | academic | N/A | N/A | included |
| SRC-75 | Larix Lee, Philippe B. Kruchten (2008). A Tool to Visualize Architectural Design Decisions. Lecture notes in computer science, 43–54 | [10.1007/978-3-540-87879-7_3](https://doi.org/10.1007/978-3-540-87879-7_3) | abstract only (Springer page) | academic | N/A | N/A | included |
| SRC-76 | Peng Liang, Paris Avgeriou (2009). Tools and Technologies for Architecture Knowledge Management. Springer eBooks, 91–111 | [10.1007/978-3-642-02374-3_6](https://doi.org/10.1007/978-3-642-02374-3_6) | abstract only (research.rug.nl) | grey (book chapter) | 1 | N/A | included |
| SRC-77 | Mojtaba Shahin, Peng Liang, Mohammad Reza Khayyambashi (2010). Improving understandability of architecture design through visualization of architectural design decision. Sharing and Reusing Architectural Knowledge, 88–95 | [10.1145/1833335.1833348](https://doi.org/10.1145/1833335.1833348) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-78 | Rafael Capilla, Anton Jansen, Antony Tang, et al. (2015). 10 years of software architecture knowledge management: Practice and future. Journal of Systems and Software 116, 191–205 | [10.1016/j.jss.2015.08.054](https://doi.org/10.1016/j.jss.2015.08.054) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-79 | Olaf Zimmermann, Lukas Wegmann, Heiko Koziolek, et al. (2015). Architectural Decision Guidance Across Projects - Problem Space Modeling, Decision Backlog Management and Cloud Computing Knowledge. Working IEEE/IFIP Conference on Software Architecture (WICSA), 85–94 | [10.1109/wicsa.2015.29](https://doi.org/10.1109/wicsa.2015.29) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-80 | Ricardo Gacitúa, Javier Pereira, Michael Klafft (2025). Explainability in Software Architectural Decisions: The ADR-E Framework and Empirical Evaluation. IEEE Access 14, 9038–9061 | [10.1109/access.2025.3648573](https://doi.org/10.1109/access.2025.3648573) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-81 | Xueying Li, Peng Liang, Zengyang Li (2020). Automatic Identification of Decisions from the Hibernate Developer Mailing List. International Conference on Evaluation and Assessment in Software Engineering (EASE), 51–60 | [10.1145/3383219.3383225](https://doi.org/10.1145/3383219.3383225) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-82 | Manoj Bhat, Christof Tinnes, Klym Shumaiev, et al. (2019). ADeX: A Tool for Automatic Curation of Design Decision Knowledge for Architectural Decision Recommendations. IEEE International Conference on Software Architecture Companion (ICSA-C), 158–161 | [10.1109/icsa-c.2019.00035](https://doi.org/10.1109/icsa-c.2019.00035) | abstract only (OpenAlex) | academic | N/A | N/A | included |
| SRC-83 | Rik Farenhorst, R. Izaks, Patricia Lago, et al. (2008). A Just-In-Time Architectural Knowledge Sharing Portal. Working IEEE/IFIP Conference on Software Architecture (WICSA), 125–134 | [10.1109/wicsa.2008.20](https://doi.org/10.1109/wicsa.2008.20) | abstract only (OpenAlex) | academic | N/A | N/A | excluded — EC1 (AK sharing portal; abstract does not frame AK as decisions) |
| SRC-84 | Rik Farenhorst, Patricia Lago, Hans van Vliet (2007). Prerequisites for Successful Architectural Knowledge Sharing. Australasian Software Engineering Conference (ASWEC), 27–38 | [10.1109/aswec.2007.39](https://doi.org/10.1109/aswec.2007.39) | abstract only (OpenAlex) | academic | N/A | N/A | excluded — EC1 (incentives for AK sharing; decisions incidental) |
| SRC-85 | Veli-Pekka Eloranta, Kai Koskimies (2012). Aligning architecture knowledge management with Scrum. Joint Working IEEE/IFIP Conference on Software Architecture and European Conference on Software Architecture (WICSA/ECSA), 112–115 | [10.1145/2361999.2362023](https://doi.org/10.1145/2361999.2362023) | abstract only (OpenAlex) | academic | N/A | N/A | excluded — EC1 (architecture work in Scrum; decisions incidental) |
| SRC-86 | Mohamed Soliman, Matthias Galster, Amr Rekaby Salama, et al. (2016). Architectural Knowledge for Technology Decisions in Developer Communities: An Exploratory Study with StackOverflow. Working IEEE/IFIP Conference on Software Architecture (WICSA), 128–133 | [10.1109/wicsa.2016.13](https://doi.org/10.1109/wicsa.2016.13) | abstract only (OpenAlex) | academic | N/A | N/A | excluded — EC1 (technology knowledge mined from Stack Overflow; not decision documentation) |
| SRC-87 | Marzie Samghani Nejad, Shahrouz Moaven, Jafar Habibi, et al. (2015). Toward a collaborative method for knowledge management of software architectural decisions based on trust. International Conference on Fuzzy Systems and Knowledge Discovery (FSKD), 828–834 | [10.1109/fskd.2015.7382050](https://doi.org/10.1109/fskd.2015.7382050) | abstract only (OpenAlex) | academic | N/A | N/A | excluded — EC1 (trust-based multi-stakeholder decision making) |
| SRC-88 | Viktor Clerc (2008). Towards architectural knowledge management practices for global software development. Sharing and Reusing Architectural Knowledge, 23–28 | [10.1145/1370062.1370068](https://doi.org/10.1145/1370062.1370068) | abstract only (OpenAlex) | academic | N/A | N/A | excluded — EC1 (AKM practices for global development; decisions not mentioned) |
| SRC-89 | Minh Tu Ton That (2014). Preserving Architectural Decisions through Architectural Patterns. theses.fr (ABES) | [10.70675/13616a46z9646z4103zb498z80833c02e13f](https://doi.org/10.70675/13616a46z9646z4103zb498z80833c02e13f) | abstract only (OpenAlex) | grey (thesis) | 1 | N/A | excluded — IC1 not met (opened abstract in French; thesis language not confirmed) |
| SRC-90 | Peng Liang, Anton Jansen, Paris Avgeriou (2009). Knowledge Architect: A Tool Suite for Managing Software Architecture Knowledge. University of Groningen research database (University of Groningen / Centre for Information Technology) | https://openalex.org/W1536231464 | abstract only (OpenAlex) | grey (report) | 1 | N/A | excluded — EC1 (AK tool suite; decisions not mentioned in abstract) |
| SRC-91 | Uwe Zdun, Rafael Capilla, Huy Tran, et al. (2013). Sustainable Architectural Design Decisions. IEEE Software 30(6), 46–53 | [10.1109/ms.2013.97](https://doi.org/10.1109/ms.2013.97) | abstract only (OpenAlex) | undetermined | — | N/A | excluded — EC1 (sustainability criteria for decisions; documentation not mentioned) |

### R.10 E.4 — classification records, additional block (SRC-30–SRC-82)

Classified from the abstract only. Same facet rules as the original E.4. Borderline calls are flagged. Rules applied here:
- Evaluation research: a new method applied in an industrial setting, as with SRC-08.
- Philosophical paper: comparisons, secondary studies and edited volumes, because A5b Table 3 has no category for them (finding R2).

| SRC-NN | Research-type facet | Topic facet | Keywords (from abstract) (record ID) |
|---|---|---|---|
| SRC-30 | opinion paper | T5 Practice & guidance | ADR cultural impact; developers as architectural thinkers; four behaviours (L6#1) |
| SRC-31 | evaluation research | T5 Practice & guidance | action research; ADR introduction in a company; 3 months; challenges, lessons (L6#3) |
| SRC-32 | evaluation research | T5 Practice & guidance | MSR study; ADR adoption on GitHub; Nygard template dominant (L6#4) |
| SRC-33 | validation research | T4 AI/LLM-assisted | LLM retrospective ADRs; jQAssistant rules; evaluated on RCE (L6#5) |
| SRC-34 | validation research | T4 AI/LLM-assisted | knowledge graph of ADRs; Wikidata; 4,000 GitHub ADRs; AI-based analysis (L6#9) |
| SRC-35 | evaluation research | T5 Practice & guidance | 921 repos, 5,800 ADRs; small correlations with quality/productivity; 63% opened as accepted (L6#15) |
| SRC-36 | solution proposal | T3 Tools & visualisation | capture method as memory aid; tool; validation proposed, not done (L7#1) |
| SRC-37 | solution proposal | T3 Tools & visualisation | ADDRA; recovery after the fact; architectural deltas. *Borderline: non-AI recovery placed in T3* (L7#2) |
| SRC-38 | solution proposal | T3 Tools & visualisation | three capture approaches; customisable tools; preliminary industry feedback (L7#3) |
| SRC-39 | validation research | T3 Tools & visualisation | RecovAr; decisions from issues and commits; Hadoop, Struts; P 77% R 75%. *Borderline: non-AI recovery placed in T3* (L7#4) |
| SRC-40 | solution proposal | T2 Decision models & frameworks | evolution of design decisions; notation (L7#5) |
| SRC-41 | validation research | T2 Decision models & frameworks | conceptual model of ADDs; Archium; ADDRA; case study (L7#6) |
| SRC-42 | philosophical paper | T2 Decision models & frameworks | comparison of ADD models and tools; criteria. *Borderline: comparison of existing work; no secondary-study category* (L7#7) |
| SRC-43 | solution proposal | T3 Tools & visualisation | web-based tool; record and manage decisions (L7#8) |
| SRC-44 | validation research | T2 Decision models & frameworks | Triple View Model; SceMethod; UML metamodel; case study. Same work as L7#10, L7#11 (L7#9) |
| SRC-45 | solution proposal | T2 Decision models & frameworks | TVM methodology; ADD evolution; global software development. Same work as L7#9, L7#11 (L7#10) |
| SRC-46 | evaluation research | T2 Decision models & frameworks | TVM; SceMethod; industrial case study. *Borderline: new method applied in industry (as SRC-08)*. Same work as L7#9, L7#10 (L7#11) |
| SRC-47 | validation research | T3 Tools & visualisation | ADDEX tool; decision capture and visualisation; industry decision sets and feedback (L7#12) |
| SRC-48 | solution proposal | T2 Decision models & frameworks | extensibility; product-line synthesis architecture; decision reuse (L7#14) |
| SRC-49 | philosophical paper | T3 Tools & visualisation | comparison of five AKM tools; 10 criteria; research agenda. *Borderline: comparison; no secondary-study category* (L8#1) |
| SRC-50 | philosophical paper | T2 Decision models & frameworks | edited book; AKM theory and practice; strategies; tools. *Borderline: edited volume; Wieringa fit poor*. Contains SB#26 (L8#2) |
| SRC-51 | solution proposal | T3 Tools & visualisation | AK sharing tool properties; platform design. Same work as L8#7 (L8#4) |
| SRC-52 | opinion paper | T5 Practice & guidance | AK = decisions and rationale; capture difficulty; challenges. *Borderline: overview, possibly a tutorial* (L8#6) |
| SRC-53 | solution proposal | T3 Tools & visualisation | EAGLE AK sharing portal; desired tool properties. Same work as L8#4 (L8#7) |
| SRC-54 | solution proposal | T3 Tools & visualisation | capture ADDs by voice; OctoUML; link to UML (L8#8) |
| SRC-55 | validation research | T2 Decision models & frameworks | decision networks; antipatterns; ATRIUM; three projects (L8#9) |
| SRC-56 | validation research | T4 AI/LLM-assisted | generative AI for AKM; ADR generation; exploratory study (L8#10) |
| SRC-57 | validation research | T2 Decision models & frameworks | AK domain models; mapping; cost and quality prediction model (L8#12) |
| SRC-58 | solution proposal | T3 Tools & visualisation | ontology; ISO/IEC/IEEE 42010; retrieve past decisions; proof of concept (L8#13) |
| SRC-59 | solution proposal | T2 Decision models & frameworks | architectural reasoning diagrams; metamodel; decision dependencies (L8#14) |
| SRC-60 | validation research | T1 Templates & formats | value-based rationale documentation; information categories; replicated experiment (L13#4) |
| SRC-61 | philosophical paper | T2 Decision models & frameworks | SOA process decisions vs core AK model; model extension needed. *Borderline: conceptual analysis* (L14#1) |
| SRC-62 | philosophical paper | T2 Decision models & frameworks | architecture as a set of design decisions; knowledge vaporisation (known item K3) (L19#1) |
| SRC-63 | philosophical paper | T2 Decision models & frameworks | systematic mapping study; 144 papers 2002–2012; documentation dominates. *Borderline: secondary study; no category* (L19#4) |
| SRC-64 | solution proposal | T2 Decision models & frameworks | thesis; vaporisation; approaches and tools for individual and group decisions (L19#11) |
| SRC-65 | opinion paper | T5 Practice & guidance | explicitly documenting major decisions; transparency (known item K4). *Abstract does not mention the template the paper is known for* (L21#2) |
| SRC-66 | evaluation research | T3 Tools & visualisation | ABB; Enterprise Architect add-in; viewpoint framework; exploratory case study. Same work as L21#8 (L21#3) |
| SRC-67 | solution proposal | T2 Decision models & frameworks | architecture patterns help record decisions; rationale; consequences (L21#4) |
| SRC-68 | solution proposal | T3 Tools & visualisation | semi-automatic decision documentation; binding decisions, models, code (L21#6) |
| SRC-69 | evaluation research | T3 Tools & visualisation | Enterprise Architect extension; industrial case study. Same work as L21#3 (L21#8) |
| SRC-70 | validation research | T2 Decision models & frameworks | decision forces viewpoint; ISO/IEC/IEEE 42010; three student case studies (L21#9) |
| SRC-71 | solution proposal | T2 Decision models & frameworks | decisions of reference architectures; systematic approach; illustrative case (L21#14) |
| SRC-72 | solution proposal | T2 Decision models & frameworks | AK base use-case model; ontology; small case study (SB#11) |
| SRC-73 | philosophical paper | T2 Decision models & frameworks | ontology of ADDs; attributes; relationships (SB#14) |
| SRC-74 | solution proposal | T2 Decision models & frameworks | decision view; elements and notation to record decisions (position paper) (SB#24) |
| SRC-75 | solution proposal | T3 Tools & visualisation | decision visualisation tool; structure, chronology, impact views (SB#25) |
| SRC-76 | philosophical paper | T3 Tools & visualisation | requirements for AKM tools from communication theory. Chapter of L8#2 (SB#26) |
| SRC-77 | solution proposal | T3 Tools & visualisation | visualisation of ADDs; Compendium; survey of tools (SB#27) |
| SRC-78 | opinion paper | T3 Tools & visualisation | informal retrospective; 10 years AKM tools; research agenda. *Borderline T2/T3* (SB#30) |
| SRC-79 | validation research | T3 Tools & visualisation | ADMentor; problem-space modelling; decision backlog; 85 cloud decisions; user feedback (SB#44) |
| SRC-80 | evaluation research | T1 Templates & formats | ADR-E extended template; two industrial case studies; MTTR −30%. *Borderline: as SRC-08* (SB#53) |
| SRC-81 | validation research | T4 AI/LLM-assisted | ML decision identification; Hibernate mailing list; SVM (SB#80) |
| SRC-82 | solution proposal | T4 AI/LLM-assisted | ADeX; recover decisions from natural-language text; industrial tool; recommendations (SB#82) |

Count check: 53 rows + 26 original E.4 rows = 79 = PRISMA reports of included studies (79).

### R.11 Re-score mode findings

| # | Mode section | Problem | What I did | Suggested fix |
|---|---|---|---|---|
| R1 | §3.3 Screen 2 — Classification (mapping) | D34 says an abstract is acceptable "when it yields sufficient keywords". It does not say which box takes a record whose abstract opens but is too poor, when full text is inaccessible | SB#16 and L21#12 left in box F with reason "abstract insufficient; full text inaccessible" | State: an opened abstract that is too poor to screen or classify, with no full text, goes in box F with that reason |
| R2 | 6M.2 research-type facet | Wieringa categories (A5b Table 3) have no place for secondary studies, tool comparisons or edited books | Forced five sources into philosophical paper (SRC-42, 49, 50, 63, 76); flagged | Allow a "secondary / review" value outside the six, or a rule mapping these to one category |
| R3 | §3.3 D34 | Abstract-only classification can mislabel. K4 (SRC-65, Tyree & Akerman) is known for proposing a decision template (T1), but its abstract only supports opinion × T5 | Classified from the abstract as written; flagged in E.4 | Mark abstract-only classifications as provisional; second classifier or full-text check for known items |
| R4 | §3.4 PRISMA, 6M.4 | Abstract-only intake brings in several reports of one study (conference, journal, thesis). PRISMA separates studies from reports; the cross-tab rule counts "sources" | Studies 74, reports 79; cross-tab counts reports | State that the cross-tab counts reports (SRC-NN) and the PRISMA box gives both |
| R5 | §3.3 magazine-column rule | Feature article vs column cannot be told from an abstract (SRC-30, 65, 67) | Type "undetermined" | For abstract-only records, check the venue's department listing or record "undetermined" |
| R6 | E.1 conventions | The same host gave a bot challenge at L31 and content at L40 | Logged both | Note in §7 that "not retrieved" can depend on timing; retry once before closing box F |

### R.12 Unfinished or not done

1. The undetermined Type for SRC-30/65/67 was not resolved.
2. No second classifier. All 53 new classifications are a single reviewer's judgement from abstracts.
3. The original §3, §6M, §7, §8, Handoff and Output Schema still state the 26-source result. This section supersedes their counts; they were not rewritten.

---

## Mode test findings (mapping)

| # | Mode section / line | Problem | What I did | Suggested fix |
|---|---|---|---|---|
| F1 | §3.3 Screen 2 (l. 344–352) + OVR-26 vs 6M.2 (l. 696–701) | Mapping classifies from abstracts (A5b §2.4), but the mode requires opened full text for every SRC. Under OA-only access 70% of sought reports were not retrieved. The map skews to arXiv/LLM work; two of five gaps may be artefacts | Applied OVR-26 as written; flagged G1 and G4 as possible artefacts; §7 item 1 | For `mapping`, allow classification on an opened abstract (record "abstract only" in Appendix B), or require a sensitivity line: titles of not-retrieved records per topic |
| F2 | Anchor 2 Sources, `mapping` (l. 208–210) | Lists databases and snowballing only. Silent on grey literature, though broad inclusion (l. 230) implies it | Included two grey channels (AD-06) | State "grey literature optional for mapping; classify by type per §3.3" |
| F3 | Anchor 2 D26 (l. 170–177) | Time-boxed limitations are defined for `mlr` only. Mapping also snowballs, so the stop rule is equally unmeetable | Declared D26-style limitations | Generalise D26 to every method that snowballs |
| F4 | Known-item check (l. 246–255) | Wording is "instruments", which mapping does not have. "Found in any retrieved source" is ambiguous: returned by search, or full text retrieved? K3, K4 were returned but not retrieved | Treated "returned by a search" as found; noted K3/K4 absent from the map (§7 item 7) | Say "items (sources or instruments)"; define found = returned by an identification search |
| F5 | Search log conventions (l. 299) | `probe` is pre-protocol only. No purpose value for a post-protocol known-item lookup that adds no records | Logged L22 as `probe` with a note | Add purpose `verification` (excluded from PRISMA) or allow post-protocol probes |
| F6 | §3.2 Dedup (l. 313) | "Keep the most accessible copy" — but when the accessible copy (L20#4, web) duplicates a database record (L21#1), which PRISMA column holds it is undefined | Counted L20#4 as an other-methods duplicate; used it as retrieval host for L21#1 | State: the record stays in its first column; the other copy becomes a retrieval host |
| F7 | 6M.1 (l. 689–691) vs 6M.4 | A5b names "identifying publication fora" as a map aim, but no venue or publication-type facet or table is required | Reported academic/grey split at Included only | Add an optional venue/type facet, or drop "publication fora" from 6M.1 |
| F8 | 6M.2 research-type facet (l. 705–708) | Wieringa categories fit grey pages poorly (template catalogues, FAQs, repos) | Forced into solution proposal / opinion; flagged borderline in E.4 | Add a default rule for grey: guidance pages = opinion; template/tool pages = solution proposal |
| F9 | 6M.3 (l. 722) vs E.4 header (l. 1123) | "One topic category" vs column "Topic facet(s)" | Used one value per source | Rename E.4 column to "Topic facet" |
| F10 | Appendix E intro (l. 1082–1083) | "Applies to methods that use OVR-22 (mlr, slr, rapid)" contradicts OVR-16 check and E.4 mapping text | Included E for mapping | "Applies to all methods; E.3 n/a for mapping" |
| F11 | §8 template (l. 1004) | "Recommendation citing INS-NN" — mapping has no INS | Cited gap IDs G1–G5 | Add mapping variant: "one follow-up review per gap" |
| F12 | Anchor 1 (l. 120–124, 141) | PICOC demands a named Comparison; a map has none. Drill-in would block | Recorded "none — mapping" (AD-04) | Note: for `mapping`, Comparison may be "none" |
| F13 | §3.3 academic/grey (l. 321–322) | No rule for magazine columns or workshop papers (peer review unclear) | Column = grey t1; CEUR workshop = academic (AD-10) | Add: magazine departments/columns = grey t1; workshop papers = academic unless stated otherwise |
| F14 | Output Schema #4 OVR-12 | Page estimate by word count is approximate when the body is mostly tables | Counted table text as words | State the counting rule for tables |
| W1 | 6M.4 / OVR-24 | Worked: frequency table + cross-tab + explicit sum check gave a clean, checkable map | — | — |
| W2 | Opening, Handoff (l. 98–101, 1030) | Worked: canonical terms found by grep; mapping "Verdict summary" format was usable | — | — |
| W3 | §3.3 preprint rule (l. 321–322) | Worked: forced checking of peer-reviewed versions; split arXiv items cleanly into academic (DOI found) and grey t1 | — | — |
| W4 | 6M.6 + D14 | Worked: gaps translate directly into scoped follow-up questions | — | — |
| W5 | Known-item check widening (l. 253–255) | Worked: first pass missed K1, K3, K4; widened strings found all three | — | — |

**Status after Step 7 (commit f579942):**

| # | Status | Note |
|---|---|---|
| F1 | fixed in step 7 (f579942) — D34 | **Resolved in practice** (re-score above): box F fell from 68 to 6 (70% → 6%), and included sources rose from 26 to 79. Two residual issues, R1 and R3 |
| F2 | fixed in step 7 (f579942) — D35 | Mapping sources allow grey literature, any tier |
| F3 | fixed in step 7 (f579942) — D35 | D26 time-box limitations now cover every method that snowballs |
| F4 | fixed in step 7 (f579942) — D35 | "items (sources or instruments)"; found = returned by an identification search |
| F5 | fixed in step 7 (f579942) | `verification` purpose added to search-log conventions |
| F6 | fixed in step 7 (f579942) | §3.2 item 5, cross-column duplicates; the other copy may be a retrieval host |
| F7 | deferred | 6M.1 still names "publication fora" and requires no venue facet. R5 (undetermined type) adds weight |
| F8 | deferred | No default rule for grey pages. Related: R2 (secondary studies and edited books) |
| F9 | fixed in step 7 (f579942) — D35 | E.4 header "Topic facet" |
| F10 | fixed in step 7 (f579942) — D35 | Appendix E applies to all methods; E.3 "None — not applicable" |
| F11 | fixed in step 7 (f579942) — D35 | §8 template has a `mapping` variant: one follow-up per gap |
| F12 | fixed in step 7 (f579942) — D35 | Comparison may be "none — a mapping study" |
| F13 | fixed in step 7 (f579942) — D35 | Magazine columns grey t1; workshop papers academic if peer-reviewed |
| F14 | deferred | No counting rule for tables in the OVR-12 page estimate (config unchanged) |
