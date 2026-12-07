# Literature Survey — Reviewer Checklists for Engineering-Readiness of Initiatives, PRDs, Epics and Milestones

> **Provenance:** Copied from `Claude outputs/SURVEY-reviewer-checklists.md` (untracked) on 2026-12-07, branch `feat/investigations-literature-survey`. Original date 2026-10-09, version v1. Status: input to the systematic-literature-review mode; references not yet verified — see `docs/research/verified-references.md` (TODO step 2).

| Field | Value |
|---|---|
| Purpose | Establish what the software industry uses to judge whether an upstream document is adequate for a tech lead to commit engineering |
| Version | v1 |
| Date | 2026-10-09 |
| Scope | Requirements standards, agile readiness gates, narrative decision instruments, architecture evaluation methods, operational readiness checklists |
| Consumers | grill-me-engdocs Review mode design; ARB trigger design; SRS authoring standard |

**Corrections (2026-12-07):** Applied following verification of references (see `docs/research/verified-references.md`).
- §1.1 item 2: hve-core gate corrected — worst-of runs over statuses (RISK/CAUTION/COVERED; scores 2 and 3 both map to COVERED); blocking when score < 2 on a blocking characteristic.
- §1.2 item 3: SAFe LBC MVP quote was inaccurate; replaced with actual source wording; source is third-party (Agility at Scale, byline Morné Wiggins), not official Scaled Agile Inc.
- §1.4 header: ATAM report number CMU/SEI-2000-TR-004 added.
- §1.4 item 3: "risk theme" flagged — term not found in CMU/SEI-2000-TR-004.
- §1.4 item 4: "risk themes" removed — not verified in primary source.
- §1.5: SRE Appendix E category headings corrected per sre.google.
- §7 note: SEI primary (CMU/SEI-2000-TR-004) is fetchable; robots-disallowed claim removed.
- §7 references 6, 9, 11: bibliographic details corrected (third-party attribution; author and date; report number).

---

## 0. Method and framing

1. Twelve instruments were surveyed across five families. Each was read for three things:
   1.1. What it tests.
   1.2. What it cannot tell you.
   1.3. Whether it produces a *decision* or only a *quality score*.
2. The survey is framed around one question: **what does a tech lead need before committing effort?** That is narrower than "is this document good."
3. Central finding is stated up front in §2 because it reframes everything else.

---

## 1. The five families

| Family | Representative instruments | Tests | Blind to |
|---|---|---|---|
| A. Requirements quality | Wiegers checklist; ISO/IEC/IEEE 29148 | Whether each statement is well-formed | Whether the set is *sufficient* to build from |
| B. Readiness gates | INVEST; Definition of Ready; SAFe Lean Business Case | Whether an item may enter a sprint or a portfolio stage | Architecture consequence |
| C. Narrative decision instruments | Amazon PR/FAQ; Shape Up pitch; Google design doc; ADR | Whether the reasoning survives scrutiny | Structural completeness |
| D. Architecture evaluation | ATAM; TOGAF Architecture Compliance Review | Whether the architecture meets quality-attribute goals and enterprise standards | Business case |
| E. Operational readiness | Google SRE Launch Coordination Checklist | Whether it can be run in production | Whether it should be built |

---

### 1.1 Family A — Requirements-quality instruments

**Wiegers, *Checklist for Requirements Specification Reviews* (2001).** 24 questions in five categories.

| Category | Count | Representative question |
|---|---|---|
| Organization & completeness | 8 | "Do the requirements provide an adequate basis for design?" |
| Correctness | 8 | "Is each requirement verifiable by testing, demonstration, review, or analysis?" |
| Quality attributes | 3 | "Are other pertinent quality attribute goals explicitly documented and quantified, with the acceptable tradeoffs specified?" |
| Traceability | 2 | "Is each software functional requirement traceable to a higher-level requirement?" |
| Special issues | 3 | "Are all requirements actually requirements, not design or implementation solutions?" |

1. The single most transferable question in the whole survey is *"Do the requirements provide an adequate basis for design?"* It is the only item in any surveyed instrument that asks the adequacy question directly.
2. Wiegers separates characteristics of a **statement** (correct, feasible, necessary, prioritized, unambiguous, verifiable) from characteristics of a **specification** (complete, consistent, modifiable, traceable). The distinction matters: a document can be built entirely of good statements and still be an inadequate specification.
3. "Are all requirements actually requirements, not design or implementation solutions?" is the formal statement of the objection raised in internal evaluation — engineering detail leaking upward into a business document.

**ISO/IEC/IEEE 29148:2018.** Nine quality characteristics per requirement: necessary, appropriate, unambiguous, complete, singular, feasible, verifiable, correct, conforming.

1. The standard itself does not define a gate. Implementations supply one.
2. Microsoft's `hve-core` operationalisation is instructive: each characteristic is scored 0–3 (absent / implied / explicit / traceable), a requirement's row-level status is the worst status (RISK/CAUTION/COVERED) across its nine characteristic statuses, where scores 2 and 3 both map to COVERED. A score below 2 on any of four blocking characteristics — necessary, unambiguous, singular, verifiable — blocks the gate. The other five are reported as findings but do not stop the gate.
3. That design — graded scoring, worst-of over statuses, a small blocking subset — is directly reusable and is the model recommended in §6, R4.

---

### 1.2 Family B — Readiness gates

**INVEST (Bill Wake, 2003).** Independent · Negotiable · Valuable · Estimable · Small · Testable.

1. **Estimable** is the only widely-adopted criterion that tests adequacy from the implementer's side. Wake's definition is explicitly relational: a story is estimable when *the team* can size it well enough for the customer to rank and schedule it. Understanding, size, and team experience all count.
2. Wake pairs INVEST with **SMART** for tasks: specific, measurable, achievable, relevant, time-boxed. Note this is *not* the management SMART; "T" is time-boxed, not time-bound, and the measurability test is "can we mark it as done?"

**Definition of Ready.** A team-local entry gate, agreed by the team, applied before an item enters a sprint.

1. There is no canonical DoR. It is a pattern, not a standard, and the surveyed sources agree only on its shape: a short, explicit, team-owned list.
2. The common failure mode reported across sources is a DoR that hardens into a bureaucratic gate and starves the backlog. Keep it short.

**SAFe Lean Business Case and Epic Hypothesis Statement.**

1. Contents: epic hypothesis statement, business outcomes hypothesis, leading indicators, non-functional requirements, MVP, in/out-of-scope boundaries, background analysis, epic owner's recommendation. Target length one page.
2. The hypothesis is framed as a **testable prediction, not a fixed requirement**. Its go/no-go is a portfolio Kanban gate with four outcomes: approve, return for more analysis, reject, or (post-approval) continue/pivot/cancel on leading-indicator trends.
3. MVP: source states "The MVP is the minimum scope to validate the hypothesis: not a scaled-down version of the full solution." [Source is agility-at-scale.com (byline Morné Wiggins), a third-party site; not official Scaled Agile Inc. — framework.scaledagile.com is login-walled.]
4. Of everything surveyed, the Lean Business Case is the closest structural match to a typical platform initiative.

---

### 1.3 Family C — Narrative decision instruments

**Amazon PR/FAQ.** Press release written as if launched, followed by external and internal FAQs.

1. The internal FAQ is the reviewer's instrument. It must answer: what customers use today and who competes; why this is better, cheaper or faster; total addressable market and willingness to pay; whether customers can actually use it and how edge cases behave; the hard business, engineering, legal and operational problems and any **new capabilities needed**; third-party dependencies and regulatory issues; unit economics, upfront investment and time to profitability; key assumptions; and **the top three reasons the product could fail**.
2. The review mechanic is as significant as the document: 15–20 minutes of silent reading, then ~40 minutes of questions. The stated goal is truth-seeking, not a yes/no.
3. "The top three reasons this could fail" is the highest-yield single question in the survey — cheap to ask, hard to answer vaguely, and it surfaces exactly the assumptions a tech lead must price.

**Shape Up pitch (Ryan Singer, Basecamp, 2019).** Five ingredients.

| Ingredient | Prevents |
|---|---|
| Problem | Solutions with no basis for judging them |
| Appetite — time the team is willing to spend | Endless debate over expensive solutions |
| Solution — core elements, deliberately under-specified | Pitches that are only problems: "a problem without a solution is unshaped work" |
| Rabbit holes — details that could derail the cycle | Getting stuck on unknown or complex parts mid-build |
| No-gos — functionality deliberately excluded | Scope creep past the time limit |

1. **Appetite inverts the estimate.** Time is an input constraint, not an output. This is the only surveyed instrument that does so, and it is the cleanest answer to "how do I plan effort from an underspecified document."
2. **Rabbit holes are a pre-declared spike list.** A pitch that names them has already done the tech lead's uncertainty triage.
3. **No-gos** have no equivalent in any requirements standard and no equivalent in grill-me-engdocs. See §6, R1.

**Google design doc.** Context and scope · goals and non-goals · the design · alternatives considered · cross-cutting concerns.

1. **Alternatives considered** is called one of the most important sections. It is where the trade-off reasoning lives.
2. **Non-goals** are defined precisely: things that could reasonably be goals but are deliberately excluded. Not negated goals. "ACID compliance" is a non-goal; "the system shouldn't crash" is not.
3. There is an explicit **do-you-need-one test**. A design doc is warranted if three or more hold: the right design is unclear and upfront time would give certainty; senior engineers who cannot review every change should be involved; the design is ambiguous or contentious; the team tends to overlook cross-cutting concerns; legacy systems need high-level documentation.
4. Equally explicit negative signals: the doc is really an implementation manual stating an approach without trade-offs, or the solution is so obvious that no real trade-offs exist.
5. Length guidance: 10–20 pages for large projects, 1–3 for a mini design doc. Compare to the skill's page-budget rule (OVR-10).

**Architecture Decision Record (Michael Nygard, 2011).** Title · context · decision · status · consequences.

1. Context states the forces neutrally as facts, including where they conflict. Decision is written in active voice beginning "We will." Consequences cover positive, negative and neutral.
2. Rationale: without recorded motivation a newcomer can only blindly accept a decision (keeping an outdated choice) or blindly reverse it (damaging something valuable).
3. Status transitions — proposed, accepted, deprecated, superseded — make a decision auditable over time. No grill-me-engdocs artefact currently has this.

---

### 1.4 Family D — Architecture evaluation

**ATAM (Kazman, Klein, Clements; SEI, 2000; CMU/SEI-2000-TR-004).** Nine steps across two sessions.

1. Steps: present the method; present business drivers; present the architecture; identify architectural approaches; generate the quality-attribute **utility tree**; analyse approaches; brainstorm and prioritise scenarios with stakeholders; re-analyse against the top-ranked scenarios; present results.
2. The utility tree puts a quality-attribute requirement at the root, refinements beneath, and **scenarios at the leaves — each described by stimulus, expected response, and a measurement.** This is the same stimulus/response construct the SRS uses in §3.N (`SEQ-[ID]-NN`). The lineage is worth making explicit in the SRS standard.
3. Vocabulary worth importing wholesale:
   - **Sensitivity point** — an architecture feature that strongly affects how well a quality attribute is met.
   - **Tradeoff point** — a decision that compromises between conflicting quality-attribute responses.
   - **Risk / non-risk** — a decision that may be problematic / a decision that is sound.
   - **Risk theme** — a group of related risks, tied back to a business driver. [Not found in CMU/SEI-2000-TR-004 primary; check a secondary source before use.]
4. ATAM's output is not a pass/fail. It is risks, non-risks, sensitivity points, and tradeoff points mapped to business drivers. An ARB outcome structured this way is far more actionable than an escalate/don't-escalate flag.

**TOGAF Architecture Compliance Review.** A 12-step governance process with tailorable checklists.

1. Step 5 is **"tailor the checklists to the business requirements"** — the checklist is explicitly not fixed. The ARB v0.9 two-step capability picker (categories, then top-3 effort-bearing capabilities) is a tailoring mechanism of exactly this kind.
2. Checklist categories: hardware and OS; software services and middleware; applications; information management; security; system management; system engineering and overall architecture; methods and tools.
3. Representative questions, by category:
   - Software services — "Are components loosely or tightly coupled?" "Does the system use a messaging backbone or many point-to-point links?"
   - Information management — "Who owns the data?" "What data quality requirements apply?"
   - Security — "How are users identified and authenticated?" "How are audit logs protected?"
   - System engineering — "Which systems must integrate?" "What are the uptime requirements?"
4. Review timing is explicit: the ideal point is when requirements and the enterprise architecture are reasonably firm, there is enough project architecture to review, and it is early enough to fix major problems. That is a three-part precondition, not a date.
5. Compliance is defined behaviourally — an implementation is "in accordance with" the architecture when it supports the stated strategy and direction, adheres to stated standards, provides the stated functionality, and adheres to stated principles such as openness and reuse.

---

### 1.5 Family E — Operational readiness

**Google SRE Launch Coordination Checklist.** Categories: Architecture · Machines and datacenters · Volume estimates, capacity, and performance · System reliability and failover · Monitoring and server management · Security · Automation and manual tasks · Growth issues · External dependencies · Schedule and rollout planning.

1. Representative items — "How do you detect when a backend dies, and what happens then?"; "Estimate traffic and bandwidth including the launch spike, six months out"; "What happens if a machine dies, a rack fails, a cluster goes offline?"; "How do you degrade gracefully and avoid overrunning third-party services?"
2. This family applies *downstream* of the documents in scope here. It is included because the dependency and failure-mode questions are asked far earlier than launch in most organisations, and because it is the clearest statement of what "delivery readiness" means concretely.

---

## 2. Central finding

1. **Almost no surveyed instrument tests the thing a tech lead actually needs.** Families A, C and D test document quality, reasoning quality and architecture quality. None asks whether the information present is *sufficient to commit effort*.
2. Three exceptions, and they are the ones to build on:
   - Wiegers' *"Do the requirements provide an adequate basis for design?"*
   - INVEST's **Estimable**, defined relative to the implementing team.
   - Google's **do-you-need-a-design-doc test**, which is a decision procedure rather than a quality score.
3. The practical consequence: a document can pass every quality check in Family A and still leave a tech lead unable to plan. Conversely a Shape Up pitch fails most of Family A outright and is routinely sufficient to start a six-week build.
4. **Adequacy is therefore relative to the decision being made, not to the document type.** This is the organising principle for §3.

---

## 3. The four decisions, and the minimum evidence each needs

| # | Decision | Minimum evidence | Instrument that supplies it | If absent |
|---|---|---|---|---|
| D1 | Is this real and bounded — build or not? | Problem stated from the customer's side; measurable outcome with baseline and target; explicit out-of-scope | PR/FAQ internal FAQ; SAFe LBC; Shape Up no-gos | Return to author. Not an engineering question |
| D2 | Can I estimate, or must I investigate first? | Named architecture components; known-vs-new judgement per component; named unknowns | INVEST *Estimable*; Shape Up rabbit holes; Wiegers "adequate basis for design" | Raise a spike. Do not estimate |
| D3 | How does this decompose? | Feature boundaries; stimulus/response behaviour; dependency order | SRS §3.N; ATAM utility tree scenarios | Author the SRS first |
| D4 | Does this need escalation? | Capabilities where effort lands; trust-contract impact; cross-category spread; quality-attribute tradeoffs | ARB triggers; TOGAF ACR; ATAM sensitivity and tradeoff points | Escalate by default — unknown blast radius is itself a trigger |

1. D2 is the pivot. Everything upstream exists to make D2 answerable; everything downstream assumes it has been answered.
2. D4 failing open — escalate when the blast radius is unknown — is the opposite of the current ARB design, which can only fire on positive selections. Worth a decision; see §6, R6.

---

## 4. By document type

| Document | Primary question | Best-fit instruments | Tech-lead exit criterion |
|---|---|---|---|
| Initiative | Is the business case real and bounded? | SAFe Lean Business Case; PR/FAQ internal FAQ | Named outcome with baseline and target; explicit out-of-scope; top three failure reasons |
| PRD | Is the solution shaped enough to judge? | Shape Up pitch; Google design doc goals/non-goals | Non-goals stated; rabbit holes named; alternatives considered |
| Epic | Does it decompose into orderable work? | INVEST; Definition of Ready | Each child estimable or explicitly routed to a spike |
| Milestone | Is the set coherent and schedulable? | Portfolio Kanban gate; leading indicators | Dependency order resolved; no child in "not estimable" |
| SRS / Feature | Is behaviour specified well enough to build and test? | Wiegers checklist; ISO 29148; ATAM utility tree | Every requirement verifiable and uniquely identified; stimulus/response complete |

1. The surveyed literature is thinnest at **Milestone**. SAFe's portfolio Kanban is the only instrument that addresses a *set* of items rather than one item. Most organisations treat milestone review as scheduling, not adequacy.
2. Initiative and PRD are often conflated in practice. The surveyed instruments separate them cleanly by question: *is it worth doing* versus *is it shaped enough to judge*.

---

## 5. Gap analysis — grill-me-engdocs against the survey

### 5.1 Covered, and at or above industry practice

| Concept | Where | Note |
|---|---|---|
| Canonical terminology binding | OVR-01, OVR-02, OVR-03 | Stricter than anything surveyed. Nearest analogue is TOGAF ACR's enterprise-standards check, which is advisory |
| Approval-gated publication | PVR-08 | No surveyed instrument separates "passes review" from "may be published". Genuine local advance |
| Stimulus/response with stable IDs | SRS §3.N, `SEQ-[ID]-NN` | Same construct as the ATAM utility-tree leaf. Lineage should be cited in the SRS standard |
| Capability-scoped escalation | ARB-02/03 (v0.9) | Matches TOGAF ACR step 5 tailoring. Effort-based selection is sharper than TOGAF's category walk |
| Three-anchor comprehension structure | C-Anchors 1–3 | Maps cleanly to D1, D2+D4, D3. The split is sound |

### 5.2 Gaps

| # | Gap | Evidence from the survey | Evidence from internal evaluation |
|---|---|---|---|
| G1 | **No non-goals / out-of-scope requirement** | Google design doc treats non-goals as co-equal with goals; Shape Up no-gos are one of five ingredients | Scope was undefined in internal evaluation; a non-goals section would have forced it |
| G2 | **No estimability verdict** | INVEST *Estimable*; Wiegers "adequate basis for design" | C-Anchor 3 asks "is this realistically executable as written" — binary, and nothing routes a "no" to Investigation mode |
| G3 | **No alternatives-considered requirement** | Google design doc calls it one of the most important sections; ADR context/consequences | Not surfaced — the reviewer had no instrument to ask it |
| G4 | **Binary materiality** | ISO 29148 operationalisations score 0–3, aggregate worst-of, and block on a four-characteristic subset | C-Anchor 2 miscalibration observed in internal evaluation; a graded scale reduces the cost of a calibration error |
| G5 | **No "top three reasons this fails"** | Amazon internal FAQ requires it explicitly | C-Anchor 3's drill-in "what's the assumption you're least confident in?" is a one-item version of the same question |
| G6 | **No decision record for the ARB outcome** | ADR status lifecycle: proposed / accepted / deprecated / superseded | Review Outcome records findings but no decision, no status, no supersession path |
| G7 | **Finding-source taxonomy is a local invention** | No surveyed instrument has an equivalent. Nearest is Fagan defect classification, which classifies by type and severity, not by whose gap it is | Vocabulary found undefined for readers in internal evaluation; it is a good idea that needs a glossary, not removal |

### 5.3 Stale

1. `modes/srs/default-prd-comprehension-check.md` line 261 states *"ARB escalation triggers are not defined in this repository."* As of config v0.9 that is false. The file must read ARB-01…ARB-07 from `config.yml`.

---

## 6. Recommendations

Ranked by yield per unit of change.

| # | Recommendation | Rationale | Touches |
|---|---|---|---|
| R1 | Add an **out-of-scope / non-goals** requirement to Brief, Epic and SRS §1 | Two independent instruments treat it as mandatory; observed in internal evaluation | New OVR; `default-brief`, `default-epic`, `default-srs` |
| R2 | Add a three-value **estimability verdict** — `estimable` / `estimable with contingency` / `not estimable` — and route `not estimable` to Investigation mode | Closes the only decision a tech lead cannot currently make from the output. Makes IVR/handoff wiring meaningful | C-Anchor 3; `handoff_produces`; Investigation mode |
| R3 | Add **"name the top three reasons this fails"** to C-Anchor 3 | One question, high yield, hard to answer vaguely | `default-prd-comprehension-check` |
| R4 | Replace binary `Material` with a **0–3 score, worst-of aggregation, and a blocking subset** | Proven design; directly addresses the calibration failure observed in internal evaluation | Review Outcome schema; OVR |
| R5 | Add **alternatives considered** to the SRS parent page and to the Brief | Recovers the trade-off reasoning that currently exists nowhere in the chain | `default-srs`, `default-brief` |
| R6 | Structure the **ARB outcome as an ADR** — context, decision, status, consequences — and decide whether unknown blast radius escalates by default | Makes escalations auditable and supersedable; resolves the D4 fail-open question | ARB block; Review Outcome |
| R7 | Fix the stale ARB line in the Review mode | Factually wrong as of v0.9 | `default-prd-comprehension-check` line 261 |

1. R1, R3 and R7 are small and independent. R2 and R4 are structural and should be sequenced together.
2. R3, R4 and R7 fall inside the Review mode and belong in the communication to its author rather than in direct edits.

---

## 7. References

1. Wiegers, K. *Checklist for Requirements Specification Reviews* (2001). [PDF](https://www.cs.toronto.edu/~sme/CSC340F/2005/assignments/inspections/reqts_checklist.pdf)
2. Wiegers, K. *Writing Quality Requirements* (1999). [PDF](https://www.processimpact.com/articles/qualreqs.pdf)
3. ISO/IEC/IEEE 29148:2018 — *Systems and software engineering — Life cycle processes — Requirements engineering*. [Standard sample](https://cdn.standards.iteh.ai/samples/72089/62bb2ea1ef8b4f33a80d984f826267c1/ISO-IEC-IEEE-29148-2018.pdf)
4. Microsoft `hve-core` — *ISO 29148 quality gate* implementation. [GitHub](https://github.com/microsoft/hve-core/blob/main/.github/skills/project-planning/requirements-author/references/brd/iso-29148-quality-gate.md)
5. Wake, B. *INVEST in Good Stories, and SMART Tasks* (2003). [xp123](https://xp123.com/invest-in-good-stories-and-smart-tasks/)
6. *Lean Business Case: How to Evaluate and Prioritize Effectively* — SAFe portfolio Kanban and Epic Hypothesis Statement. [agility-at-scale.com](https://agility-at-scale.com/safe/lpm/lean-business-case/) (third-party site, byline Morné Wiggins; not official Scaled Agile Inc.)
7. *The Amazon Working Backwards PR/FAQ Process*. [workingbackwards.com](https://workingbackwards.com/concepts/working-backwards-pr-faq-process/)
8. Singer, R. *Shape Up*, Chapter 6 — *Write the Pitch* (Basecamp, 2019). [basecamp.com](https://basecamp.com/shapeup/1.5-chapter-06)
9. *Design Docs at Google* (Malte Ubl, 6 Jul 2020). [industrialempathy.com](https://www.industrialempathy.com/posts/design-docs-at-google/)
10. Nygard, M. *Documenting Architecture Decisions* (2011). [Cognitect](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
11. Kazman, R., Klein, M., Clements, P. *ATAM: Method for Architecture Evaluation* (SEI, 2000; CMU/SEI-2000-TR-004) — summarised via [CIO Wiki](https://cio-wiki.org/wiki/Architecture_Tradeoff_Analysis_Method_(ATAM)); primary [SEI report](https://www.sei.cmu.edu/documents/629/2000_005_001_13706.pdf) (accessible)
12. The Open Group. *TOGAF — Architecture Compliance*. [Qualiware COE mirror](https://coe.qualiware.com/resources/togaf/9-1/part7-capabilityframework/architecture-compliance/); primary [pubs.opengroup.org](https://pubs.opengroup.org/architecture/togaf9-doc/m/chap42.html)
13. Beyer, B. et al. *Site Reliability Engineering*, Appendix E — *Launch Coordination Checklist* (Google, 2016). [sre.google](https://sre.google/sre-book/launch-checklist/)

**Note on source 12:** The Open Group TOGAF primary (pubs.opengroup.org) redirects to a login page; content taken from the Qualiware COE mirror (TOGAF 9.1 Ch. 48) and should be spot-checked against the primary before external publication. The SEI primary (CMU/SEI-2000-TR-004) is accessible at the link above.
