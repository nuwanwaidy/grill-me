---
status: accepted
---

# Evidence rubrics may define their own scale

SKILL.md's "Scoring scales are always 1–5" is narrowed to scales the user is asked to rate (RICE, Wiegers, SSQS, …); a mode may define an **evidence rubric** — a scale applied to sources or artefacts, not posed to the user — with its own range. We need this because the literature-review mode scores source quality 0–3 (absent / implied / explicit / traceable), adapted from the hve-core ISO 29148 gate (commit a4769a0), per survey recommendation R4; not from any review-method source. Zero = absent carries meaning a 1–5 scale cannot express. Worst-of aggregation runs over statuses (RISK/CAUTION/COVERED; scores 2 and 3 both map to COVERED); a blocking characteristic (necessary, unambiguous, singular, verifiable) blocks the gate when it scores below 2.

## Considered Options

- Mode-local carve-out only — rejected: SKILL.md loads before the mode file, so the mode would be contradicting a rule the model has already absorbed.
- Rescale the rubric to 1–5 — rejected: loses "absent" as a distinct value and breaks parity with the source design.

## Consequences

The SKILL.md edit is additive; no existing mode defines an evidence rubric, so none changes behaviour. A mode that introduces an evidence rubric must define its scale inline, as user-facing scales already must.
