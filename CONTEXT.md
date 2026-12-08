# grill-me-engdocs

A Claude skill that interviews ("grills") engineers and product people to produce governed engineering documents — briefs, epics, SRS, reviews and investigations.

## Language

### Sessions

**Session style**:
How the interview is run: `guided` (one question at a time), `express` (all questions at once), or `auto` (one opening statement, no back-and-forth). Applies to every mode.
_Avoid_: review mode (the config key `review_modes` is legacy naming), express review

**Rating scale**:
A score the user is asked to give (RICE, Wiegers, SSQS). Always 1–5.
_Avoid_: rubric

**Evidence rubric**:
A score applied by the reviewer to a source or artefact, not asked of the user; a mode may define its own range (e.g. 0–3).
_Avoid_: rating, scoring question

### Investigations

**Spike**:
A serious, time-boxed investigation of at least two weeks that reduces uncertainty before engineering is committed.
_Avoid_: quick check, POC

**Approach check**:
A few days of extra work on a tech story to confirm a chosen approach. Smaller than a spike.
_Avoid_: mini-spike

### Literature review

**Systematic literature review**:
Any literature review conducted to a written protocol with reproducible search, screening and reporting. The umbrella for the four review methods below.
_Avoid_: lit survey, desk research

**Review method**:
Which systematic-review approach is used: `mlr`, `slr`, `rapid` or `mapping`. Chosen at protocol design; independent of session style.
_Avoid_: review depth, review mode, review type

**Multivocal Literature Review (MLR)**:
The `mlr` review method — grey literature is a first-class evidence stream assessed with Garousi's quality checklist, alongside peer-reviewed research.

**SLR**:
The `slr` review method — Kitchenham & Charters SLR; grey literature may supplement the search but is not a first-class evidence stream and is not systematically quality-assessed. Used narrowly for this method, not as the umbrella term.

**Rapid Review**:
The `rapid` review method — a time-boxed review conducted to a written protocol with simplified procedures (Cartaxo 2018, EASE). Procedural shortcuts (no snowballing, single-pass screening, confidence ceiling) are this mode's declared deviations, stated in the protocol.
_Avoid_: express review, quick review

**Mapping study**:
The `mapping` review method — catalogues what literature exists on a topic; produces a map, not an adoption verdict.
_Avoid_: scoping review (related but distinct)

**Protocol**:
The agreed research plan — PICOC framing, search strings, sources, inclusion/exclusion criteria and review method — fixed by interview before any search runs.
_Avoid_: research plan, scope doc

**Search log**:
The record of every search actually executed (query, source, date, hit count). Every PRISMA count and every source traces back to it.
_Avoid_: search history

**Grey literature**:
Sources not peer-reviewed — practitioner books, magazines, company engineering blogs, white papers, standards, vendor documentation, talks, unreviewed preprints, experience reports. Standards-body documents and unreviewed preprints are tier-1 grey literature here — local rules; Garousi's tiers do not list them explicitly.
_Avoid_: informal sources, blogs

**PRISMA 2020**:
The reporting standard (checklist + flow diagram) every review method's output follows. A reporting standard, not a review method.
_Avoid_: PRISMA method

**Known-item check**:
A validity step on the search: the author names 3–5 instruments or sources they expect the search to find; a named instrument not found triggers a search-string revision before screening. An equivalent source for the same instrument counts as found.
_Avoid_: seed set (seed set is Wohlin's start set for snowballing — a distinct concept)

**Override**:
An author decision to include an academic source that triggered a blocking criterion (Design or Conclusions < 2), accompanied by a written reason. The source is flagged `override` in the disposition. Acceptable to OVR-22.
_Avoid_: waiver, exception

**Classification scheme**:
The set of facets and categories used to classify all included sources in a mapping study. Built by keywording of abstracts (Petersen et al. 2008). Every included source is assigned a value on every facet. Used by the `mapping` review method only.
_Avoid_: coding scheme (SIGSOFT term for a different concept)

**Facet**:
A dimension of a classification scheme in a mapping study. Each facet assigns one category to every included source. The research-type facet (Wieringa et al., as recorded in Petersen et al. 2008 Table 3) is a required facet. Topic facets are derived from keywording of abstracts.
_Avoid_: dimension, axis (use facet)
