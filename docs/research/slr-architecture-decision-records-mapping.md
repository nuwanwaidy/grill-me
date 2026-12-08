# Systematic Literature Review: Architecture Decision Records and Architecture Decision Documentation

> **Status:** Demonstration for TODO "Step 6 — Mapping slice + demonstration". Test of the `mapping` path of `modes/investigations/systematic-literature-review.md` at HEAD `e809d01`. No live author: a Claude author proxy took every author decision (listed after the review). Mode-test results follow at the end.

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
