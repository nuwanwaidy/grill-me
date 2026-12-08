# TODO: Systematic Literature Review mode

## Context

Add mode `systematic-literature-review` at
`modes/investigations/systematic-literature-review.md`. The mode interviews the
author to fix a **protocol**, then runs a web-wide search, screens and scores
sources, and produces a review reported to **PRISMA 2020**. Four **review
methods**: `mlr` (Garousi, Felderer & Mäntylä 2019), `slr` (Kitchenham &
Charters 2007), `rapid` (Cartaxo et al. 2020), `mapping` (Petersen, Feldt,
Mujtaba & Mattsson 2008).
Terms: `CONTEXT.md`. Decisions: `docs/adr/`.

Branch `feat/investigations-literature-survey`, based on `v0.9-srs-pvr-arb`
(PR #4). Tolerates a gov-hub canonical resync + rebase; `dist/grill-me-engdocs.zip`
conflicts resolve by taking main's copy (CI rebuilds).

**Hard constraints**
1. `default-investigation` entry untouched; its file not created.
2. No existing mode's id, path, folder, status or behaviour changes. Edits to existing config entries are additive list entries only.
3. `_context/governance-canonical.md` never edited.
4. No citation, source, count or score is written unless verified or retrieved. Missing web access fails loudly.

---

## Decisions (resolved in grill session 2026-12-07)

| # | Decision | Rationale |
|---|---|---|
| D1 | id `systematic-literature-review`, label "Systematic Literature Review", menu 12, folder `investigations`, lifecycle `IDEATION` | Umbrella for four methods; `mlr-` name no longer fits |
| D2 | **Review method** (`mlr`/`slr`/`rapid`/`mapping`) chosen at the protocol anchor; recorded in metadata + Handoff | Method is orthogonal to session style |
| D3 | `review_modes: [guided, express]`; `express` keeps its SKILL.md meaning | Avoid overloading express as Rapid Review |
| D4 | PRISMA 2020 is the reporting standard for every method, not a method | Conduct ≠ reporting |
| D5 | Evidence rubric 0–3 (absent/implied/explicit/traceable) adapted from hve-core ISO 29148 gate (commit a4769a0); not from any review-method source; worst-of over statuses (RISK/CAUTION/COVERED; scores 2–3 both = COVERED); blocks on necessary/unambiguous/singular/verifiable when score < 2; SKILL.md 1–5 rule narrowed to rating scales; step 4 maps Garousi/Kitchenham criteria to 0–3 | ADR-0001 |
| D6 | `rating_methods: []`; `supports_upload: [prior_artefact]` | Rubric is mode-defined, not a rating method |
| D7 | Interview fixes the protocol, then Claude runs the web-wide search; no web → say so and stop after protocol | Never fabricate sources/counts |
| D8 | MLR-specific checks are central OVRs (OVR-20..26), `applies_to: [systematic-literature-review]` | Config already has single-mode OVRs (OVR-08/10/11); mode-local tables drift |
| D9 | Existing OVRs extended: 01, 02, 06, 12, 13, 16, 17, 18. **Not** 03 (security cited only when topic has a surface) | Grill Q7, Q5 |
| D10 | Appendix B = `SRC-NN` source table; Appendix C = PRISMA/map diagram scripts; body cites `SRC-NN` | Reuses OVR-16/17 |
| D11 | OVR-12 body-only budget: mlr/slr ≤ 8, rapid ≤ 4, mapping ≤ 5 pages; Appendices B, C excluded | Source table is the bulk |
| D12 | No IVR (mode can start from a question); no PVR (local `.md`; ClickUp push is manual) | Grill Q6 |
| D13 | `handoff_accepts: [default-review, default-brief, default-srs, systematic-literature-review]` | A map hands off a scoped follow-up review to this same mode (fixed 2026-12-08) |
| D14 | `handoff_produces: [default-review, default-brief, default-srs, default-feature, systematic-literature-review]`; not `default-investigation` (no file) | Mapping → scoped follow-up review |
| D15 | Add `systematic-literature-review` to `default-review.handoff_produces` (additive) | Survey R2 |
| D16 | Handoff field `Originating request` records the upstream ID/link verbatim; no spike-ID format imposed | docs/TODO.md §3.1 stays open |
| D17 | ID prefixes `SRC-NN` (sources), `INS-NN` (instruments) | Avoid REQ-/SEQ- (OVR-14/15 SRS semantics) |
| D18 | Version: `"0.9"` committed on PR #4; this feature `"0.10"` | |
| D19 | Definition of done: MLR worked example + mapping demonstration both pass | Only real validation of the template |
| D20 | Status `coming_soon` from first config commit; flips to `active` only in step 8 | Menu never points at a missing/partial mode |
| D21 | Default review method by origin: a **spike** (≥ 2 weeks) defaults to `mlr`, with `slr`/`mapping` offered; a **tech-story approach check** (confirming an approach, days) defaults to `rapid`; standalone requests choose freely. Time box recorded in the protocol | Spikes are serious, multi-week work; approach checks are not (grill 2026-12-08) |
| D22 | Grey rubric follows Garousi: criteria are scored, not gated; Methodology no longer blocks; 3rd-tier outlets are low-weight inclusions; Impact with no metrics = 1 (unknown). Academic blocking (Design, Conclusions) stays. Grey quality lowers confidence, not admission | Step 5 test: mlr collapsed to slr (2026-12-08) |
| D23 | Author may override a blocking rule only with a written reason; source included and flagged; OVR-22 accepts flagged overrides | Test finding: override rules contradicted |
| D24 | Known-item check at Anchor 2: author names 3–5 must-find sources; gaps widen search strings before screening | Test: search missed known instrument families |
| D25 | Confidence rule: start high; −1 each for mostly RISK/CAUTION sources, single source, conflicting evidence, low Madgicx fit; rapid capped at moderate | Test: no evidence→confidence rule |
| D26 | Time-boxed mlr allowed with declared limitations (e.g. snowballing stop rule unmet); spike origin stays mlr | Test: stop rule unmeetable in a time box |
| D27 | Appendix E Review records (search log, screening log, per-criterion scores, extraction) — excluded from page budget | Test: template had no home for records |
| D28 | Confidence rule v2: "weak sources" −1 only when most supporting sources are RISK (not CAUTION); "single source" counts independent producers; −1 when no source reports outcomes (description of practice only) | Run 2: R/C deduction fired 11/12; ATAM high from one producer (2026-12-08) |
| D29 | Impact "unknown" is recorded but excluded from worst-of aggregation | Run 2 F5: unknown Impact capped every grey source at CAUTION |
| D30 | Academic vs grey by peer review, not venue: unreviewed preprints and experience reports are tier-1 grey; drops the preprints-as-academic local rule | Run 2 F3: same text gated on arXiv, ungated as blog |
| D31 | Order: protocol fixed → first identification pass doubles as known-item check → widen strings if needed | Run 2 F8 |
| D32 | Standard mlr exclusion criteria in the protocol template: derivative content; no identifiable author or title | Run 2 F9: tier-3 noise forced mid-review EC6/EC7 |
| D33 | Run-2 wording findings F2, F4, F7, F10–F13, F15–F17 fixed in place | Run 2 |
| D34 | Mapping may classify from an opened abstract (Petersen et al. 2008 keywording of abstracts), marked `abstract only` in Appendix B; OVR-26 requires full text for mlr/slr/rapid, full text or abstract for mapping. the map summary states the abstract-only vs full-text split, and notes a retrieval gap if > 50% of sought records had no accessible text | Mapping demo F1: full-text rule excluded 70% (2026-12-08) |
| D35 | Mapping fixes: grey literature allowed (F2); time-box limitations cover mapping (F3); known-item check finds sources, "found" = returned by search (F4); E.4 header singular (F9); Appendix E scope + E.3 "n/a" wording (F10); no INS-NN in mapping §8 (F11); PICOC Comparison optional for mapping (F12); magazine columns / workshop papers classified (F13) | Mapping demo findings |
| D36 | Mapping: an abstract too thin to screen counts as retrieved and is excluded at eligibility ("insufficient abstract") (R1); "secondary study" added to the research-type facet as a declared local extension of Petersen et al. 2008 Table 3 (R2); cross-tab counts reports, matching PRISMA "reports of included studies" (R4) | Mapping re-score findings (2026-12-08) |

### New OVR rules (all `applies_to: [systematic-literature-review]`)

| Rule | Check | Methods |
|---|---|---|
| OVR-20 | Protocol recorded: PICOC, search strings, sources, inclusion/exclusion criteria, review method | all |
| OVR-21 | PRISMA 2020 flow present (this mode's requirement; SIGSOFT standard classifies flow as Desirable, cites PRISMA 2009); counts reconcile at every stage; academic vs grey split (mlr) | all |
| OVR-22 | Every assessed source has a 0–3 rubric score per criterion; worst-of over statuses (RISK/CAUTION/COVERED; scores 2–3 both = COVERED); academic sources block when Design or Conclusions < 2; grey sources have no blocking criteria (quality lowers confidence, D22); every blocking result is excluded or a flagged override with written reason (D23); disposition recorded | mlr, slr, rapid |
| OVR-23 | Every `INS-NN` has adopt/adapt/reject + confidence (high/moderate/low/very low, adapted from GRADE-CERQual, which rates review findings; this mode applies the same levels to adoption verdicts) | mlr, slr, rapid |
| OVR-24 | Classification scheme + map present; no adoption verdicts | mapping |
| OVR-25 | ACM SIGSOFT "Systematic Reviews" self-check on 8 Essential attributes (verified-references A7); rapid lists declared deviations | all |
| OVR-26 | Every `SRC-NN` has a retrievable link/DOI; every PRISMA count traces to the search log | all |

---

## Implementation steps

Static checks **S1–S6** run at the end of steps 3, 4, 7, 8:
S1 YAML parses · S2 `git diff <base> -- config.yml` is additive to existing entries · S3 every `applies_to`/`handoff_*` id resolves to a defined mode · S4 mode `path` exists · S5 `_context/governance-canonical.md` and the `default-investigation` entry unchanged vs base · S6 `make skill` builds; zip vs base gains only expected files.

### Step 0 — Version 0.9 on PR #4 [user, manual git]
- On `v0.9-srs-pvr-arb`: `config.yml` `version: "0.9"`; commit `chore: bump config version to 0.9`; `git push --force-with-lease madgicx v0.9-srs-pvr-arb`.
- Rebase `feat/investigations-literature-survey` onto it.
- **Done when:** PR #4 mergeable and states 0.9; this branch contains the bump.

### Step 1 — Track research inputs
- **Files:** `docs/research/SURVEY-reviewer-checklists.md`, `docs/research/SPEC-c-anchor-4.md` (copied from gitignored `Claude outputs/`).
- Fix stale paths (`modes/specs/…` → `modes/srs/…`). Strip internal eval-run and initiative specifics. Add a provenance header.
- Do **not** commit `docs/reviews/*`.
- **Done when:** both files tracked; no internal specifics; paths correct.

### Step 2 — Verified references [web]
- **File:** `docs/research/verified-references.md`.
- Verify: Garousi/Felderer/Mäntylä 2019; Kitchenham & Charters 2007; Wohlin 2014; Cartaxo/Pinto/Soares 2020; Petersen et al. 2015; PRISMA 2020 (Page et al. 2021) checklist + flow; ACM SIGSOFT Empirical Standards "Systematic Reviews"; GRADE-CERQual; Kitchenham academic quality criteria; Garousi grey-literature quality checklist items; hve-core ISO 29148 gate; the survey's 13 references.
- Per row: full reference, DOI/URL, status (verified / correction / unverifiable), discrepancy notes.
- **Gate:** any unverifiable item → stop and report to user.
- **Done when:** every item the mode will cite has a row; none marked verified without a source link.

### Step 3 — Skeleton slice: protocol interview
- **Files:** `SKILL.md` (narrow line ~268 per ADR-0001: rating scales 1–5; evidence rubrics may define own scale); `config.yml` (new entry, `status: coming_soon`, D1–D3, D6, D13, D14; OVR-20); `modes/investigations/systematic-literature-review.md`.
- Mode file sections: H1; Before you begin (canonical load, rubric note, web-access check); What is a systematic literature review (methods table, PRISMA role, ID prefixes); Grilling approach; Opening (question + idea keywords; canonical BusinessObjective/Workflow ID); **Anchor 1 — PICOC**; **Anchor 2 — Protocol & review method** (sources, search strings, snowballing, inclusion/exclusion, time box for rapid).
- **Done when:** S1–S6 pass; menu shows item 12 greyed; protocol anchors read end to end.

### Step 4 — MLR slice
- **Files:** mode file; `config.yml`.
- Anchors: **3 — Search & screening** (execute search, search log, PRISMA stages); **4 — Quality assessment** (0–3 rubric adapted from hve-core; mapping from Garousi grey-literature criteria and Kitchenham academic criteria onto 0–3; blocking subset per D5); **5 — Extraction & synthesis** (`INS-NN`); **6 — Adoption verdict** (evidence × Madgicx fit × adoption cost; confidence).
- Output template: metadata (incl. review method, originating request), body sections, PRISMA flow (mermaid), Security Policy Reference (contextual), Handoff, Appendices A–D (B = `SRC-NN`, C = diagram scripts), Output Schema citing current OVR ids, tone.
- Config: OVR-21/22/23/25/26; add mode to OVR-01/02/06/12 (+ budget line D11)/13/16/17/18.
- **Done when:** S1–S6 pass; every citation in the mode file has a verified row.

### Step 5 — MLR worked example [web]
- **File:** `docs/research/slr-reviewer-checklists-mlr.md`.
- Re-run the reviewer-checklists topic through the mode as `mlr`.
- **Done when:** PRISMA counts reconcile; every source scored; verdict per instrument; OVR-20..23/25/26 pass; delta vs survey §6 noted.

### Step 5b — Revise mode from step 5 test findings
- **Input:** `## Mode test findings` in `docs/research/slr-reviewer-checklists-mlr-test1.md` (30 findings), decisions D22–D27.
- **Files:** mode file; `config.yml` (OVR-22, OVR-12 wording only; additive/clarifying); `CONTEXT.md` if a term changes.
- Apply D22–D27 and every wording finding (stale "later step" notes, artefact name pattern, hit-count convention, retrieval vs identification lookups, academic/grey basis, link vs full text, PRISMA other-methods boxes, §-reference typo, OVR-12 page counting).
- **Done when:** every test finding is resolved or explicitly deferred with reason; S1–S6 pass.

### Step 5 (re-run) — MLR worked example v2 [web]
- Re-run with a known-item check covering the survey's instrument families so R3, R5, R6 are assessed. Keep test1 as the record of the first run.

### Step 5c — Revise mode from run-2 findings + confirmation run [web]
- **Input:** `## Mode test findings (run 2)` in `docs/research/slr-reviewer-checklists-mlr.md`; decisions D28–D33.
- **Files:** mode file; `config.yml` (wording of this mode's OVRs only); `CONTEXT.md` if a term changes; `docs/research/slr-reviewer-checklists-mlr.md` — re-score confidence and classification under D28–D30 (no new searches), appending a "Run 3 confirmation" section.
- **Done when:** every run-2 finding resolved or deferred with reason; re-scored verdicts show the R/C trigger no longer fires on nearly every verdict and grey sources can reach COVERED; S1–S6 pass.

### Step 6 — Mapping slice + demonstration [web]
- **Files:** mode file (mapping anchor: classification scheme + map); `config.yml` (OVR-24); `docs/research/slr-<topic>-mapping.md`.
- Short mapping run on a scoped topic (e.g. one family from the survey).
- **Done when:** OVR-20/21/24/25/26 pass; no verdicts present.

### Step 7 — SLR + rapid variants; mapping fixes (D34, D35); mapping re-score [web]
- **File:** mode file.
- `slr`: grey literature may supplement the search but is not a first-class evidence stream and is not systematically quality-assessed; academic quality rubric applies to included sources. `rapid`: time box, reduced sources; rapid keeps a written protocol per Cartaxo (2018, EASE); no snowballing, single-pass screening, and confidence ceiling are this mode's declared deviations, not attributed to Cartaxo.
- **Done when:** both paths readable end to end; S1–S6 pass.

- Apply D34 and D35 to the mode file and config OVR-26 (wording for this mode only).
- Re-score `docs/research/slr-architecture-decision-records-mapping.md`: fetch abstracts (no new searches) for not-retrieved records, classify those that pass screening, append a "Re-score under D34" section with updated PRISMA, cross-tab and gaps.

### Step 8 — Activate
- First apply D36 (mode file, config OVR-24 wording, CONTEXT.md facet definition if needed).
- **Files:** `config.yml` (`status: active`, D15, `version: "0.10"`); `README.md` (mode 12 row + tree line only); `docs/prodwiki/architecture.md` (mode + OVR-20..26 rows only).
- **Done when:** S1–S6 vs `madgicx/main` pass; menu shows mode 12 active.

### Step 9 — Live UG verification [approval gate]
- UG-01..03 per `docs/runbooks/eval-universal-grounding.md` on mode 12.
- **Gate:** live session — ask user for explicit approval before running.

---

## Risks

| Risk | Mitigation |
|---|---|
| Step 2 finds errors in the survey's references | Gated; stop before they reach the mode file |
| SKILL.md edit affects other modes | Additive narrowing; no existing mode defines an evidence rubric (ADR-0001) |
| Web search unavailable at runtime | Mode stops after protocol and says so (D7) |
| Mode file large | Built across steps 3, 4, 6, 7; each ends readable |
| Canonical resync / rebase | No canonical edits; config changes additive; zip takes main's copy |
| PR #4 changes before merge | Rebase this branch after step 0 and before step 8 |

## Out of scope / follow-ups

| Item | Reason |
|---|---|
| `default-investigation` mode file | Excluded by user |
| Stale README paths, architecture OVR-11..19 backfill | Pre-existing |
| `default-srs-analytics` stale OVR refs | Pre-existing bug |
| C-Anchor 4 implementation; spike-ID convention (docs/TODO.md §3.1) | Review-mode work; D16 keeps this mode agnostic |
| ClickUp publishing / PVR for this mode | D12 |
| Automated UG runner | Parked per tests/README.md |
| Governance trigger map rows for research artefacts | Seed is upstream (playbook repo); synced 2026-06-06 |
| Rename `BusinessGoals` → `BusinessObjective` across config.yml, SKILL.md and all modes | Done on this branch (user, 2026-12-08): canonical synced from gov-hub@f7e4135, then renamed in skill files. docs/research run reports keep BusinessGoals: they record runs against the old canonical and cite its line numbers |
