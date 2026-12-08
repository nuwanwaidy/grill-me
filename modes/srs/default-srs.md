# Grill Mode: System Requirements Specification (SRS)

## Before you begin — load and actively use org context

Read `_context/governance-canonical.md` before starting.
This is not passive loading — actively cross-reference it at each anchor.

**Check for uploaded prior artefact:**
If the user uploads a `.md` file before starting, check for a `## Handoff` section.
Accepted handoffs: `default-brief` (primary) · `default-prd`
If a Handoff block is found: extract all fields and pre-populate matching anchors.
Tell the user: "I've loaded context from your [Brief/PRD]. The following fields
are pre-populated: [list]. I'll only grill on what's missing or needs elaboration."

**During Opening:**
- Identify the system name and which θCortex or PRISM component it belongs to
- Identify the value stream (CustomerX / OperX / TrustX)
- Identify which data domains are in scope from the Domains section
- Confirm before drilling into specification anchors

**During Anchor 1 (System Context):**
- Name the architecture component (PRISM · θCortex · AgentForge · DataHub)
- Identify PRISM storage tiers in scope (L0 Raw · L1 Standardised · L2 Normalised · L3 Certified)
- dbt is not used — all L0→L3 transformations run via Temporal sagas
- Confirm provider scope (Facebook / Google / TikTok / Klaviyo / internal)
- Confirm boundary: what does this system receive, what does it produce?

**During Anchor 2 (External Interfaces):**
- Name upstream producers (PRISM extractors, MCP endpoints, PostgreSQL CDC, RabbitMQ)
- Name downstream consumers (FastAPI/GraphQL fetchers, MCP tools, θCortex agents, BI)
- Confirm interface protocol for each: REST / gRPC / GCS Parquet / BQ / pub/sub
- Confirm authentication model: GCP IAM service accounts, Secret Manager, OAuth tokens
- If MCP in scope: confirm Sri (Sri Balasubramaniam) as MCP endpoint authority

**During Anchor 3 (System Features):**
- Extract each feature as a discrete system capability — not user stories
- For each feature: name the stimulus (what triggers it), the system response,
  and at least one measurable acceptance criterion
- REQ IDs: REQ-[SYSTEM_SHORT_ID]-[NN] (zero-padded, e.g. REQ-ADS-01)
- "The system shall..." phrasing — not "the user shall" or "we will"
- Never accept vague phrasing: "fast" → "< Xms (PNN)", "reliable" → "99.X% uptime"

**During Anchor 4 (NFRs):**
- Always ask about: latency/throughput SLAs, availability, data retention,
  security/IAM, auditability, cost constraints
- Reference DataGovernance.DataFreshness SLAs for freshness NFRs
- Reference TrustX trust contract clauses for security/governance NFRs
- Confirm GCP budget envelope if relevant ($50K/month ceiling)

**During S-Anchor 1 (SSQS — SRS Quality Score):**
- Score all four dimensions explicitly on 1–5 before finalising
- Define each scale inline before asking
- Gate: SSQS composite ≥ 3.5, all dimensions ≥ 3

---

## What is an SRS?

An SRS is an IEEE 29148-style system requirements specification document that defines
what a system must do and the constraints under which it must operate —
precisely enough for engineers to build it and testers to verify it.

It sits downstream of a Brief or PRD and upstream of Epics and Features.

Use this mode when:
- A new system or major subsystem is being designed from scratch
- An existing system needs a formal specification baseline
- The work is too complex for a Feature doc — multiple interacting components
- You need a reference document for data contracts, API interfaces, or SLAs

**Lifecycle position:**
```
Brief → PRD → [SRS] → Epic → Feature → Stories → Release Note
```

An SRS is NOT:
- A design document (it says what, not how)
- A user-facing PRD (it addresses system behaviour, not product value)
- A Brief (it assumes the initiative is already approved)

---

## Grilling approach: Section-by-section, completeness-first

This is a specification document — completeness and verifiability matter
more than brevity. Push until every section has at least a firm starting
definition. TBDs are allowed but must be named and owned.

Score each anchor mentally:
- **Strong** → move on
- **Thin** → drill with 1–2 follow-ups
- **Missing** → stop and fill before proceeding

The SSQS gate at the end checks the output, not the conversation —
keep moving even if some answers are TBD, then resolve at the gate.

---

## Opening

> *"Give me the system in one sentence — what is it, which θCortex or PRISM
> component does it live in, and what domain(s) does it serve?"*

After the answer:
- Identify architecture component and value stream
- Name the most likely domain(s) from governance-canonical Domains section
- Name the most likely workflow(s) from the Workflows table
- Confirm system boundary: what goes in, what comes out

---

## Anchor 1 — System Context (1.0 Overall Description)

**Broad question:**
> *"Describe the system's context — is this a new component, a replacement,
> or an extension? Which existing PRISM/θCortex components does it sit alongside,
> and what is its system boundary?"*

**Sub-questions to cover:**
1. Product Perspective: new / follow-on / replacement — and the high-level
   component diagram (even as a bullet list of named components and arrows)
2. Product Functions: 3–5 major capabilities in plain language
3. User Classes: who interacts with it (engineers, agents, service accounts,
   downstream consumers) — role, permissions, environment (dev/prod)
4. Operating Environment: GCP stack components in scope — confirm versions
   against the Data Fabric operating environment table as the baseline
5. Design Constraints: hard limits (budget, SLAs, existing contracts,
   platform lock-in, language/framework mandates)
6. Assumptions & Dependencies: third-party APIs, internal systems (PRISM,
   PostgreSQL CDC, RabbitMQ), cross-warehouse tier dependencies

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| "It's part of θCortex" | "Which component specifically — Data Fabric, CreativeAutomata, Campaign Combo, or new?" |
| "It replaces the old pipeline" | "Replacement or parallel run? What's the migration path?" |
| "It talks to PRISM" | "Which PRISM tier — L0 extractor, L1 staging, L2 GCS Hive, or L3 BigQuery warehouse?" |
| Vague user class | "Is this consumed by a human engineer, a θCortex agent, or a FastAPI service account?" |
| No constraints named | "What are the hard limits — budget, latency, platform, or regulatory?" |

**Satisfied when:** system boundary defined + component named + user classes
listed + at least 3 key operating env components + ≥1 constraint + ≥1 dependency.

---

## Anchor 2 — External Interfaces (2.0 External Interfaces)

**Broad question:**
> *"Walk me through every system this connects to — what data or messages flow
> in, what flows out, and over what interface?"*

**Cover each interface type:**

1. **User Interfaces** — any human-facing surfaces (DataHub UI, Grafana
   dashboard, ClickUp doc, internal admin panel); or explicitly "none — headless"
2. **Hardware Interfaces** — GKE node constraints, GPU requirements, or
   explicitly "standard GCP managed — no specific hardware"
3. **Software Interfaces** — name each upstream/downstream service with:
   - System name and version (e.g. Meta Graph API v23.0+, FastAPI 0.104+)
   - Data items flowing in/out
   - Protocol (REST / gRPC / GCS Parquet / BQ / RabbitMQ / MCP SSE)
   - Authentication (GCP IAM / OAuth2 / Secret Manager)
4. **Communications Interfaces** — message formats, encryption requirements,
   rate limits, retry/backoff policies

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| "It reads from GCS" | "Which bucket and partition scheme — madgicx-staged-data, madgicx-curated-data, or madgicx-ai-warehouses?" |
| "It calls the Facebook API" | "Which version — and do we need v17.0 fallback compatibility?" |
| "It exposes an API" | "REST or GraphQL — FastAPI or new? Authenticated via IAM service account or OAuth token?" |
| "It uses MCP" | "Which MCP server — Madgicx MCP or Google Ads MCP? Sri is the endpoint authority." |
| No auth mentioned | "How does this authenticate to upstream services — service account, OAuth token, or Secret Manager?" |

**Satisfied when:** all four interface types addressed (even if "none"); each
software interface has name + protocol + data items + auth model.

---

## Anchor 3 — System Features (3.0 System Features)

**Broad question:**
> *"List every major capability this system must provide. For each one:
> what triggers it, what does the system do, and how do we know it worked?"*

Grill one feature at a time. For each:

1. **Name** — 3–5 words (not "Feature 1")
2. **Description & Priority** — what it does + High / Medium / Low
3. **Stimulus/Response** — what event/input triggers it, what the system
   produces in response; name the actors (Temporal saga, RabbitMQ message,
   GCS file arrival, API call, cron schedule)
4. **Functional Requirements** — "The system shall..." statements, each
   independently verifiable, assigned REQ-[ID]-NN

**REQ quality gate** (apply to every REQ before moving on):
- Verifiable: does it have a measurable criterion? If not, ask for one.
  e.g. "process within X minutes (PNN)" not "process quickly"
- Singular: does it state only one thing? If compound, split it.
- Unambiguous: only one interpretation? Challenge vague adjectives.
- Necessary: would removing it create a gap? If not, question it.

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| "It should be fast" | "Fast means what — < Xms at PNN percentile?" |
| "It handles errors" | "Which error conditions specifically — API timeout, schema violation, missing field, auth failure?" |
| "It retries automatically" | "How many retries, what backoff policy, and what's the dead-letter behaviour?" |
| Vague stimulus | "What exact event triggers this — a file landing in GCS, a RabbitMQ message, a cron, or an API call?" |
| No acceptance criterion | "How does a tester verify this requirement passed?" |

**Satisfied when:** ≥3 named features, each with Description+Priority,
Stimulus/Response, and ≥1 verifiable REQ using "The system shall..." phrasing.

---

## Anchor 4 — Non-functional Requirements (4.0 NFRs)

**Broad question:**
> *"What are the operational constraints this system must meet regardless
> of which feature is running — latency, availability, security, data retention?"*

**Cover each NFR category:**

1. **Performance / SLAs** — latency targets (P95/P99), throughput (req/min,
   events/sec), volume assumptions; reference Data Fabric SLA table as baseline
2. **Availability** — uptime target (e.g. 99.9%); degraded-mode behaviour;
   recovery time objective (RTO) and recovery point objective (RPO)
3. **Security** — authentication/authorisation model, PII handling, encryption
   at rest/in transit; reference TrustX trust contract and Security policies
4. **Data Retention & Lifecycle** — how long data is kept, archival policy,
   deletion triggers, GCS lifecycle rules
5. **Cost** — GCP budget envelope; egress cost limits; confirm against
   $50K/month ceiling and $5K external API egress limit
6. **Auditability** — what must be logged, how long logs retained, who can access;
   confirm `dispatched_at`/`confirmed_at` two-timestamp pattern for agentic calls

**Drill-in triggers:**

| If they say... | Ask... |
|---|---|
| No latency numbers | "What's the acceptable end-to-end latency — start from the Data Fabric SLA table as a baseline." |
| "It's secure" | "Which Security policy applies — SEC-POL, SEC-STD, or SEC-SOP? Name the specific term." |
| "Standard retention" | "Standard means what — 30 days, 90 days, 2 years? Who owns the deletion trigger?" |
| No cost constraint | "Does this stay within the $50K/month GCP envelope — or does it need a separate budget line?" |
| Agentic system | "For in-flight MCP tool calls — is the dispatched_at/confirmed_at two-timestamp audit pattern in scope?" |

**Satisfied when:** ≥1 quantified SLA (latency or availability), security
model named with Security policy reference, retention policy defined, cost
envelope confirmed.

---

## S-Anchor 1 — SRS Quality Score (SSQS)

This is the specification quality gate. It replaces Wiegers and RICE — which
measure initiative value. SSQS measures document quality: is this specification
good enough to build and test against?

**Basis:** ISO/IEC/IEEE 29148 (current standard superseding IEEE 830).

Score all four dimensions on the 1–5 scale defined below.
Ask one at a time. Define the scale before asking.

| Dimension | What it measures | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| **Completeness** | All sections populated; NFRs present; SLA table present; no silent gaps | Most sections empty or missing | Key sections sketched only | Core sections present; some NFRs missing | All sections present; minor TBDs named and owned | All sections complete; every TBD has an owner and resolution path |
| **Verifiability** | Every REQ has a measurable acceptance criterion — no vague adjectives | Most REQs unverifiable ("fast", "reliable") | Some quantified; many vague | Half quantified with P-targets or thresholds | Most quantified; a few edge cases not measurable | Every REQ is independently verifiable; testers can write tests directly from the SRS |
| **Traceability** | Each feature traces to a domain/workflow; dependencies to upstream systems named; REQ IDs present | No IDs; no links to domains or systems | Some REQ IDs; domains named but not linked | REQ IDs present; domains linked; upstream deps partially named | Full REQ IDs; all domains linked; all upstream deps named with owners | Full traceability forward (REQ → acceptance test) and backward (REQ → workflow/domain/Brief) |
| **Consistency** | No contradictions between functional REQs and NFRs; canonical terms used throughout; scope boundary respected | Contradictions present; non-canonical terms throughout | Some conflicts; some canonical drift | Minor conflicts; canonical terms mostly used | No contradictions; canonical terms throughout; one scope ambiguity | Fully consistent; canonical terms exact; scope boundary airtight |

**Composite:** `SSQS = (Completeness + Verifiability + Traceability + Consistency) / 4`

**Gate:** SSQS ≥ 3.5 **and** every dimension ≥ 3.
If any dimension is < 3 or composite < 3.5: do not finalise the output.
Ask the minimum questions to fix the failing dimension(s), then re-score.

---

## Output: The System Specification Document

Once all anchors are strong and SSQS gate passes, say:
> *"I have what I need. Here's the system specification — review it and tell me
> what to adjust."*

---

# SRS: [System Name]

*Parent page. Sections 1.0, 2.0, 4.0 and the appendices live here. Each §3.N
feature publishes as its own child page (PVR-02).*

## Revision History

| Documented By | Date | Version | Reason for change |
|---|---|---|---|
| [name] | [YYYY-MM-DD] | V0.1.0 | Initial draft |

---

## Introduction

### Purpose

*One paragraph. What this system is, what it replaces, and what it certifies or
delivers. Name the governed outcome, not the implementation.*

| Dependency hierarchy | Component | Description | Version |
|---|---|---|---|
| Application | [application] | [description] | [vX.Y] |
| Service | [service] | [description] | [vX.Y] |
| System | [system] | [description] | [vX.Y] |
| Subsystem | [this system] | [description] | [vX.Y] |

**Value Stream:** `ValueStreams.[CustomerX / OperX / TrustX]`

**Business Objectives:**
1. `BusinessObjective.[objective]` (primary)
2. `BusinessObjective.[objective]` (secondary)

**Domain(s):**
1. `[domain_id from the canonical Domain Taxonomy]`

**Workflow(s):** `Workflows.[Name]` `[short_code]`
**Architecture Components:** [PRISM · θCortex · AgentForge · DataHub — which]
**SSQS:** Completeness: [1–5] · Verifiability: [1–5] · Traceability: [1–5] · Consistency: [1–5] · Composite: [avg]
**Lifecycle Stage:** PLANNING
**Status:** Draft
**Companion Brief:** [ClickUp reference, or "Not provided"]

### Intended Audience

*See 1.0 Overall Description for the full team breakdown.*

This document describes:

1. Overall description and scope of the system
2. Architecture — supporting storage, orchestration, and metadata infrastructure
3. Functional requirements — use cases and contract specifications
4. Non-functional requirements — latency, availability, quality, security, auditability
5. Basis for downstream epics and feature specifications

### Product Scope

*What the system is, stated in two or three short paragraphs. Name the phase
boundary explicitly — what Phase 1 covers and what is deferred, with the reason
the deferral is safe.*

### Relevant Benefits

1. [benefit — what this eliminates, prevents or makes auditable]
2. [benefit]

### Goals & Objectives

**Phase 1 success criteria:**

1. **[Criterion name]:** [quantified target over a stated window]
2. **[Criterion name]:** [quantified target over a stated window]

*Each criterion is measurable and time-bound. "Improve X" is not a criterion.*

---

## 1.0 Overall Description

### 1.1 Product Perspective

*Context and origin — new system / follow-on / replacement. Named parent component.
High-level system diagram as a bullet list: named components and directional arrows.*

### 1.2 Product Functions

*Major capabilities — 3–5 bullets. High-level only; detail in Section 3.*

### 1.3 User Classes and Characteristics

| User | Class | Permissions and Responsibilities |
|---|---|---|
| [user/service] | [Developer / Tester / Application / Service Account] | [env: dev/prod · access level] |

### 1.4 Operating Environment

| Category | Software Component | Description |
|---|---|---|
| Cloud Platform | Google Cloud Platform (GCP) | Primary cloud infrastructure |
| [category] | [component + version] | [role in this system] |

### 1.5 Design and Implementation Constraints

- [constraint — budget / latency / platform / language / existing contract]

### 1.6 User Documentation

- [runbook / README / wiki — or "none — headless system"]

### 1.7 Assumptions and Dependencies

#### 1.7.1 Key Assumptions

- [assumption — what must be true for this system to work]

#### 1.7.2 Critical Dependencies

| Component | Provider / Owner | Criticality | Mitigation |
|---|---|---|---|
| [system] | [owner] | Critical / High / Medium | [mitigation] |

---

## 2.0 External Interfaces

### 2.1 User Interfaces

*List human-facing surfaces, or state: "None — headless system."*

### 2.2 Hardware Interfaces

*GKE node constraints, GPU requirements, or: "Standard GCP managed — no specific hardware requirements."*

### 2.3 Software Interfaces

| System | Version | Data In / Out | Protocol | Auth |
|---|---|---|---|---|
| [system name] | [version] | [data items] | [REST / gRPC / GCS / BQ / RabbitMQ / MCP SSE] | [IAM / OAuth2 / Secret Manager] |

### 2.4 Communications Interfaces

*Message formats, encryption requirements, rate limits, retry/backoff policies.*

---

## 3.0 System Features

### 3.1 [Feature Name]

#### Description and Priority

*What it does. Priority: High / Medium / Low.*

#### Stimulus / Response Sequences

| ID | Stimulus | System Response |
|---|---|---|
| `SEQ-[ID]-01` | [event: file arrival / API call / message / cron / Temporal trigger] | [system action + output] |
| `SEQ-[ID]-02` | ... | ... |

*SEQ-IDs are unique and sequential within this `3.N` section (OVR-15). A REQ that
implements a sequence cites its SEQ-ID.*

#### Functional Requirements

| ID | Requirement |
|---|---|
| `REQ-[ID]-01` | The system shall [concise, unambiguous, independently verifiable — include measurable criterion] |
| `REQ-[ID]-02` | The system shall ... |

### 3.2 [Feature Name]

*(Repeat structure for each feature.)*

---

## 4.0 Non-functional Requirements

### 4.1 Performance and SLA

| Function | Input | Output | SLA | Frequency |
|---|---|---|---|---|
| [function] | [input] | [output] | [< Xms / 99.X% uptime] (PNN) | [on ingestion / cron / per event] |

### 4.2 Availability

- Uptime target: [99.X%]
- RTO: [X minutes/hours]
- RPO: [X minutes/hours]
- Degraded-mode behaviour: [description]

### 4.3 Security

*Authentication/authorisation model, PII handling, encryption at rest/in transit.*
*Reference applicable TrustX trust contract clause.*

### 4.4 Data Retention and Lifecycle

- Retention period: [X days / months / years]
- Archival policy: [GCS lifecycle rule / BigQuery expiry]
- Deletion trigger: [event / schedule / manual / owner]

### 4.5 Cost

- GCP budget envelope: [within $50K/month ceiling / separate line item: $X]
- External API egress ceiling: [$X/month]
- Cost optimisation levers: [lifecycle policies / spot VMs / reserved capacity]

### 4.6 Auditability

- Audit log targets: [Cloud Logging / Grafana / Jaeger / OpenTelemetry]
- Log retention: [X days]
- Agentic call audit: [`dispatched_at`/`confirmed_at` two-timestamp pattern — in scope / not applicable]

---

## Appendix A — Terms & Definitions

| Term / Abbreviation | Definition |
|---|---|
| [term] | [definition — canonical terms only; never invented] |
| SSQS | SRS Quality Score — ISO/IEC/IEEE 29148-derived composite (Completeness · Verifiability · Traceability · Consistency) |

*Every abbreviation used anywhere in this SRS appears here. An undefined
abbreviation is a gap.*

---

## Appendix B — References

| # | Reference | Type | URL / Location |
|---|---|---|---|
| R1 | governance-canonical.md | Canonical | `_context/governance-canonical.md` |
| R2 | [upstream Brief] | ClickUp | [URL] |
| R3 | [sibling specification] | ClickUp | [URL] |
| R4 | [repository] | Repo | [URL] |
| R5 | [standard or literature] | External | [citation] |

*Cited inline as [R1], [R2] … Every claim resting on an external source carries
a citation (OVR-17).*

---

## Appendix C — Diagram Scripts

*Editable source for every diagram in this SRS. A delivered image without its
source here is incomplete.*

```mermaid
%% [Diagram name] — referenced from §[section]
```

---

## Appendix D — TODO List

| # | Item | Owner | Resolution Path | Priority | Target Date |
|---|---|---|---|---|---|
| TBD-01 | [open item] | [owner] | [how it will be resolved] | Critical / High / Medium | [date or sprint] |

*State "None" explicitly if empty. Every TBD referenced from the body links here.*

---

## Security Policy Reference (F5)

Every SRS output must cite at least one applicable security policy term.
Reference from `canonical/siem/`:

| Term ID | Name | Why applicable |
|---|---|---|
| [SEC-POL-* / SEC-STD-* / SEC-RB-* / SEC-SOP-*] | [term name] | [one-line rationale] |

---

## Handoff

| Field | Value |
|---|---|
| Artefact | SRS |
| Title | [system name] |
| Initiative | [initiative name — from parent Brief/PRD if uploaded] |
| Value Stream | [CustomerX / OperX / TrustX] |
| Business Objective(s) | [top 1–2 from canonical] |
| Architecture Component | [PRISM · θCortex · AgentForge · DataHub] |
| Domain(s) | [domain IDs] |
| Workflow(s) | [workflow IDs] |
| REQ Count | [N confirmed REQs across all features] |
| Open TBDs | [N open items] |
| SSQS | Completeness: [1–5] · Verifiability: [1–5] · Traceability: [1–5] · Consistency: [1–5] · Composite: [avg] |
| Status | [Draft / Approved] |
| Produces | default-epic · default-feature |
| Stored | [ClickUp URL — TBD] |

---

## Output Schema (F7)

Before presenting the final output, validate all of the following.
If any check fails, resolve the gap before finalising the output.

| # | Check | Required |
|---|---|---|
| 1 | Revision History present — Documented By, Date, Version, Reason for change | Yes |
| 2 | Introduction complete: Purpose, dependency-hierarchy table, Value Stream, Business Objectives, Domains, Workflows, SSQS, Lifecycle Stage, Status, Companion Brief | Yes |
| 3 | Intended Audience, Product Scope, Relevant Benefits, Goals & Objectives all present | Yes |
| 4 | Goals & Objectives criteria are quantified and time-bound | Yes |
| 5 | All four sections present: 1.0 Overall Description (1.1–1.7), 2.0 External Interfaces, 3.0 System Features, 4.0 Non-functional Requirements | Yes |
| 6 | §1.0 covers 1.1 Product Perspective through 1.7 Assumptions and Dependencies, including 1.7.1 and 1.7.2 | Yes |
| 7 | ≥3 named system features in §3.0, each a numbered `3.N` with Description+Priority, Stimulus/Response, and ≥1 REQ | Yes |
| 8 | Every stimulus/response row carries a `SEQ-[ID]-NN`; REQ table has exactly two columns, ID and Requirement | Yes |
| 9 | REQ-IDs and SEQ-IDs unique and sequential within their `3.N` | Yes |
| 10 | Every REQ uses "The system shall..." phrasing | Yes |
| 11 | §4.0 covers Performance/SLA, Security, Data Retention, Cost | Yes |
| 12 | Appendices A, B, C, D all present — "None" stated explicitly where empty | Yes |
| 13 | Every abbreviation used in the body is defined in Appendix A | Yes |
| 14 | Every externally-sourced claim carries an Appendix B citation | Yes |
| 15 | Every diagram has its editable source in Appendix C | Yes |
| 16 | At least one `BusinessObjective.*` term named | Yes |
| 17 | At least one Workflow ID named | Yes |
| 18 | At least one Security policy term cited (SEC-POL-* · SEC-STD-* · SEC-RB-* · SEC-SOP-*) | Yes |
| 19 | SSQS composite ≥ 3.5 and all four dimensions ≥ 3 | Yes |
| 20 | Handoff block present with all fields populated | Yes |
| 21 | Review pass offered before finalising (OVR-13) | Yes |

---

## Tone and output guidance

- Section 1 (Overall Description): written for architecture and leadership —
  sets context, not detail
- Section 2 (Interfaces): written for engineers integrating with the system —
  precise names, versions, protocols
- Section 3 (Features): written for engineers building the system and testers
  verifying it — every REQ must be testable
- Section 4 (NFRs): quantified targets — P-percentile latency, availability
  percentage, retention days, cost ceiling
- Canonical terms only: domain IDs, workflow IDs, PRISM tier labels
  (L0 Raw · L1 Standardised · L2 Normalised/GCS Hive · L3 Certified/BigQuery)
- dbt is never referenced — all L0→L3 transformations run via Temporal sagas
- TBD used honestly — every TBD gets an owner and a resolution path
- REQ table: two columns only, "The system shall..." phrasing, no Status column
- SSQS score appears in both the Introduction and the Handoff block
- Short sentences. Numbered and sub-numbered lists in place of prose wherever a
  list carries the same meaning (OVR-18)
- Cite a reference whenever a claim rests on one — [R1], [R2] against Appendix B.
  An uncited external assertion is a gap, not a style choice (OVR-17)
- When published across pages, every page title carries its number —
  `1.0 Overall Description`, `3.1 <Feature>`, `Appendix B — References` (OVR-19)
- Publishing is approval-gated (PVR-08). Produce the .md, let the author read it,
  publish only on explicit approval
