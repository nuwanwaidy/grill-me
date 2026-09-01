<!-- AUTO-GENERATED — DO NOT EDIT MANUALLY -->
<!-- Source: madgicx-governance-hub canonical/ and data/ directories -->
<!-- Generated: 2026-08-26 13:11 UTC -->
<!-- Commit: 1a7082f890275c37d67b39ba94ba7149278663a6 -->
<!-- Glossary: v0.4 | Domains: v0.3 -->

# Madgicx Governance Canonical

This document is the single grounding context for `grill-me-engdocs`.
Every initiative brief, epic, feature spec, and PRD must align to the
terminology, value streams, and architecture documented here.

Generated deterministically from:
- `canonical/business/business.yaml` (v0.4)
- `data/domains/domains.yaml` (v0.3)
- `data/assets/assets.yaml`
- `data/tags/technical_tags.yaml`
- `data/tags/policy_tags.yaml`


## AI & Data Vision

> Empower social media marketers with trusted AI and data intelligence that improves advertising performance, accelerates decisions, and drives measurable business growth. This vision is inclusive of both external users (CustomerX) and internal teams (OperX). TrustX is the governed AI and Data foundation that makes both possible — invisible when working well, catastrophic when absent.

*Covers: CustomerX, OperX, TrustX*

### Strategic Delivery Model
Scaled Agile Framework (SAFe) value stream thinking is the strategic delivery model for Madgicx. SAFe value streams define the sequence of steps that deliver value to a specific stakeholder. Three distinct value streams — CustomerX, OperX, TrustX — and six associated business goals drive the platform vision. SAFe thinking enables Madgicx to deliver the right value faster, with fewer delays, better quality, and clearer business accountability.

*Principle: right value faster fewer delays better quality clearer accountability*

### Capability Areas — The 3 As
Three capability areas — the 3 As — that value streams inherit as a combination of Activation, Awareness, and Adaptive capabilities. Activation: capabilities that directly execute value for the user — actions, automations, and interventions. Awareness: capabilities that surface insights, signals, an

- **Activation:** direct execution actions automations interventions
- **Awareness:** insights signals intelligence dashboards alerts recommendations
- **Adaptive:** ml models feedback loops continuous optimisation

### Stakeholder Alignment Matrix

| Value Stream | Stakeholders | Business Goals |
|---|---|---|
| CustomerX | media buyers, agency operators, performance marketers | CustomerRetention, RevenueGrowth, ProcessOptimisation |
| OperX | engineering, product, data, customer success, operations | OperationalEfficiency, ProcessOptimisation, RiskMitigation |
| TrustX | all | QualityOfService, RiskMitigation |

> **Gate rule:** every brief must declare value stream and stakeholder group.


## Architecture Rules

These rules are invariants. Violation is a hard stop in any review.

1. `CustomerX`, `OperX`, `TrustX` are **value stream labels only** — they never
   appear in BigQuery dataset names or table names.
2. `assets.yaml` contains only real, confirmed BigQuery tables. No placeholders. Source: `data/assets/assets.yaml`.
3. **L0 raw is excluded from governed scope.** Lineage starts at L1.
   All L1 tables carry `upstream_urns: []`.
4. All transformations L0→L3 are executed via **Temporal sagas** (PRISM Fetcher).
   No dbt references anywhere in the platform.
5. All tag names must be verified against `technical_tags.yaml` and `policy_tags.yaml`
   before use. Unknown tags are a validation error.
6. All glossary term references must use dot-notation paths verified against
   `canonical/business/business.yaml` (e.g. `DataSources.MetaAdsAPI`, `Workflows.BudgetManagement`).
7. **DataHub storage tiers:** L1 Standardised (GCS), L2 Normalised/Hive-partitioned
   (GCS), L3 Certified (BigQuery).
8. Temporal is **excluded from DataHub emission** — PRISM sagas write rows to
   BigQuery only.
9. TrustX is not a value stream beside the others — it is the governed base that
   CustomerX and OperX both run on.
10. `grill-me-engdocs` docs must reference at least one `BusinessGoals` term,
    one `ValueStreams` term, and one `Workflows` term per initiative.
11. Any document asserting a **control loop** must cite a `ControlLoops` term
    (`CL1`–`CL9`) that it can actually sense. Claiming all nine is not a sensing
    claim. Governance documents declare this via the `applies_to_loops` property.
12. A clause describing target rather than current operational state must say so
    inline and name the blocking gap. An unannotated aspirational control is a
    governance defect, not a roadmap entry.


## Platform Capabilities

Reference PLAT-CAP IDs in initiative briefs when a capability is in scope.

### Orchestration

- **PLAT-CAP-01 AgentForge** ⚑ TrustX — PLAT-CAP-01. Multi-step AI agent orchestration — sequencing, memory, and compound workflows. The runtime that executes θCortex AI agents. Manages prom…
- **PLAT-CAP-02 TemporalOrchestration** — PLAT-CAP-02. Durable workflow execution — long-running, retryable, stateful process pipelines. Powers PRISM sagas (L0→L3 ingestion workflows). Handles…
- **PLAT-CAP-03 KongAPIGateway** — PLAT-CAP-03. API traffic management, authentication, and rate limiting between Madgicx services and external providers. Enforces per-service rate limi…
- **PLAT-CAP-04 MCPTool** — PLAT-CAP-04. Model Context Protocol tool. Connects Claude to live Madgicx or third-party data at runtime during agent execution. Enables agents to rea…
- **PLAT-CAP-05 Fetcher** — PLAT-CAP-05. Structured ingestion framework implementing the L0→L3 pipeline — raw API landing through domain-modelled certified output. Each source ha…
- **PLAT-CAP-06 ActionExecutor** ⚑ TrustX — PLAT-CAP-06. Carries out approved ad actions — pauses, budget changes, bid adjustments, and launches — against the ad platform API with a full audit t…
- **PLAT-CAP-07 DataFabric** — PLAT-CAP-07. Semantic integration layer wiring data sources to governed domain outputs. Implemented via DataHub as the metadata and lineage backbone —…
- **PLAT-CAP-08 CDC** — PLAT-CAP-08. Real-time row-level change streaming from operational databases via Debezium. Captures inserts, updates, and deletes as structured Avro e…
- **PLAT-CAP-09 ReverseETL** — PLAT-CAP-09. Syncs warehouse outputs back to operational tools — CRM, ad platforms, and support systems. Enables warehouse- derived segments and score…

### AIIntelligence

- **PLAT-CAP-10 AICopilot** — PLAT-CAP-10. User-facing conversational AI — natural language query and recommendation. The CustomerX Chat with Data workflow surface. Runs on an appr…
- **PLAT-CAP-11 ClaudeSkills** — PLAT-CAP-11. Structured prompt playbooks — documentation and structured output generation. Skills encode governance rules, output formats, and domain …
- **PLAT-CAP-12 PredictiveModels** — PLAT-CAP-12. Trained predictive and classification models. Covers fatigue scoring, churn prediction, bid optimisation, and signal detection. Consume f…
- **PLAT-CAP-13 PrescriptiveModels** — PLAT-CAP-13. Optimisation models that recommend or autonomously execute the best next action — budget reallocation, bid adjustment, audience expansion…
- **PLAT-CAP-14 DescriptiveModels** — PLAT-CAP-14. Summarise what has happened — aggregating performance history, spend patterns, and engagement trends into interpretable metrics and basel…
- **PLAT-CAP-15 DiagnosticModels** — PLAT-CAP-15. Identify why something happened — root cause analysis, anomaly attribution, and correlation detection across campaign, creative, audience…
- **PLAT-CAP-16 LangfuseTracing** ⚑ TrustX — PLAT-CAP-16. AI observability — traces, evaluations, latency, and quality monitoring per agent run. Every AgentForge execution produces a Langfuse tra…
- **PLAT-CAP-29 KnowledgeRetrieval** — PLAT-CAP-29. Retrieval-augmented generation over internal documentation, code, and governance content — chunking, embedding, vector indexing, and sema…
- **PLAT-CAP-30 AIEvaluation** ⚑ TrustX — PLAT-CAP-30. Scoring, validation, and guardrail enforcement on AI outputs — offline evaluation of prompt and model changes before release, and online …

### DataStorage

- **PLAT-CAP-17 DataWarehouse** — PLAT-CAP-17. Central historical store in BigQuery — ML training, trend analysis, and heavy aggregation. Holds L3-certified, partitioned, clustered dat…
- **PLAT-CAP-18 DataMart** — PLAT-CAP-18. Subdomain-scoped query-optimised store for reporting, dashboards, and analytical steps. Implemented as BigQuery materialised views or pur…
- **PLAT-CAP-19 FeatureStore** — PLAT-CAP-19. Curated ML-ready feature sets — serves low-latency features to models at inference time and point-in-time correct features for training. …
- **PLAT-CAP-20 SemanticLayer** — PLAT-CAP-20. Consistent business metric definitions across all consumers — single authoritative definition of ROAS, MRR, CAC, and all other KPIs. Prev…

### Governance

- **PLAT-CAP-21 DataHubGovernance** — PLAT-CAP-21. Metadata catalogue, lineage, ownership, and policy enforcement. DataHub OSS 0.13.1 is the governance backbone — every dataset, canonical …
- **PLAT-CAP-22 DataQualityEngine** — PLAT-CAP-22. Automated schema, freshness, and anomaly checks on pipeline outputs. Runs after each L2→L3 promotion step. Checks: schema drift, null rat…
- **PLAT-CAP-23 PolicyTagEnforcement** — PLAT-CAP-23. Runtime access control tied to DataHub policy tag classifications. Sensitivity and PII tags applied in DataHub propagate to BigQuery IAM …
- **PLAT-CAP-31 AdminControlPlane** ⚑ TrustX — PLAT-CAP-31. Operator surface for administering the platform itself — provisioning and revoking access, managing agent registration and autonomy level…

### Serving

- **PLAT-CAP-24 SupersetAnalytics** — PLAT-CAP-24. Self-serve BI, dashboards, and alert threshold configuration via Apache Superset. Consumes from the Data Mart layer. Internal-facing — us…
- **PLAT-CAP-25 FEWidget** — PLAT-CAP-25. Frontend UI component that surfaces data or triggers a user-confirm action within the Madgicx product. Consumes from the Data API or dire…
- **PLAT-CAP-26 DataAPI** — PLAT-CAP-26. Programmatic access layer exposing domain data as versioned REST or GraphQL endpoints. Consumed by FE widgets, third-party integrations, …
- **PLAT-CAP-27 AlertingAndNotification** — PLAT-CAP-27. Threshold-based and anomaly-driven alerts delivered to users or downstream systems. Consumes signals from the SignalsAndAlerts domain. Ro…
- **PLAT-CAP-28 Omnichannel** — PLAT-CAP-28. Unified delivery of alerts, insights, and recommendations across all customer touchpoints — in-app, email, SMS, and ad platform notificat…


## Data Warehouse Architecture

BigQuery dataset naming: `<value_stream>_<layer>`. All three value streams have a warehouse dataset.

### CustomerXWarehouse
The CustomerX value stream warehouse — the primary analytical store for all external-facing product data. Contains all ad performance, ecommerce, creative, audience, attribution, and signals data used by the 14 CustomerX workflows. Segmented into sub…

- **AccountIntelligence** (`customerx_warehouse.account_intelligence`) — Subdomain: account-level intelligence combining static and dynamic data. Static layer: account details, industry classif…
- **AudienceInsights** (`customerx_warehouse.audience_insights`) — Subdomain: audience composition, overlap, and performance data. Covers custom audience sizes, lookalike similarity distr…
- **AlertsAndAnomalies** (`customerx_warehouse.alerts_and_anomalies`) — Subdomain: alert history and anomaly detection outputs. Stores threshold breach events, anomaly signals, SLA breach reco…
- **ActivityInsights** (`customerx_warehouse.activity_insights`) — Subdomain: user and platform activity analytics derived from the Madgicx Activity Logs source. Covers feature adoption, …
- **BudgetAndPacing** (`customerx_warehouse.budget_and_pacing`) — Subdomain: budget allocation, daily pacing, and spend velocity data. Tracks budget utilisation rates, pacing deviation f…
- **AttributionAndConversion** (`customerx_warehouse.attribution_and_conversion`) — Subdomain: conversion attribution data across all platforms and models. Holds click-through and view-through conversion …
- **CompetitorIntelligence** (`customerx_warehouse.competitor_intelligence`) — Subdomain: competitive intelligence derived from the Madgicx Auxiliary Ad Data source. Covers competitor ad creative ana…
- **WebAppAnalytics** (`customerx_warehouse.web_app_analytics`) — Subdomain: website and app user behaviour data from GA4 BigQuery export. Covers session events, traffic sources, user en…
- **ProductCatalogAndInventory** (`customerx_warehouse.product_catalog_and_inventory`) — Subdomain: Shopify product catalogue and inventory data. Covers product IDs, titles, variants, pricing, inventory levels…
- **FirmographicAndIntent** (`customerx_warehouse.firmographic_technographic_intent`) — Subdomain: firmographic, technographic, and intent signal data enriching ad account and customer profiles. Covers indust…
- **Metadata** (`customerx_warehouse.metadata`) — Subdomain: platform metadata and configuration reference data. Covers DataHub entity metadata snapshots, pipeline config…
- **ABTestingAndExperiments** (`customerx_warehouse.ab_testing_and_experiments`) — Subdomain: A/B test assignment, variant performance, and experiment result data. Covers test configurations, traffic spl…
- **ExternalFactors** (`customerx_warehouse.external_factors`) — Subdomain: external market signals that contextualise ad performance — seasonality indices, public holidays by market, e…
- **CustomerCRMAndRevenue** (`customerx_warehouse.customer_crm_and_revenue`) — Subdomain: customer identity, purchase history, and revenue data combining Shopify customer records, Klaviyo engagement …

### OperXWarehouse
The OperX value stream warehouse — holds internal operational and engineering data supporting Madgicx teams. Covers engineering documentation metadata, execution ticket analytics, OKR tracking data, and OperX workflow outputs. Smaller in volume than …

- **EngineeringOps** (`operx_warehouse.engineering_ops`) — Subdomain: engineering operations data — documentation metadata, code review patterns, deployment frequency, and inciden…

### TrustXWarehouse
The TrustX value stream warehouse — holds governance, quality, observability, and compliance data. Not customer-facing ad performance data. Covers Data Quality Engine outputs, OTEL traces, CDC event archives, pipeline performance metrics, audit trail…

- **DataQualityResults** (`trustx_warehouse.data_quality_results`) — Subdomain: outputs from the Data Quality Engine (PLAT-CAP-22). Stores per-pipeline DQ check results — schema validation …
- **PipelinePerformance** (`trustx_warehouse.pipeline_performance`) — Subdomain: ingestion pipeline health and performance metrics. Covers Temporal workflow execution times, Fetcher run dura…
- **AuditAndCompliance** (`trustx_warehouse.audit_and_compliance`) — Subdomain: immutable audit trail records for compliance and governance reporting. Covers ad action execution records (in…
- **OTELTraces** (`trustx_warehouse.otel_traces`) — Subdomain: OpenTelemetry infrastructure traces covering service latency, error rates, and distributed tracing across the…

### CustomerXMart
The CustomerX Data Mart — subdomain-scoped BigQuery materialised views and purpose-built tables derived from customerx_warehouse. Optimised for fast dashboard and API queries. Serves Superset, FE widgets, and the Data API. Not ML-specific — for ML fe…

- **AdPerformanceMart** (`customerx_mart.`) — Materialised view layer for ad performance dashboards. Pre-aggregates daily and weekly campaign, ad set, and ad metrics …
- **CustomerRevenueMart** (`customerx_mart.`) — Materialised view layer for customer revenue and CLV reporting. Pre-joins Shopify order data with ad attribution records…

### CustomerXFeatureStore
The CustomerX Feature Store — curated ML-ready feature sets serving low-latency features to predictive and prescriptive models at inference time, and point-in-time correct features for model training. Carries feature versioning and valid_at timestamp…

- **AccountPerformanceFeatures** (`customerx_features.`) — Feature set: account-level performance signals for churn prediction and bid optimisation models. Covers rolling 7d/30d/9…
- **CreativeFatigueFeatures** (`customerx_features.`) — Feature set: creative-level fatigue signals for the fatigue scoring model. Covers frequency progression, CTR decay rate …


## Data Sources

Canonical catalogue of all external and internal sources.

**MetaAdsAPI** `ACTIVE` ⚑ TrustX enforcement point
Domain: `social_marketing__ad_performance`
Data directly from Meta's advertising platforms (Facebook and Instagram) via the Marketing API. Covers campaign performance metrics (spend, impressions, clicks, conversions), ad creative details, audi…

**MadgicxAuxiliaryAdData** `ACTIVE`
Domain: `social_marketing__ad_performance`
Proprietary data gathered from external sources outside official APIs. Covers competitor ads, offers, product catalogues, and landing pages collected by scanning Meta's Ad Library and other public web…

**GoogleAdsAPI** `ACTIVE`
Domain: `social_marketing__ad_performance`
Data imported from Google's advertising platforms (Search, Display, YouTube) via the Google Ads API. Includes clicks, cost, conversions, impression share, and quality score at campaign, ad group, and …

**GoogleAnalyticsGA4** `ACTIVE`
Domain: `social_marketing__ad_performance`
Website user behaviour and conversion data via GA4 BigQuery export. Provides traffic sources, user engagement (session duration, pages per session), and e-commerce events (revenue, product performance…

**ShopifySource** `ACTIVE`
Domain: `social_marketing__ecommerce`
Direct connection to client Shopify stores pulling product, customer, and order data — product IDs, titles, prices, inventory levels, customer purchase history, and order values. Critical for e-commer…

**KlaviyoSource** `DEFERRED`
Domain: `social_marketing__ecommerce`
Connection to client Klaviyo accounts providing email and SMS marketing performance, customer segments, and lifecycle stages. Key metrics: open rates, click-through rates, conversion revenue, and cust…

**TikTokAdsAPI** `ACTIVE`
Domain: `social_marketing__ad_performance`
API-led connection to TikTok Ads Manager pulling campaign, ad group, and ad performance data — impressions, clicks, spend, conversions, and TikTok-specific signals including video views and completion…

**MadgicxActivityLogs** `ACTIVE` ⚑ TrustX enforcement point
Domain: `activity_logs__ad_action_execution, activity_logs__prism_pipeline_activity`
Internal PostgreSQL production database — the product's own operational database and the largest data input at approximately 906 million rows across 100 tables in 12 product domains. Key tables: authe…

**IntercomSource** `ACTIVE`
Domain: `customer_success__support`
Customer support data from Intercom covering contacts, conversations, and companies. Core tables: conversations (254,401 with 3,322,876 inner messages via conversation_parts), contacts (179,001). Ware…

**LangfuseSource** `DEFERRED` ⚑ TrustX enforcement point
Domain: `activity_logs__ai_langfuse_traces`
AI agent tracing and evaluation platform. Planned to provide full AgentTrace records per θCortex agent run — prompt inputs, model outputs, tool calls, latency, token usage, and evaluation scores. Trus…

**ClickUpSource** `DEFERRED`
Domain: `operations__execution_tickets`
Support tickets and feature requests from ClickUp. Planned to provide execution ticket data linking operational decisions to delivery outcomes. Deferred — credentials not yet landed. Post-cutover addi…


## Value Streams

### CustomerX
**Type:** external | **Status:** defined
**Users:** Media buyers, agency operators, performance marketers
**Primary objectives:** CustomerRetention, RevenueGrowth, ProcessOptimisation
**Success measures:** retention_rate, time_to_value_onboarding, daily_active_usage, roas_improvement_attributable, nps, negative_churn_account_expansion
**QoS-critical workflows:** `chatwdata, reporting, budget, tracking`

The Customer Experience Value Stream. The external-facing product surface — every workflow a media buyer touches to manage, optimise, and scale their advertising performance. Comprises all 14 primary product workflows. Success is measured by customer retention, daily active usage, measurable ROAS improvement, and account expansion (negative churn). Primary objectives: Customer Retention, Revenue Growth, Process Optimisation.

**Workflows:** Onboarding, ChatWithData, MakingAds, AdQueueManagement, CreativeAnalysis, ScalingAndExpanding, BudgetManagement, AICommenter, CreatingCampaigns, Reporting, TrackingAndAttribution, DataClassification, AdAccountRestructuring

### OperX
**Type:** internal | **Status:** emerging
**Users:** Engineering, product, data, customer success, operations teams
**Primary objectives:** OperationalEfficiency, ProcessOptimisation, RiskMitigation
**Success measures:** manual_effort_reduction, knowledge_accessibility, process_consistency, engineering_velocity, internal_onboarding_time

The Operational Excellence Value Stream. The internal-facing product surface — every AI & Data product that makes Madgicx teams more effective, consistent, and scalable in how they build and operate the platform. Currently emerging — Engineering Documentation Management (engdocs) is the first defined OperX workflow. Primary objectives: Operational Efficiency, Process Optimisation, Risk Mitigation.

**Workflows:** EngineeringDocumentation, MadgicxBI

### TrustX
**Type:** foundational | **Status:** active
**Users:** All — serves CustomerX and OperX equally

The Trusted AI & Data Foundation. Not a value stream beside the others — TrustX is the governed base that CustomerX and OperX both run on. It is the cross-cutting quality contract covering: trusted data (governed pipelines, freshness SLAs, lineage), trusted AI (agent auditability, explainability, hallucination controls), process governance (DataHub catalogue, CODEOWNERS, GitOps), and compliance (GDPR, CCPA, data classification). QoS is where TrustX and CustomerX meet — it is the measurable expression of trust experienced by the customer.

**Trust contracts:** data_trust, ai_trust, process_governance, compliance
- *Data Trust:* governed_pipelines, freshness_SLAs, lineage, domain_ownership
- *AI Trust:* agent_auditability, explainability, hallucination_controls, langfuse_tracing
- *Process Governance:* datahub_catalogue, CODEOWNERS, gitops, initiative_lifecycle
- *Compliance:* GDPR, CCPA, data_classification, retention_tiers

**Workflows:** TrackingAndAttribution, DataClassification, ActivityLog, CL1, CL3, CL5, CL6, CL9


## Business Goals

Every initiative must connect to at least one goal. Equal weighting — no objective outranks another. Top-3 ranking per brief reflects relative fit, not absolute priority.

**1. OperationalEfficiency**
Ensure the right information reaches the right people at the right time — enabling informed decisions that reduce waste, accelerate workflows, and maximise resource utilisation across all business functions. Signal questions: Does this reduce manual effort or cognitive load? Does it give people better context to make faster, better decisions? Does it eliminate a recurring bottleneck?
> *Signal: Does this reduce manual effort or cognitive load? Does it give people better context to make faster decisions? Does it eliminate a recurring bottleneck?*
*Primary signals: manual_effort_reduction, decision_speed, bottleneck_elimination*

**2. ProcessOptimisation**
Continuously refine workflows based on data-driven insights — analysing performance metrics, identifying bottlenecks, automating repetitive tasks, and standardising best practices. Improvement cycles are informed by both internal metrics and customer feedback. Signal questions: Does this create a more scalable, repeatable process? Does it replace a manual step with a governed, automated one? Does it produce metrics that enable further improvement?
> *Signal: Does this create a more scalable, repeatable process? Does it replace a manual step with a governed, automated one? Does it produce metrics that enable further improvement?*
*Primary signals: scalability, automation_coverage, improvement_metrics*

**3. CustomerRetention**
Build a product customers love to interact with daily — one that fits seamlessly into their workflows and delivers measurable performance improvements. Retention is won by proving tangible ROI and becoming indispensable to customer success. The goal is not just high retention but negative churn through account expansion.
> *Signal: Does this make the product stickier? Does it help users prove value? Does it reduce friction at a known drop-off point?*
*Primary signals: product_stickiness, roi_demonstration, churn_reduction*

**4. RevenueGrowth**
Revenue growth extends beyond retention. Data science supports product marketing by exposing key tools and insights as value-add features — free value that hooks customers into the paid ecosystem. Data capabilities enable upsell identification, pricing optimisation, and premium-tier justification.
> *Signal: Does this create a monetisable capability? Does it support trial-to-paid conversion? Does it enable a data-driven pricing decision?*
*Primary signals: upsell_triggers, conversion_rate, monetisable_capabilities*

**5. RiskMitigation**
Eliminate single-platform dependencies (e.g. Meta), build a fluid and adaptable product architecture, and maintain feedback loops that provide a pulse on industry trends, customer needs, and emerging risks. Proactive over reactive.
> *Signal: Does this reduce platform, vendor, or person dependency? Does it add an earlier feedback loop? Does it increase architectural flexibility?*
*Primary signals: platform_diversification, feedback_loops, architectural_flexibility*

**6. QualityOfService**
Consistent, reliable data, intelligence, and platform performance — 24/7. This covers system uptime, data accuracy, algorithmic reliability, and platform responsiveness at every customer touchpoint. QoS is the service contract of the CustomerX value stream — the 14 workflows deliver value only as reliably as the TrustX foundation guarantees underneath them.
> *Signal: Does this improve reliability, accuracy, or latency of something users depend on? Does it reduce the blast radius of a failure?*
*Primary signals: uptime, data_accuracy, observability, blast_radius_reduction*


## Workflows

### CustomerX

**Onboarding** `[onboarding]`
Onboarding Madgicx Users [onboarding]. Analyses and profiles new accounts to understand business model, validates tracking setup, establishes performance baselines, and identifies optimal account strategies. Value stream: CustomerX. Top objectives: Process Optimisation, Customer Retention, Revenue Growth.
*Objectives: ProcessOptimisation, CustomerRetention, RevenueGrowth*

**ChatWithData** `[chatwdata]` ⚠ QoS-critical ↔ horizontal
Chat with Data [chatwdata]. Universal conversational co-pilot for querying advertising performance, executing account actions, generating custom analyses, troubleshooting issues, and building automations — all through natural language. Horizontal workflow serving every other workflow. QoS-critical: any data failure surfaces here first. Value stream: CustomerX. Top objectives: Process Optimisation, Operational Efficiency, Risk Mitigation.
*Objectives: ProcessOptimisation, OperationalEfficiency, RiskMitigation*

**MakingAds** `[makeads]`
Making Ads with AI [makeads]. Generates creative variants, copy variations, and platform-optimised formats using AI based on brand guidelines and winning patterns. Value stream: CustomerX. Top objectives: Process Optimisation, Operational Efficiency, Customer Retention.
*Objectives: ProcessOptimisation, OperationalEfficiency, CustomerRetention*
*Depends on: `classification, creatives`*

**AdQueueManagement** `[adqueue]`
Ad Queue Management [adqueue]. Manages the pipeline of ads waiting to launch, schedules creative rotations, handles approvals, and coordinates pause/resume operations. Value stream: CustomerX. Top objectives: Process Optimisation, Operational Efficiency, Customer Retention.
*Objectives: ProcessOptimisation, OperationalEfficiency, CustomerRetention*
*Depends on: `makeads, campaigns`*

**CreativeAnalysis** `[creatives]`
Creative Analysis [creatives]. Detects creative fatigue, identifies winning elements, monitors competitive strategies, and analyses performance patterns across creative assets. Value stream: CustomerX. Top objectives: Operational Efficiency, Customer Retention, Revenue Growth.
*Objectives: OperationalEfficiency, CustomerRetention, RevenueGrowth*
*Depends on: `classification`*

**ScalingAndExpanding** `[scaling]` ⚠ QoS-high
Scaling and Expanding [scaling]. Identifies and scales winning campaigns, expands to new geographies and audiences, detects saturation, and manages creative resurrection. QoS-critical: scaling on stale data causes wasted spend. Value stream: CustomerX. Top objectives: Risk Mitigation, Operational Efficiency, Revenue Growth.
*Objectives: RiskMitigation, OperationalEfficiency, RevenueGrowth*
*Depends on: `creatives, tracking`*

**BudgetManagement** `[budget]` ⚠ QoS-critical
Budget Management [budget]. Optimises daily budget pacing, implements margin-based bidding, prevents exhaustion, redistributes underutilised budgets, and manages multi-account allocation. QoS-critical: financial decisions on bad data cause direct measurable customer loss. Value stream: CustomerX. Top objectives: Process Optimisation, Risk Mitigation, Customer Retention.
*Objectives: ProcessOptimisation, RiskMitigation, CustomerRetention*
*Depends on: `tracking, campaigns`*

**AICommenter** `[commenter]`
AI Commenter [commenter]. Automatically responds to ad comments, moderates harmful content, and extracts customer feedback and insights from comment sections. Value stream: CustomerX. Top objectives: Operational Efficiency, Customer Retention, Revenue Growth.
*Objectives: OperationalEfficiency, CustomerRetention, RevenueGrowth*
*Depends on: `creatives`*

**CreatingCampaigns** `[campaigns]`
Creating Campaigns [campaigns]. Builds optimal campaign structures, configures audiences and delivery settings, launches with proven creatives, and clones successful setups. Value stream: CustomerX. Top objectives: Process Optimisation, Risk Mitigation, Revenue Growth.
*Objectives: ProcessOptimisation, RiskMitigation, RevenueGrowth*
*Depends on: `classification, budget`*

**Reporting** `[reporting]` ⚠ QoS-critical
Reporting [reporting]. Generates executive summaries, builds custom dashboards, creates attribution reports, and provides cross-channel performance comparisons. QoS-critical: stale or inaccurate data produces misleading reports causing direct trust risk. Value stream: CustomerX. Top objectives: Process Optimisation, Risk Mitigation, Customer Retention.
*Objectives: ProcessOptimisation, RiskMitigation, CustomerRetention*
*Depends on: `tracking`*

**TrackingAndAttribution** `[tracking]` ⚑ TrustX enforcement point ⚠ QoS-critical
Tracking and Attribution [tracking]. Validates pixel implementation, optimises attribution windows, reconciles platform discrepancies, and ensures accurate conversion tracking. Foundation for all performance data — failure cascades into every downstream workflow. TrustX enforcement point. Value stream: CustomerX with TrustX responsibility. Top objectives: Risk Mitigation, Process Optimisation, Customer Retention.
*Objectives: RiskMitigation, ProcessOptimisation, CustomerRetention*

**DataClassification** `[classification]` ⚑ TrustX enforcement point
Data Labeling and Classification [classification]. Tags campaigns by funnel stage, labels creative attributes and elements, classifies value propositions, and maintains performance tier classifications. TrustX enforcement point — enforces canonical terminology and consistent taxonomy. Value stream: CustomerX with TrustX responsibility. Top objectives: Operational Efficiency, Risk Mitigation, Customer Retention.
*Objectives: OperationalEfficiency, RiskMitigation, CustomerRetention*

**AdAccountRestructuring** `[restructuring]`
Ad Account Restructuring [restructuring]. Audits and reorganises campaign structure to align with business goals, consolidates fragmentation, implements proper naming conventions, and optimises campaign density. Value stream: CustomerX. Top objectives: Risk Mitigation, Customer Retention, Revenue Growth.
*Objectives: RiskMitigation, CustomerRetention, RevenueGrowth*
*Depends on: `campaigns, budget`*

**ActivityLog** `[activity]` ⚑ TrustX enforcement point ↔ horizontal
Activity Logs [activity]. The system memory and audit trail — tracks everything that happens and why. Provides the audit trail linking every platform change, AI decision, and automation event to its originating context. Horizontal workflow serving all other workflows. TrustX enforcement point. Value stream: CustomerX with TrustX responsibility. Top objectives: Process Optimisation, Operational Efficiency, Risk Mitigation.
*Objectives: ProcessOptimisation, OperationalEfficiency, RiskMitigation*

### OperX

**MadgicxBI** `[madgicxbi]` ⚠ QoS-critical
Madgicx Business Intelligence [madgicxbi]. Unified analytics layer providing cross-channel performance visibility, custom dashboard creation, attribution reporting, and executive-level summaries. Surfaces data from all connected ad platforms, Shopify, and Klaviyo in a single governed reporting surface. QoS-critical: stale or inaccurate data produces misleading reports causing direct trust risk. Value stream: OperX. Top objectives: Process Optimisation, Risk Mitigation, Customer Retention.
*Objectives: ProcessOptimisation, RiskMitigation, CustomerRetention*
*Depends on: `reporting, tracking`*

**EngineeringDocumentation** `[engdocs]`
Engineering Documentation Management [engdocs]. AI-governed documentation co-pilot that eliminates manual document authoring, maintains canonical skill and runbook files, and surfaces institutional knowledge on demand. The first defined OperX workflow — currently in definition. Value stream: OperX. Top objectives: Operational Efficiency, Process Optimisation, Risk Mitigation.
*Objectives: OperationalEfficiency, ProcessOptimisation, RiskMitigation*


## Control Loops

The nine Supervisory-MRAC observability loops that monitor Madgicx platform steady state. A Model Reference Adaptive Controller operating as a supervisory controller compares observed platform behaviour against a reference model and emits adaptation signals; each loop is one closed comparison over a distinct concern. Signal flows in one direction: eight sensor clusters emit into the Behavioral Signal Layer (certified, quality-validated, lineage-tracked L3 tables in the activity_logs domain), the controller reads that layer, and each loop raises a steady-state gap on its own concern. Loops are cross-cutting — they are referenced by security policies, PRISM certification gates, theta-Cortex automation, and MadgicxBI, and they span all three value streams, which is why they are homed here beside ValueStreams and Workflows rather than inside any one consuming family. A governance document declares which loops it senses via the applies_to_loops custom property; claiming all nine is not a sensing claim. Loop-to-workflow binding is incomplete for CL2, CL4, CL7 and CL8 — tracked as open gap OG-ALS-16, owned by the Data Platform Owner. The MRAC controller and the Behavioral Signal Layer are architecture rather than vocabulary and carry no terms of their own; the eight sensor clusters are modelled as SensorClusters terms because the sensor-to-loop edge must be referenceable.

### Loops

**CL-1 CL1**  
**Value stream:** TrustX  
**Sensor clusters:** C5  
**Alert channels:** signals_and_alerts__prism_pipeline_alerts, signals_and_alerts__cortex_data_quality_alerts  

Data trust and pipeline integrity. Senses whether certified data arrived complete, on time, and lineage-registered — pipeline throughput, quality validation outcomes, freshness against SLA, and stage-boundary registration across L1 to L2 to L3. A gap here invalidates every downstream loop, because every other loop reads the Behavioral Signal Layer this loop guards.

**CL-2 CL2**  
**Value stream:** CustomerX  
**Sensor clusters:** C1, C2  
**Alert channels:** signals_and_alerts__ad_performance_alerts  

Ad performance and creative health. Senses whether advertising outcomes and creative assets are behaving within expectation — spend, ROAS and click behaviour against benchmark, plus creative fatigue progression. Customer-facing rather than governance-facing: a gap here means the product is underperforming for a media buyer, not that a control has failed.

**CL-3 CL3**  
**Value stream:** TrustX  
**Sensor clusters:** C4  
**Alert channels:** none_yet  
**Open gap:** no_alert_channel  

Agent permission and boundary integrity. Senses whether AI agents are acting inside their declared authority — tool calls attempted against tool calls permitted, autonomy level observed against autonomy level granted, and boundary violations at the point of execution. The primary sensing loop for SEC-POL-P07 and the evalTools gate in SEC-STD-S11.

**CL-4 CL4**  
**Value stream:** OperX  
**Sensor clusters:** C8  
**Alert channels:** none_yet  
**Open gap:** no_alert_channel  

Release health and adoption outcomes. Senses whether shipped change is landing well — release health signals (NMRR, CSD, ORR) and downstream adoption of what was shipped. Governed by SEC-STD-S6 change management, which is the one security document that legitimately senses this loop.

**CL-5 CL5**  
**Value stream:** TrustX  
**Sensor clusters:** C7  
**Alert channels:** none_yet  
**Open gap:** no_alert_channel  

Security posture and incident response. Senses the security state of the platform and the effectiveness of response to it — detection coverage, incident detection and containment and recovery timings, and control drift. The dominant loop across the security canonical: 28 of 36 security terms sense it.

**CL-6 CL6**  
**Value stream:** TrustX  
**Sensor clusters:** none_yet  
**Alert channels:** none_yet  
**Open gap:** no_sensor_cluster_and_no_alert_channel  

Governance canonical integrity. Senses whether the governed vocabulary is internally consistent and whether every consumer is reading the current canonical — schema conformance of the generated document, drift between the canonical and its downstream copies, and staleness at the consumer. This repository is the loop: SEC-STD-S10 and the sync-canonical CI workflow are its enforcement point. It currently has no sensor cluster of its own, which is an unclosed architectural gap rather than an oversight in this definition.

**CL-7 CL7**  
**Value stream:** CustomerX  
**Sensor clusters:** none_yet  
**Alert channels:** none_yet  
**Open gap:** no_alert_channel  

Financial health and revenue anomaly. Senses subscription and revenue behaviour for anomaly — billing events, revenue movement against expectation, and classification of financial signal. Binds to a domain rather than to a product workflow: no finance or billing workflow exists among the sixteen, and that asymmetry is deliberate rather than a missing mapping.

**CL-8 CL8**  
**Value stream:** CustomerX  
**Sensor clusters:** C8  
**Alert channels:** none_yet  
**Open gap:** no_alert_channel  

Onboarding and first time-to-value. Senses whether new accounts reach first value and how quickly — onboarding progression, session behaviour through first-value milestones, and time-to-value against benchmark.

**CL-9 CL9**  
**Value stream:** TrustX  
**Sensor clusters:** C3  
**Alert channels:** signals_and_alerts__ai_langfuse_alerts  
**Open gap:** no_behavioural_baseline_OG_ALS_05  

Model and AI/ML integrity. Senses whether models and agents behave as they did at qualification — behavioural deviation from a pre-deployment baseline, output quality and evaluation scores, and autonomous decision rate. The >20% deviation threshold in SEC-POL-P05 is this loop, and it is currently inoperative: no behavioural baseline exists for any production AgentForge agent (OG-ALS-05).

### Sensor Clusters

The eight sensor clusters that emit into the Behavioral Signal Layer. Each cluster is a class of observed platform event; together they are the only input to the Supervisory-MRAC controller, so a cluster that stops emitting blinds every loop that reads it. Seven of the eight correspond one-to-one with an activity_logs sub-domain; the eighth, ad performance, is sourced from the social_marketing domain instead — the counts were never meant to match. Modelled as terms so the sensor-to-loop edge is referenceable from both directions.

- **C1 AdPerformance** — source: `social_marketing`, feeds: CL-2
- **C2 MediaBuyerBehaviour** — source: `activity_logs__ad_provider_activity_logs`, feeds: CL-2
- **C3 AIModelTraces** — source: `activity_logs__ai_langfuse_traces`, feeds: CL-9
- **C4 AgentExecution** — source: `activity_logs__ad_action_execution`, feeds: CL-3
- **C5 DataPipelineEvents** — source: `activity_logs__prism_pipeline_activity`, feeds: CL-1
- **C6 AutomationActivity** — source: `activity_logs__cortex_automation_activity`, feeds: none_yet
- **C7 OperationalActions** — source: `activity_logs__ops_action_execution`, feeds: CL-5
- **C8 UserSessions** — source: `activity_logs__fe_fullstory_traces`, feeds: CL-4, CL-8

## Workflow Dependency Map

Derived from each workflow's `depends_on` property — not hand-maintained.

### Independent (no upstream workflow)

- **ActivityLog** `[activity]`
- **ChatWithData** `[chatwdata]`
- **DataClassification** `[classification]`
- **EngineeringDocumentation** `[engdocs]`
- **Onboarding** `[onboarding]`
- **TrackingAndAttribution** `[tracking]`

### Dependent

- **AICommenter** `[commenter]` depends on `CreativeAnalysis`
- **AdAccountRestructuring** `[restructuring]` depends on `CreatingCampaigns`, `BudgetManagement`
- **AdQueueManagement** `[adqueue]` depends on `MakingAds`, `CreatingCampaigns`
- **BudgetManagement** `[budget]` depends on `TrackingAndAttribution`, `CreatingCampaigns`
- **CreatingCampaigns** `[campaigns]` depends on `DataClassification`, `BudgetManagement`
- **CreativeAnalysis** `[creatives]` depends on `DataClassification`
- **MadgicxBI** `[madgicxbi]` depends on `Reporting`, `TrackingAndAttribution`
- **MakingAds** `[makeads]` depends on `DataClassification`, `CreativeAnalysis`
- **Reporting** `[reporting]` depends on `TrackingAndAttribution`
- **ScalingAndExpanding** `[scaling]` depends on `CreativeAnalysis`, `TrackingAndAttribution`

## Initiative Lifecycle

The end-to-end progression of a strategic initiative from ideation through delivery. Stages: IDEATION -> PLANNING -> IN_PROGRESS -> REVIEW -> COMPLETED -> ARCHIVED. Each stage gate requires sign-off from the initiative owner before progression.

| Stage | Gate condition | Artefacts |
| --- | --- | --- |
| `IDEATION` | initiative_identified | default-brief |
| `PLANNING` | brief_approved | default-prd, default-epic, default-feature |
| `IN_PROGRESS` | prd_approved | default-user-story, default-tech-story |
| `REVIEW` | stories_completed | default-release-note |
| `COMPLETED` | release_reviewed | default-white-paper |
| `ARCHIVED` | — | — |

**Handoff chain:** brief→prd→epic+feature→user-story+tech-story→release-note→white-paper

## TrustX Trust Contract

The Trusted AI & Data Foundation. Not a value stream beside the others — TrustX is the governed base that CustomerX and OperX both run on. It is the cross-cutting quality contract covering: trusted data (governed pipelines, freshness SLAs, lineage), trusted AI (agent auditability, explainability, hallucination controls), process governance (DataHub catalogue, CODEOWNERS, GitOps), and compliance (GDPR, CCPA, data classification). QoS is where TrustX and CustomerX meet — it is the measurable expression of trust experienced by the customer.

- **Trusted data** — `governed_pipelines`, `freshness_SLAs`, `lineage`, `domain_ownership`
- **Trusted AI** — `agent_auditability`, `explainability`, `hallucination_controls`, `langfuse_tracing`
- **Process governance** — `datahub_catalogue`, `CODEOWNERS`, `gitops`, `initiative_lifecycle`
- **Compliance** — `GDPR`, `CCPA`, `data_classification`, `retention_tiers`

**Enforcement points:** `Workflows.TrackingAndAttribution`, `Workflows.DataClassification`, `Workflows.ActivityLog`, `ControlLoops.CL1`, `ControlLoops.CL3`, `ControlLoops.CL5`, `ControlLoops.CL6`, `ControlLoops.CL9`

## Security Incident Event Management

> Madgicx Tier 1–3 security and AI governance framework (P1–P7). Covers information security, risk management, access control, logging/monitoring/detection, incident response, and AI/agentic governance. Every AI agent action traceable through Langfuse must be auditable against at least one entry in this section. Applies to all nine observer-controller loops.

### Policies

Madgicx Tier 1 security and AI governance policies. Each term maps one-to-one onto a numbered Tier 1 policy in the live ClickUp framework — P1, P2, P4, P5, P6, P7. P3 (Data Protection Policy) is not yet authored and therefore has no term; its absence is deliberate, not an omission. Sub-sections of a policy are not modelled as separate terms — they are cited inline as, for example, SEC-POL-P06 §4.3. Every AI agent action, access decision, and incident response step at Madgicx must be traceable to a term in this node. Applies to all nine observer-controller loops.

#### InformationSecurityPolicy
**ID:** `SEC-POL-P01`  
**Applies to loops:** CL-1,CL-2,CL-3,CL-4,CL-5,CL-6,CL-7,CL-8,CL-9  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-241438  

P1 umbrella policy covering CIA triad (Confidentiality, Integrity, Availability) plus Accountability and AI Trustworthiness for all Madgicx systems. Every subordinate policy and standard derives its authority from P1, and no subordinate document may contradict it. Scope covers people (employees, contractors, consultants, and third-party vendors), systems, and data. Systems in scope: GCP infrastructure and services, Google Workspace, all SaaS platforms, internal applications and admin panels and APIs and databases, the BigQuery warehouse and DataHub lineage platform as designated critical information assets, end-user devices, internal AI agents and agentic workflows and model API integrations, and public-facing MCP servers (Facebook Ads MCP, Google Ads MCP, and any subsequently published server) which are explicitly in scope because they carry third-party customer data. Rather than enumerating vendors, P1 sets the standing rule that all SaaS tools are treated as in-scope and assumed to process Confidential information unless explicitly assessed and categorised otherwise; the authoritative tool estate is the Tools & Access List governed by SEC-STD-S3, and a formal tool audit is conducted periodically. AI and agentic risk is co-equal with general information security, not an extension of it. Defines the five AGT-RISK categories: 001 autonomous drift, 002 prompt injection, 003 goal misalignment, 004 multi-agent cascading failure, 005 agent boundary violation. Alert triage SLAs: CRITICAL=30 min, HIGH=2 hr, MEDIUM=8 hr, LOW=24 hr. Containment SLAs: CRITICAL=1 hr, HIGH=4 hr, MEDIUM=24 hr, LOW=72 hr. Vulnerability remediation SLAs are not restated here — P1 delegates them to SEC-STD-S1 §5, which is the single authority for those windows. Any confirmed or suspected customer data breach is automatically CRITICAL and triggers Security co-ownership regardless of origin; no employee, contractor, or vendor may conceal a suspected incident or delay reporting. Quarterly access reviews by system and data owners are logged in ClickUp. Maintains the Known Gaps register recording every clause that describes target rather than current operational state, reviewed quarterly. Owner: Sridar Balasubramaniam (Security); Co-owner: Indika Maligaspe (CIO). CEO approval required.

#### RiskManagementPolicy
**ID:** `SEC-POL-P02`  
**Applies to loops:** CL-3,CL-5,CL-9  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-241478  

P2 risk management framework governing how Madgicx identifies, scores, treats, and monitors information security and AI/agentic risks. Weighted scoring model (effective July 2026): (Likelihood × 0.30) + (Business Impact × 0.40) + (Exposure × 0.20) + (Detectability × 0.10), scale 1–10. Risk appetite: Critical (>8.0) = unacceptable, CEO notified within 24 hr; High (6.0–8.0) = CEO approval required; Medium (3.5–6.0) = documented treatment plan; Low (<3.5) = monitor. AGT-RISK register reviewed monthly by AI Risk Working Group, quarterly by AI Governance Council. Pre-deployment AGT-RISK assessment required for every AI agent before production.

#### AccessControlPolicy
**ID:** `SEC-POL-P04`  
**Applies to loops:** CL-3,CL-5  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-241498  

P4 identity and access governance policy. Principles: least privilege, RBAC, separation of duties, default deny, zero trust, accountability. Google Workspace is the primary Identity Provider (IdP). Every AI agent must have a dedicated GCP service account declared in permissions/ai/agents.yaml — no shared identities. MFA mandatory for GCP, Workspace, GitHub, ClickUp, Slack, Intercom, Stripe, Chargebee. JML controls: access provisioned before day one (Joiner), adjusted within 24 hr of role change (Mover), revoked immediately on departure (Leaver). Agent service accounts rotated within 24 hr of owner departure. Critical system access (GCP, GitHub, Workspace Super Admin) reviewed quarterly.

#### LoggingMonitoringDetectionPolicy
**ID:** `SEC-POL-P05`  
**Applies to loops:** CL-1,CL-3,CL-5,CL-9  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-241518  

P5 three-pillar policy: logging + monitoring + detection. ELK stack (Elasticsearch/Logstash/Kibana) is the SIEM; Langfuse is the AI interaction system of record for all agent prompts, tool invocations, and decision traces (PII redacted before ingestion). Mandatory log categories: identity/access, GCP platform, application/API, network/WAF, CI/CD, AI agent and MCP. Behavioral baseline required for all deployed agents — deviation >20% on autonomous decision rate, error rate, or tool invocation patterns triggers review. TARGET STATE — no behavioural baseline exists for any production AgentForge agent (blocked on OG-ALS-05, owner AI Risk WG, target Q3 2026), so CL-9 drift detection is inoperative and the >20% threshold has nothing to measure against. The requirement stands; the control is not yet live. Log retention: identity/access logs 12 months, security audit logs 24 months, AI interaction logs 90 days (operational) / 12 months (compliance audit). Owner: Sridar; Co-owner: Indika. Data platform owner (Nuwan) maintains the centralised OTEL/Logstash pipeline.

#### IncidentResponsePolicy
**ID:** `SEC-POL-P06`  
**Applies to loops:** CL-1,CL-3,CL-5,CL-9  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-241558  

P6 incident response policy aligned to NIST SP 800-61 six-phase lifecycle: Preparation → Detection & Analysis → Containment → Eradication → Recovery → Post-Incident Review. Severity tiers: Critical (active breach or AI agent causing live financial harm), High (confirmed incident, significant impact), Medium (suspected or limited scope), Low (minor violation). Customer data breach is automatically Critical regardless of initial scope assessment. Command authority: Security owner (Sri) = Incident Commander for all general incidents; AI Governance Council leads pure AGT-RISK incidents; Sri takes co-lead on any AGT-RISK incident where customer data breach is confirmed or suspected — GDPR clock (72 hr for Controller; DPA timeline for Processor) starts at that moment. Alert triage SLAs: CRITICAL=30 min, HIGH=2 hr, MEDIUM=8 hr, LOW=24 hr; containment begins CRITICAL=1 hr, HIGH=4 hr, MEDIUM=24 hr, LOW=72 hr. Every incident is assigned a category at declaration per §4.4 — category and severity together select the runbook and the notification tier. Twelve categories follow the NIST 800-61 attack-vector taxonomy plus two Madgicx additions (model theft, Shadow AI); each maps to a SecurityRunbooks term via its incident_category property, and four categories have no runbook yet (KG-P6-01). Tabletop exercises semi-annually; at least one AI/agentic scenario per year.

#### AIAgenticGovernancePolicy
**ID:** `SEC-POL-P07`  
**Applies to loops:** CL-3,CL-9  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-241538  

P7 governance framework for all Madgicx AI agents and agentic systems — internal tools, customer-facing product agents (campaign optimizer, bid optimization, AI Commenter), external MCP servers (Facebook Ads, Google Ads), and orchestration layers (AURORA, θCortex).

WHAT P7 OWNS. Autonomy levels: L1 advisory, L2 human-approved execution, L3 bounded autonomy, L4 full autonomy with monitoring (Low-risk only). Risk tiers: Low 1.0–3.5, Medium 3.5–6.5, High 6.5–10.0. Kill switch types: graceful stop (LangGraph Cancel() for ReAct agents) and hard stop (service account revocation plus MCP disablement for deterministic agents). AI Governance Council composition: CTO (Sponsor), Security owner, Head of Engineering, Head of Product, Head of Data. P7 is the single authority for each of these; no other document may restate them.

WHAT P7 DOES NOT OWN, AND MUST NOT RESTATE. The five AGT-RISK categories are defined in InformationSecurityPolicy (SEC-POL-P01) — cite the category ID. Risk scoring and register cadence belong to RiskManagementPolicy (SEC-POL-P02). The behavioural baseline and its >20% deviation threshold belong to LoggingMonitoringDetectionPolicy (SEC-POL-P05). Incident command authority belongs to IncidentResponsePolicy (SEC-POL-P06). The evalTools pre-dispatch gate belongs to MCPToolCallValidationStandard (SEC-STD-S11). Agent identity and service-account rules belong to AccessControlPolicy (SEC-POL-P04) and IAMProvisioningStandard (SEC-STD-S9).

AUTONOMY ENVELOPE — RULES OVER GOVERNED IDENTIFIERS. P7 does not restate the data taxonomy; it constrains agent authority by reference to it. Domain and sub-domain IDs come from data/domains/domains.yaml, policy tags from data/tags/policy_tags.yaml, owning groups from data/groups/groups.yaml. (1) An agent with write access to any asset tagged pii__DIRECT_IDENTIFIER or pii__FINANCIAL_SENSITIVE is capped at L2 and requires AI Governance Council approval before production; L3 and L4 are not available regardless of risk tier. (2) An agent operating on any asset tagged criticality__HIGH is capped at L3 and requires a named Agent Owner in the owning group. (3) An agent may read sub-domains outside its declared scope only where the asset is tagged sensitivity__INTERNAL_USE_ONLY or sensitivity__PUBLIC; anything tagged sensitivity__CONFIDENTIAL_OPERATIONAL or sensitivity__CONFIDENTIAL_SOURCE_SYSTEM requires the scope to be declared explicitly at registration. (4) Write authority is bounded by the owning group of the target domain: an agent may not write to a domain owned by a group other than the one its Agent Owner belongs to, without Council approval. (5) Executor-enforced envelope: where an agent changes an advertising parameter, the permitted change per action is bounded and enforced at the executor rather than at the agent — the bound is sensed from activity_logs__ad_action_execution, not asserted by the agent. The specific bound is not yet ratified and must not be cited as active until it is.

SENSING. P7 is sensed by ControlLoops.CL3 (agent permission and boundary integrity) and ControlLoops.CL9 (model and AI/ML integrity). It does not sense release health, ad performance, revenue, or onboarding — those loops belong to other documents.

REGISTRATION. Every agent must be registered before production deployment, carrying: autonomy level, risk tier, Agent Owner, declared domain and sub-domain scope, and the policy tags it may touch. TARGET STATE — the registry path named in earlier revisions of this policy (permissions/ai/agents.yaml) does not exist in madgicx-governance-hub, so the registration requirement is currently unbacked and cannot be evidenced.

TARGET STATE — KILL SWITCH. Not yet implemented (blocked on OG-ALS-09, owner MCP Endpoint Authority plus Security Owner, target Q4 2026); kill_switch_active_at is always NULL, so no kill-switch audit trail exists. The taxonomy above defines intended behaviour, not a control that can be exercised or evidenced today. The ClickUp Kill Switch Directory is a derived view of this clause, not an independent source, and must not diverge from it. There are exactly two types — the evalTools hard-fail gate in SEC-STD-S11 is NOT a third kill switch type. That gate blocks an MCP tool call before dispatch; a kill switch halts an agent already running. Do not merge the two mechanisms. In-flight Facebook and Google Ads MCP tool calls cannot be recalled once dispatched (known gap KG-P7-09) — this is the single statement of that gap; runbooks cite it rather than restating it.

### Runbooks

Step-by-step operational runbooks for responding to security incidents, data quality failures, and agentic AI boundary violations. Runbooks are the executable layer beneath policies — they tell the on-call engineer exactly what to do, in what order, and who to notify. Each runbook maps to one or more observer-controller loops and must reference the applicable policy (SEC-POL-*). All runbook actions must be documented in the ClickUp incident ticket in real time. Runbook selection is driven by the incident category assigned at declaration per SEC-POL-P06 §4.4: the incident_category property carries the category a runbook is the primary procedure for, and interim_category carries categories it covers provisionally until a dedicated runbook is authored (KG-P6-01). The ir_phase property places each runbook in the NIST SP 800-61 lifecycle — detection_analysis, containment, eradication, or recovery. Four categories have no runbook at all: malware, third_party_supply_chain, and the two Q4-scoped additions model_theft (AI layer covered by SEC-RB-011) and shadow_ai.

#### AgentKillSwitchRunbook
**ID:** `SEC-RB-002`  
**Applies to loops:** CL-3,CL-9  

Procedure for activating a kill switch on a rogue or boundary-violating AI agent. Graceful stop: invoke LangGraph Cancel() on the active run — halts new tool dispatches, allows in-flight Temporal activities to drain. Hard stop: revoke the agent service account via GCP IAM (Serhii/Indika) or disable the Kong MCP endpoint (Sri). Known gap KG-P7-09 applies — see SEC-POL-P07 for the statement; operationally: monitor platform dashboards for 15 minutes post-kill. Notify Lior/Yuval if ad spend is affected. Log incident in Langfuse trace. Kill switch activation authority is set by the risk-tier × switch-type matrix in SEC-POL-P07 §4.7, not by this runbook. WIP: no approved standalone runbook page exists yet — the live Kill Switch Directory is parked, so P7 §4.7 is the operative reference until one is authored. Applies to CL-3.

#### EvidenceCollectionRunbook
**ID:** `SEC-RB-003`  
**Applies to loops:** CL-5  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-242078  

Chain-of-custody procedure for capturing and storing incident evidence. Evidence must be preserved from the moment an incident is suspected — before containment where possible; if a containment action would destroy evidence, the Incident Commander documents the trade-off in the ClickUp ticket within 30 minutes. Storage: ClickUp incident ticket is primary (all evidence by default); Google Drive /Security/Incidents/YYYY/INC-YYYY-NNN/ is secondary for large or forensic files (packet captures, disk images, log exports) — SHA-256 hash required for all secondary artefacts. Access restricted to active response team. All evidence retained 3 years post-closure (GDPR + audit requirements). File naming convention: YYYY-MM-DD_HHMM_[source]-[description].

#### NetworkAttackContainmentRunbook
**ID:** `SEC-RB-004`  
**Applies to loops:** CL-5  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-244278  

Response procedure for confirmed or suspected unauthorised access to Madgicx GCP infrastructure or lateral movement across services. Trigger conditions: anomalous GCP audit log activity from unexpected principal/IP, SCC high/critical finding, GKE pod behaving abnormally, Cloud Armor logs showing sustained attack traffic reaching backends, lateral movement indicators. Key constraint: Madgicx runs Cloud Armor Standard tier — no adaptive protection or auto-mitigation. All containment actions are manual. Containment steps: block suspicious IPs at WAF/Cloud Armor, isolate compromised service accounts via IAM revocation (Serhii), review all IAM bindings in affected project, network-isolate impacted GKE nodes where evidence permits. Preserve GCP audit logs and SCC findings before any remediation. Escalate to Sri within 15 minutes of confirmation.

#### CustomerDataBreachRunbook
**ID:** `SEC-RB-005`  
**Applies to loops:** CL-1,CL-5  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-244258  

Response procedure for a confirmed or suspected breach of Madgicx customer personal data. Automatically Critical severity regardless of initial scope assessment. GDPR clock starts at awareness — when there is reasonable certainty personal data has been compromised. As Controller: notify EU supervisory authority within 72 hours (GDPR Art. 33). As Processor: notify affected customer (Controller) per applicable DPA timeline — Sri confirms DPA terms at incident declaration. Legal (Lior) activated immediately on confirmation of personal data involvement. No external communications without Incident Commander + CEO authorisation. Customer notification template (Processor and Controller versions) stored in jump kit. Sri leads investigation; Indika co-leads; Serhii provides technical support.

#### CredentialCompromiseRunbook
**ID:** `SEC-RB-006`  
**Applies to loops:** CL-3,CL-5  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-244218  

Response procedure for confirmed or suspected credential theft, account takeover, or credential stuffing. Immediate actions: revoke active sessions for the compromised identity, enforce MFA re-enrollment, rotate all API keys and OAuth tokens associated with the compromised account. For AI agent service accounts: revoke GCP service account and rotate all associated secrets within 24 hours. All secrets are stored in HashiCorp Vault — no hardcoded credentials exist to be manually invalidated. Preserve GCP IAM audit trail and Workspace login history. Check for credential reuse across other systems (GitHub, ClickUp, Slack) and revoke proactively. Notify Sri and Indika within 1 hour of confirmation.

#### AIAgentCriticalContainmentRunbook
**ID:** `SEC-RB-007`  
**Applies to loops:** CL-3,CL-9  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-244598  

Response procedure for a Critical or High AI/agentic incident (AGT-RISK-001 through AGT-RISK-005). Command authority follows the two-path model defined in IncidentResponsePolicy (SEC-POL-P06) and detailed in IRRolesResponsibilitiesSOP — not restated here. Containment sequence: (1) Assess whether graceful stop (LangGraph Cancel()) is sufficient — preferred for lower blast radius. (2) If drift continues or boundary is violated, escalate to hard stop: revoke agent service account (Serhii/Indika) or disable MCP endpoint (Sri). (3) Known gap KG-P7-09 applies — see SEC-POL-P07 for the statement; operationally: monitor ad platform dashboards for 15 minutes post-kill, notify Lior/Yuval if ad spend is affected. (4) Restrict agent to read-only pending root cause resolution. Agent must not restart without AI Governance Council review (High-risk) or Agent Owner sign-off + CIO notification (Low/Medium).

#### MCPExploitationRunbook
**ID:** `SEC-RB-008`  
**Applies to loops:** CL-3,CL-5,CL-9  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-244738  

Response procedure for confirmed or suspected exploitation of a Madgicx MCP server. Known security gap KG-P7-04: MCP servers do not currently enforce OAuth scopes at tool-call time. Trigger conditions: OAuth scope anomaly detected, cross-server token reuse, unauthorised tool invocation, Dynamic Client Registration abuse. Immediate containment: disable affected MCP server connection (Sri/Serhii); block suspicious OAuth tokens at the identity provider. Investigation: review Langfuse tool invocation logs for scope violations and full tool call context, check for cross-server token reuse patterns. Escalate to AI Governance Council if any customer data was exposed or if agent actions were performed outside declared task set. Applies to CL-3, CL-9.

#### MaliciousArtefactRemovalRunbook
**ID:** `SEC-RB-009`  
**Applies to loops:** CL-5  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-244338  

Eradication procedure for removing malware, malicious scripts, or persistence mechanisms from Madgicx infrastructure. Eradication actions: remove persistence mechanisms from affected GKE pods and container images, patch or reconfigure the exploited entry vector, rotate all credentials used on the affected workload, rebuild affected containers from clean base images. All eradication actions documented in the ClickUp incident ticket before execution — do not take undocumented remediation steps. Verify eradication via re-scan (SCC or container image scan) before proceeding to recovery. Owner: Serhii Kolomoiets (technical execution); Sri (oversight and approval). Eradication findings feed into VulnerabilityManagementStandard (SEC-STD-S1) risk register.

#### CredentialRotationRunbook
**ID:** `SEC-RB-010`  
**Applies to loops:** CL-3,CL-5  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-244238  

Procedure for rotating credentials post-incident or on scheduled cadence. Scheduled cadence per P4: model provider API keys every 90 days, OAuth tokens every 30 days. All secrets stored in HashiCorp Vault — no hardcoded credentials in code, environment variables, ClickUp, or Slack. Post-incident rotation: all credentials used on the compromised workload must be rotated before the system returns to production. Break-glass credentials must be rotated after every use. Rotation steps: (1) Generate new credential in Vault, (2) Update dependent services and agent configurations, (3) Verify all dependent services are operational, (4) Revoke old credential, (5) Confirm revocation in GCP audit logs. Owner: Serhii (GCP infra); Sri (oversight).

#### AIAgentRootCauseRemediationRunbook
**ID:** `SEC-RB-011`  
**Applies to loops:** CL-3,CL-9  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-244758  

Post-containment root cause analysis and remediation for AI/agentic incidents. Root cause is classified against the five AGT-RISK categories, which are defined once in InformationSecurityPolicy (SEC-POL-P01) and are not restated here — cite the category ID, do not re-enumerate the list. Remediation steps: (1) Identify exact root cause from Langfuse decision traces and tool invocation logs, (2) Close the injection vector or boundary gap, (3) Update behavioral baseline to reflect post-remediation expected behavior, (4) File AGT-RISK reclassification assessment if root cause suggests a tier change, (5) AI Governance Council approves restart for High-risk agents; Agent Owner sign-off + CIO notification for Low/Medium. Post-mortem required within 5 business days for CRITICAL/HIGH.

#### SystemRecoveryRunbook
**ID:** `SEC-RB-012`  
**Applies to loops:** CL-1,CL-5  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-244398  

Post-eradication system restoration procedure aligned to BackupAndRecoveryStandard (SEC-STD-S2). Restore sequence: (1) databases and data stores first, (2) backend services, (3) AI agents and MCP servers — AI Governance Council gate applies before agent restart, (4) frontend and customer-facing services. Before using any backup: verify it was created before T0 (incident awareness time), was not modified since creation, and has been restore-tested within the last quarter. Record backup ID, creation timestamp, and integrity confirmation in the ClickUp incident ticket. Validate service health before proceeding to next layer. Enhanced monitoring (at heightened alert sensitivity) maintained for a minimum 48 hours post-recovery. Full return to normal operations requires Incident Commander authorisation. RTO targets: Tier 0 systems 1 hr, Tier 1 systems 4 hr.

### SOPs

Standard Operating Procedures for routine security, governance, and compliance operations at Madgicx. SOPs are the day-to-day operational layer — repeated, scheduled tasks that maintain platform security posture between incidents. Each SOP has a defined owner, cadence, and checklist. SOPs operate under the authority of the policies (SEC-POL-P*) and reference the runbooks (SEC-RB-*) for incident escalation steps.

#### QuarterlyIAMAuditSOP
**ID:** `SEC-SOP-001`  
**Applies to loops:** CL-3,CL-5  

Quarterly review of all GCP service account permissions, BigQuery dataset ACLs, and GCS bucket policies. Checklist: (1) Export IAM bindings for madgicx-development and madgicx-data projects. (2) Cross-reference against approved grants in mdx-gov-hub data/users/ and data/groups/. (3) Flag any service account with roles beyond the IAMProvisioningStandard (SEC-STD-S9) baseline. (4) Revoke unapproved grants via Serhii/Indika within 5 business days. (5) Log findings in the ClickUp security audit task. Applies to CL-5.

#### CanonicalSyncVerificationSOP
**ID:** `SEC-SOP-002`  
**Applies to loops:** CL-6  

Weekly check that governance-canonical.md in _context/ matches the deterministic output of generate_canonical.py. Procedure: (1) Run python scripts/build/generate_canonical.py --config-dir . --validate-only. (2) Confirm zero validation errors. (3) Diff output against _context/governance-canonical.md — any divergence means the CI pipeline (sync-canonical.yml) failed silently. (4) If divergence found, trigger manual re-run of sync-canonical workflow and open a MEDIUM incident task. Applies to CL-6.

#### AgentTraceAuditSOP
**ID:** `SEC-SOP-003`  
**Applies to loops:** CL-3,CL-6,CL-9  

Monthly review of Langfuse agent traces to verify traceability chain integrity. Procedure: (1) Pull last 30 days of AgentForge traces from Langfuse. (2) For each trace, verify: run_id → θCortex workflow_id → canonical term → BusinessGoals entry. (3) Flag any trace missing a canonical term reference — this is a CL-9 signal. (4) Spot-check 10% of MCP tool calls against MCPToolCallValidationStandard (SEC-STD-S11) pass/fail logs. (5) Report findings to AI Governance Council (Nuwan).

#### BlamelessPostMortemSOP
**ID:** `SEC-SOP-004`  
**Applies to loops:** CL-5  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-244418  

Facilitation procedure for post-incident reviews after CRITICAL and HIGH incidents. Timing: CRITICAL/HIGH post-mortem completed within 5 business days of resolution; AI/agentic incidents reviewed by AI Governance Council. MEDIUM: root cause documented within 10 business days. LOW: resolution documented in incident ticket, reviewed in next sprint retrospective. Post-mortem is blameless — it focuses on systemic improvements, not individual blame. Output: root cause analysis in ClickUp incident ticket, corrective action tasks with named owners and target dates. Recurring Pattern: 3+ incidents with same root cause within 30 days for the same agent triggers mandatory AGT-RISK reclassification review. Metrics from each post-mortem feed into the IncidentMetricsStandard (SEC-STD-S8) quarterly report.

#### EvidenceArchivingSOP
**ID:** `SEC-SOP-005`  
**Applies to loops:** CL-5,CL-6  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-244438  

Procedure for archiving evidence at incident closure. At closure: (1) Confirm all evidence is attached to the ClickUp incident ticket or linked from the Google Drive secondary folder (if activated). (2) Verify SHA-256 hash is recorded in the ClickUp ticket for any forensic artefacts stored in Google Drive. (3) Restrict ClickUp ticket to read-only for non-Security staff; remove Google Drive edit access from response team. (4) Mark retention end date (3 years from closure) in the ClickUp ticket. (5) No deletion before retention end date without Security owner sign-off. ClickUp is always the system of record and index — Google Drive links must be traceable from the ticket. Applies to all incident loops.

#### TabletopExerciseSOP
**ID:** `SEC-SOP-006`  
**Applies to loops:** CL-3,CL-5,CL-9  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-244458  

Facilitation procedure for semi-annual incident response tabletop exercises. Cadence: minimum twice per year. Requirements: (1) At least one tabletop per year must include an AI/agentic incident scenario (AGT-RISK category). (2) At least one tabletop per year must test the full communication matrix — including simulated customer notification (Processor and Controller) and GDPR Art. 33 regulatory notification. (3) IR contact directory tested quarterly — all contacts verified as reachable. (4) Runbooks reviewed and updated after every CRITICAL/HIGH incident and at minimum semi-annually. Tabletop outcomes are documented in ClickUp; gaps identified trigger Known Gaps register updates in the applicable policy. Owner: Sri. Scheduling coordinated with AI Governance Council for AI/agentic scenarios.

#### IRRolesResponsibilitiesSOP
**ID:** `SEC-SOP-007`  
**Applies to loops:** CL-5  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-242158  

Operational reference detailing the two-path command model that IncidentResponsePolicy (SEC-POL-P06) defines. P6 is the authority; this SOP is its operational expansion and must not diverge from it. Security owner (Sri) = default Incident Commander for all general security incidents. AI Governance Council = Incident Commander for pure AGT-RISK incidents (autonomous drift, prompt injection, goal misalignment, multi-agent cascading failure, agent boundary violation) where no customer data breach is confirmed. Handoff rule: when customer data breach is confirmed or suspected in any AGT-RISK incident, Sri takes co-lead and Legal (Lior) is activated simultaneously — GDPR clock starts at that moment. CIO (Indika) co-owns all CRITICAL and HIGH incidents. IR contact directory maintained by Sri and reviewed quarterly — includes: Incident Commander (primary + backup), Security owner, CIO, CEO, Legal counsel, GCP Support escalation, cyber insurance provider, external forensics firm, CERT contact, AI Governance Council members.

#### IncidentCommunicationSOP
**ID:** `SEC-SOP-008`  
**Applies to loops:** CL-5  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-242138  

Procedure for managing all internal and external communications during an incident. Pre-approved templates (stored in jump kit, reviewed semi-annually): internal incident declaration (Slack), internal status update, customer notification as Processor, customer notification as Controller, GDPR Art. 33 supervisory authority notification, media holding statement. Rules: no external communications without Incident Commander + CEO explicit authorisation; Legal (Lior) must advise before any external data breach communication; no confirmation or denial to media without CEO and Legal approval; default media response is a holding statement only. Update cadence during active incidents: CRITICAL = status update every 30 minutes, HIGH = every 2 hours, MEDIUM/LOW = daily. All communications timestamped, version-controlled, and filed in the ClickUp incident ticket before release.

### Standards

Technical and architectural security standards that all Madgicx platform components must comply with. Standards define the measurable baseline — they are testable, version-controlled, and reviewed on a defined cadence. Non-compliance with a standard is a MEDIUM incident by default unless the affected loop owner has filed a documented exception. One continuous S-series covers all eleven: S1 vulnerability management, S2 backup and recovery, S3 vendor and third-party risk, S4 network security, S5 data loss prevention, S6 change management, S7 acceptable use, S8 incident metrics and reporting, S9 IAM provisioning, S10 canonical generation, S11 MCP tool call validation. S1–S7 mirror numbered pages in the live ClickUp framework and their numbers are owned upstream — never renumber them here. S8 has a live page that carries no number upstream. S9–S11 exist only in this canonical and have no live page yet; they continue the same series rather than forming a second scheme, and each is marked with a framework_status property so a consumer can tell which standards are ratified upstream and which are pending promotion.

#### IAMProvisioningStandard
**ID:** `SEC-STD-S9`  
**Applies to loops:** CL-3,CL-5  

All GCP IAM grants — service accounts, dataset permissions, bucket ACLs — must be provisioned via the mdx-gov-hub IAM request process through Serhii/Indika. No direct console grants. Service accounts for AI agents must follow least-privilege: roles limited to serviceUsageConsumer, bigquery.dataViewer, bigquery.jobUser unless a documented exception exists. Quarterly audit required. Deviations trigger CL-5.

#### CanonicalGenerationStandard
**ID:** `SEC-STD-S10`  
**Applies to loops:** CL-6  

The governance-canonical.md must be generated deterministically from mdx-gov-hub YAML via generate_canonical.py. It must never be hand-authored, LLM-generated, or modified outside the CI pipeline (sync-canonical.yml). Any AI consumer (Roocode, grill-me-engdocs, AgentForge agent) that reads from a stale or manually edited canonical is in violation of this standard. Validated on every push to main via the sync-canonical.yml CI workflow. Applies to CL-6 directly; all other loops transitively.

#### MCPToolCallValidationStandard
**ID:** `SEC-STD-S11`  
**Applies to loops:** CL-3,CL-9  

All MCP tool calls from AgentForge agents to external ad platforms (Facebook Ads, Google Ads) must pass the evalTools hard-fail gate before dispatch: promptGuardrail, toolPolicyCheck, and schemaValidator must all return pass. TARGET STATE — NOT YET ENFORCEABLE: promptGuardrail has no backing detection. No automated prompt-injection detection exists (blocked on OG-ALS-08, owner CIO + Engineering, target Q4 2026), so the promptGuardrail leg of this gate cannot return a meaningful pass today. toolPolicyCheck and schemaValidator are the only enforceable legs until that gap closes. Do not cite this clause as an active control in an assessment. Calls that fail validation must be logged in Langfuse with reason code and never silently dropped. Operates under AIAgenticGovernancePolicy (SEC-POL-P07 §4.6 application-security controls). The three evalTools components named here are a Madgicx implementation detail not enumerated in P7. Applies to CL-3, CL-9.

#### IncidentMetricsStandard
**ID:** `SEC-STD-S8`  
**Applies to loops:** CL-5  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-244538  

Standard defining consistent measurement of MTTD, MTTC, and MTTR across all incidents. MTTD = earliest log evidence of incident to first human awareness. MTTC = first human awareness to Incident Commander declaring containment. MTTR = first human awareness to incident closed (after 48-hr enhanced monitoring window). All timestamps recorded in UTC in ClickUp custom fields at time of event — not retrospectively. MTTR OKR targets: <4 hr (Q3 2026), <2 hr (Q4 2026). Quarterly report delivered to Indika and Andrew within 10 business days of quarter end: incident summary, MTTD/MTTC/MTTR by severity, SLA compliance rate, recurrence, detection source breakdown, runbook coverage, RTO/RPO performance. Persistent metric worsening over two consecutive quarters triggers a risk register review. Parent policy: P6 §4.12. The live page carries no S-number upstream; S8 is assigned here as the next number in the series so the canonical presents one continuous scheme. Owner: Sri.

#### VulnerabilityManagementStandard
**ID:** `SEC-STD-S1`  
**Applies to loops:** CL-5  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-244498  

S1 standard defining how vulnerabilities are identified, tracked, owned, and remediated across GCP infrastructure, GKE workloads, Madgicx applications, AI agents, MCP servers, SaaS tools, and CI/CD pipelines. Sources: VAPT (Sri), GCP Security Command Center (Serhii), container image scanning (Serhii), responsible disclosure, and incident eradication findings. Remediation SLAs: CRITICAL=24 hr, HIGH=7 days, MEDIUM=30 days, LOW=90 days. SLA clock starts at intake into ClickUp (VULN-YYYY-NNN format), not at discovery. All CRITICAL/HIGH findings automatically create a risk register entry. Owner by layer: GCP infra=Serhii Kolomoiets, Application=Engineering lead, AI agents/MCP=AI Governance Council + Serhii. A CRITICAL breach without 24 hr remediation escalates to CEO and Legal. Parent policy: P6 §4.12.

#### BackupAndRecoveryStandard
**ID:** `SEC-STD-S2`  
**Applies to loops:** CL-1,CL-5  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-244518  

S2 standard defining backup schedules, retention periods, RTO/RPO targets, and quarterly restore validation for all Madgicx systems. Tier 0 (Critical — customer-facing, personal data): RTO=1 hr, RPO=4 hr. Tier 1 (Important — internal, no personal data): RTO=4 hr, RPO=24 hr. Backup schedule: Cloud SQL (production) daily snapshot 30-day retention; Redis session store daily RDB 7-day retention; BigQuery weekly snapshot 14-day retention; Vault daily snapshot 30-day retention. Quarterly restore test required — failure triggers a HIGH vulnerability per SEC-STD-S1. AI agents and MCP servers require AI Governance Council gate before service restoration. Owner: Sri; Technical owner: Serhii Kolomoiets.

#### VendorAndThirdPartyRiskStandard
**ID:** `SEC-STD-S3`  
**Applies to loops:** CL-3,CL-5  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-250558  

S3 standard defining how Madgicx assesses and manages the security and privacy risk of third-party vendors, SaaS tools, and contractors that store, process, or access company or customer data, or that sit in a production path. Implements P1 §4.9 and P2 §4.6. The Tools & Access List (ClickUp list 901808562714) is the designated system of record for all tools — every in-scope vendor must have an entry there, and the canonical does not duplicate it. Vendor tiering drives assessment depth and review cadence: CRITICAL (processes customer personal data, holds Confidential/Restricted data, or sits in the production path — GCP, Stripe, Chargebee, Shopify, SendGrid, Firebase, Cloudflare, Anthropic, OpenAI) requires full assessment plus signed DPA, reviewed annually; STANDARD (internal business data only — ClickUp, Slack, Google Workspace, Miro, Grafana, GitHub) requires a lighter assessment, reviewed every two years; LOW (no sensitive data, no production path — Canva, Loom, Vimeo) requires a register entry and minimal check, reviewed on renewal. Assessment checks by tier: data classification declared, SSO/MFA enforcement, signed DPA where personal data is processed, sub-processor identification, breach-notification terms, security posture (SOC 2 / ISO 27001), and a known offboarding and data-deletion path. Model providers (Anthropic, OpenAI, Gemini, OpenRouter) are third-party processors assessed under this standard; P7 §4.6 layers the agentic controls — outbound allow-listing, no personal data in prompts without a DPA, key rotation — on top. Intake for AI and data tools runs through the Tool Review & Approval Gate (Unified Tool Inventory Table §2.4, owned by AI Governance); this standard is the security assessment that runs alongside it. A CRITICAL vendor must not be used in production until its assessment and DPA are complete. Offboarding is triggered when a tool is set to canceled in the Tools & Access List: access must be removed and, for CRITICAL vendors, data deletion confirmed. Complements but does not replace the Finance tool SOPs covering cost, licensing, and renewal. Owner: Sri; Approvers: Nuwan, Indika. Open gaps: re-parenting of the three Finance tool SOPs and retirement of the Unified Tool Inventory Table as a second register remain an open decision (KG-S3-01); model-provider DPAs are not yet confirmed signed for all CRITICAL AI vendors (KG-S3-02, inherited from P1 KG-P1-03); sub-processor lists for CRITICAL vendors are not yet gathered (KG-S3-03).

#### NetworkSecurityStandard
**ID:** `SEC-STD-S4`  
**Applies to loops:** CL-5  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-251158  

S4 standard defining the preventive network control set — the rules, segmentation, and configuration that keep untrusted traffic out and govern what may talk to what. Implements the network security requirements named in P1. Scope covers the network edge and internal controls: Kong (API gateway), Cloud Armor (WAF), GCP Load Balancer, GCP DNS, VPC configuration and segmentation, firewall rules, and ingress/egress control. Boundary with P5: P5 owns the logging and detection of these sources; S4 owns the controls themselves and references P5 rather than restating it. Boundary with the Network Attack / Lateral Movement Containment Runbook: that runbook is the response procedure once an attack is detected, while S4 is the preventive guardrail set. Network configuration changes are classified by blast radius and run through S6. Outbound allow-listing ties to P7 §4.6 model-provider egress control. Status: scope skeleton at version 0.1 — the detailed control statements require Platform and Engineering input before they can be drafted. Open gaps: the network segmentation model is not yet documented and is the critical outstanding item (KG-S4-01); egress control posture is not yet confirmed (KG-S4-02); Cloud Armor and DNS log flow into the SIEM overlaps open P5 items and needs coverage confirmation (KG-S4-03). Owner: Sri.

#### DataLossPreventionStandard
**ID:** `SEC-STD-S5`  
**Applies to loops:** CL-1,CL-3,CL-5  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-251178  

S5 standard defining how Madgicx prevents sensitive data — customer personal data, credentials, secrets, and confidential business data — from leaving controlled systems or being exposed. Implements the DLP requirements named in P1 and referenced by P5. Scope covers data classification handling, egress and exfiltration controls, PII handling, DLP tooling, and AI/agent data flows across production systems, SaaS tools, and agent tool calls. Boundary with P5: P5 owns PII redaction before Langfuse ingestion and the logging privacy rules, and feeds S5 as a monitoring input; S5 owns the broader posture of classification, egress control, and detection of data leaving. Boundary with P3: the classification scheme itself belongs to the Data Protection Policy, and S5 applies that classification to control data movement. Status: scope skeleton at version 0.1 with a hard upstream dependency — the classification handling section cannot be drafted until P3 lands, and P3 is on hold pending the GDPR questionnaire (KG-S5-01). Further open gaps: DLP tooling posture is not yet confirmed, including whether native GCP Sensitive Data Protection is in use (KG-S5-02); the PII inventory mapping where customer personal data lives and flows has not yet been produced (KG-S5-03). Owner: Sri.

#### ChangeManagementStandard
**ID:** `SEC-STD-S6`  
**Applies to loops:** CL-4,CL-5,CL-6  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-250538  

S6 standard defining one change process for all production systems at Madgicx, so that every change is classified, approved, tested, and recorded before it reaches production. Implements the change-control requirements named in P1 and P2. Scope covers application and code changes (deploys, releases, hotfixes) and infrastructure and configuration changes (GCP, Kong, Vault, DNS, Cloud Armor); it applies to all production systems, not only customer-facing ones. Access changes remain governed by P4, AI and agent changes by P7, and the vendor side of SaaS tool changes by S3 — a new or removed tool is both a vendor action under S3 §5.1 and a change under S6, where S3 assesses the vendor and S6 classifies, approves, and records the change. Local non-production developer environments with no path to production data are out of scope. Change types: STANDARD (low-risk, routine, 1 approver, approved before release), NORMAL (medium or high impact, 2 approvers, approved before release), and EMERGENCY (urgent fix to restore service or close an active security gap — ship first, retro-approval within 24 hours). Code changes are classified by semantic version bump: patch is STANDARD with 1 approver, minor is NORMAL with 2, major is NORMAL with 2 plus a stakeholder heads-up. Infrastructure and configuration changes carry no version number and are classified by blast radius instead: a single internal non-critical service is STANDARD, a shared service or production path or customer-facing change is NORMAL, and an active incident fix is EMERGENCY. Code process: pull request in GitHub, approvals per the semver table, a human-in-the-loop merge with a required comment as the review-and-record gate, CI/CD via GitHub Actions, promotion staging to dev to prod, with production deploys approved and run by Oleksii or Serhii. Rollback method is redeploy of the previous known-good version; feature-flag rollback is not the current method, and every NORMAL and EMERGENCY change must have a known rollback step before it ships. Every change must have a record showing what changed, who approved it, who made it, when, and its type. Owner: Sri; production deploy authority: Oleksii and Serhii. Open gaps: infrastructure and configuration changes made directly in GCP have no review-and-record gate equivalent to the code merge, and this remains the main outstanding item for Engineering (KG-S6-01); CI/CD compliance automation per P1 KG-P1-04 is not yet in place, so parts of the code pipeline describe target state (KG-S6-02).

#### AcceptableUseStandard
**ID:** `SEC-STD-S7`  
**Applies to loops:** CL-3,CL-5  
**ClickUp:** https://app.clickup.com/2487162/v/dc/2bwvu-232798/2bwvu-251138  

S7 standard setting the rules for acceptable use of Madgicx systems, tools, data, and AI capabilities by staff and contractors. Carries the Acceptable Use content that P4 §4.7 explicitly moved out to a standard, closing the dangling reference in P4. Boundary with P4: P4 owns who gets access through RBAC, joiner-mover-leaver controls, and least privilege, while S7 owns how that access may be used once granted — P4 grants, S7 governs conduct. Scope covers acceptable use of accounts and devices, use of approved SaaS tools only as listed in the S3 Tools & Access List with no unapproved shadow tools, acceptable use of AI and agent tools including the prohibition on pasting sensitive or customer data into external AI tools without a DPA and the Shadow AI prohibition tied to P7 §4.6, prohibited use, personal use, and the monitoring and privacy notice that makes P5 monitoring lawful. Status: scope skeleton at version 0.1 — the AI tool use section is the highest-value section given the existing organisational AI-use instruction and should be aligned to it rather than written fresh. Note that the standard declares P4 as its parent policy while being filed under P1 in the live document tree. Open gaps: the device and BYOD position is not yet confirmed (KG-S7-01); the monitoring notice wording requires Legal sign-off for GDPR and employment law before it is valid (KG-S7-02); the staff acknowledgement and sign-off process is not yet defined (KG-S7-03). Owner: Sri.

## Domain Taxonomy

All assets must declare a domain from this list.

### Social Marketing (`social_marketing`)
**Owner group:** devx-data

- `social_marketing__ad_performance` — Ad Performance
- `social_marketing__ecommerce` — eCommerce

### External Factors (`external_factors`)
**Owner group:** devx-data

- `external_factors__socioeconomic_indicators` — Socioeconomic Indicators
- `external_factors__regional_events` — Regional Newsworthy Events
- `external_factors__social_media_signals` — Social Media Signals

### Activity Logs (`activity_logs`)
**Owner group:** devx-data

- `activity_logs__ad_provider_activity_logs` — Ad Provider Activity Logs
- `activity_logs__ai_langfuse_traces` — AI Langfuse Traces
- `activity_logs__fe_fullstory_traces` — Frontend FullStory Traces
- `activity_logs__ad_action_execution` — Ad Action Execution
- `activity_logs__ops_action_execution` — Ops Action Execution
- `activity_logs__prism_pipeline_activity` — PRISM Pipeline Activity
- `activity_logs__cortex_automation_activity` — θCortex Automation Activity

### Signals & Alerts (`signals_and_alerts`)
**Owner group:** devx-data

- `signals_and_alerts__ad_performance_alerts` — Ad Performance Alerts
- `signals_and_alerts__cortex_data_quality_alerts` — θCortex Data Quality Alerts
- `signals_and_alerts__prism_pipeline_alerts` — PRISM Pipeline Alerts
- `signals_and_alerts__ai_langfuse_alerts` — AI Langfuse Alerts

### Creative Library (`creative_library`)
**Owner group:** core-ui-ux

- `creative_library__assets` — Creative Assets
- `creative_library__metadata` — Creative Metadata

### Customer Success (`customer_success`)
**Owner group:** customer-success

- `customer_success__accounts` — Accounts
- `customer_success__support` — Support
- `customer_success__revenue` — Revenue (group: finance-hr)

### Finance & HR (`finance_and_hr`)
**Owner group:** finance-hr

- `finance_and_hr__finance` — Finance
- `finance_and_hr__infrastructure_costs` — Infrastructure Costs
- `finance_and_hr__hr` — HR

### Operations (`operations`)
**Owner group:** operations

- `operations__planning_and_okrs` — Planning & OKRs
- `operations__sops_and_documentation` — SOPs & Documentation
- `operations__execution_tickets` — Execution Tickets


## Glossary Index

Use dot-notation paths for all glossary term references in briefs, epics, and features.

### AdPerformanceMetrics
Core key performance indicators (KPIs) used to evaluate the effectiveness and efficiency of paid advertising campaigns across all platforms including Facebook Ads, Google Ads, TikTok Ads, Snapchat Ads…

- `AdPerformanceMetrics.Impressions` — The total number of times an ad was displayed to a user, regardless of whether the user interacted with it. One impressi…
- `AdPerformanceMetrics.Clicks` — The total number of times users clicked on an ad. Includes all click types such as link clicks, button clicks, and outbo…
- `AdPerformanceMetrics.Spend` — The total amount of money spent on advertising during a given period, expressed in the account currency. Also referred t…
- `AdPerformanceMetrics.Reach` — The number of unique users who saw an ad at least once within a given time period. Unlike impressions, reach counts each…
- `AdPerformanceMetrics.Frequency` — The average number of times each unique user saw an ad within a given time period. Calculated as Impressions divided by …
- `AdPerformanceMetrics.CTR` — Click-Through Rate. The percentage of impressions that resulted in a click. Calculated as (Clicks / Impressions) * 100. …
- `AdPerformanceMetrics.CPM` — Cost Per Mille (Cost Per Thousand Impressions). The average cost to deliver 1,000 impressions of an ad. Calculated as (S…
- `AdPerformanceMetrics.CPC` — Cost Per Click. The average cost paid for each click on an ad. Calculated as Spend divided by total Clicks. A key effici…
- `AdPerformanceMetrics.ROAS` — Return On Ad Spend. The revenue generated for every unit of currency spent on advertising. Calculated as (Revenue / Spen…
- `AdPerformanceMetrics.CPA` — Cost Per Acquisition (also Cost Per Action or Cost Per Result). The average cost to achieve one desired outcome such as …
- `AdPerformanceMetrics.QualityScore` — A diagnostic metric (1-10) in Google Ads that estimates the quality of ads, keywords, and landing pages relative to comp…
- `AdPerformanceMetrics.RelevanceScore` — A Facebook/Meta ad relevance diagnostic score split into Quality Ranking, Engagement Rate Ranking, and Conversion Rate R…

### ConversionMetrics
Metrics that track user actions following ad exposure, including purchases, leads, add-to-carts, and other conversion events. Data is sourced from platform pixels, server-side Conversions APIs, and Sh…

- `ConversionMetrics.Conversions` — The total number of desired actions completed by users after interacting with an ad. A conversion event is defined per c…
- `ConversionMetrics.Purchases` — The total number of completed purchase transactions attributed to ad interactions within the attribution window. Sourced…
- `ConversionMetrics.PurchaseValue` — The total revenue value of all purchase conversions attributed to ads within the attribution window. Also referred to as…
- `ConversionMetrics.AOV` — Average Order Value. The average revenue generated per purchase transaction. Calculated as Total Purchase Value divided …
- `ConversionMetrics.AddToCart` — The total number of times users added a product to their shopping cart after clicking or viewing an ad. A mid-funnel eng…
- `ConversionMetrics.InitiateCheckout` — The number of times users began the checkout process after ad interaction. Sits between Add-to-Cart and Purchase in the …
- `ConversionMetrics.Leads` — The total number of lead form submissions or other lead generation events completed after ad interaction. Relevant for l…
- `ConversionMetrics.AttributionWindow` — The time period after a user clicks or views an ad during which a conversion is credited to that ad. Madgicx default: 7-…
- `ConversionMetrics.ViewThroughConversion` — A conversion credited to an ad that was seen but not clicked. The user converted within the view-through attribution win…

### AudienceTargeting
Terminology related to audience definition, segmentation, and targeting used across Facebook Ads Manager, Google Ads, TikTok Ads, and Klaviyo. Covers custom audiences, lookalikes, interest targeting, …

- `AudienceTargeting.CustomAudience` — An audience built from first-party data such as customer email lists, website visitors (via pixel), app users, or CRM da…
- `AudienceTargeting.LookalikeAudience` — An algorithmically generated audience that mirrors the characteristics of a source audience (e.g., purchasers). Used to …
- `AudienceTargeting.RetargetingAudience` — An audience composed of users who have previously interacted with the brand (visited the website, viewed a product, aban…
- `AudienceTargeting.ProspectingAudience` — A cold audience of users who have not previously interacted with the brand. Targeted using interest, demographic, behavi…
- `AudienceTargeting.AudienceOverlap` — The percentage of users shared between two or more audiences. High overlap causes ad set competition (auction overlap) i…
- `AudienceTargeting.KlaviyoSegment` — A dynamic or static list of contacts in Klaviyo defined by behavioral or property-based conditions (e.g., purchased in l…

### CampaignStructure
The hierarchical organization of paid advertising assets across platforms. Facebook/Meta: Account -> Campaign -> Ad Set -> Ad. Google Ads: Account -> Campaign -> Ad Group -> Ad / Keyword. TikTok: Acco…

#### FacebookCampaignStructure
Structural entities specific to the Meta (Facebook & Instagram) advertising platform as ingested via the Marketing API.

- `CampaignStructure.FacebookCampaignStructure.AdAccount` — The top-level container for all Facebook advertising activity. Identified by act_<account_id>. Houses billing, pixels, a…
- `CampaignStructure.FacebookCampaignStructure.Campaign` — The second level of the Facebook ad hierarchy. Defines the advertising objective (e.g., CONVERSIONS, REACH, TRAFFIC). Bu…
- `CampaignStructure.FacebookCampaignStructure.AdSet` — The third level of the Facebook ad hierarchy. Defines the target audience, placements, schedule, and ad set-level budget…
- `CampaignStructure.FacebookCampaignStructure.Ad` — The leaf-level creative unit within a Facebook Ad Set. Defines the visual and copy content shown to users. Contains the …
- `CampaignStructure.FacebookCampaignStructure.CBO` — Campaign Budget Optimization. A Facebook feature where the campaign-level budget is automatically distributed across ad …

#### GoogleCampaignStructure
Structural entities specific to Google Ads as ingested via the Google Ads API.

- `CampaignStructure.GoogleCampaignStructure.GoogleAdAccount` — The top-level Google Ads account container identified by a 10-digit customer ID. Can be a standalone account or a sub-ac…
- `CampaignStructure.GoogleCampaignStructure.GoogleCampaign` — The campaign level in Google Ads defining campaign type (Search, Display, Shopping, Performance Max, Video), budget, and…
- `CampaignStructure.GoogleCampaignStructure.AdGroup` — The ad group level in Google Ads, sitting below Campaign and above Ads/Keywords. Organizes ads by theme and associates t…
- `CampaignStructure.GoogleCampaignStructure.PerformanceMax` — Google's automated, goal-based campaign type that serves ads across all Google inventory (Search, Display, YouTube, Gmai…


### EcommerceShopify
Business terms related to eCommerce operations and Shopify data ingested to enrich advertising performance with actual order, product, and customer data. Enables true ROAS calculation and LTV analysis…

- `EcommerceShopify.ShopifyOrder` — A completed or pending customer transaction in Shopify. Contains order ID, line items, financial status, fulfillment sta…
- `EcommerceShopify.ShopifyProduct` — A product entity in Shopify representing a sellable item. Contains product title, variants, pricing, inventory, and tags…
- `EcommerceShopify.ShopifyCustomer` — A customer record in Shopify containing contact information, order history, and tags. Used for audience building (syncin…
- `EcommerceShopify.CLV` — Customer Lifetime Value. The predicted or historical total revenue a customer generates over their entire relationship w…
- `EcommerceShopify.RefundRate` — The percentage of orders that were refunded within a given period. Calculated as (Refunded Orders / Total Orders) * 100.…
- `EcommerceShopify.NewVsReturningCustomer` — A classification of a Shopify order as originating from a first-time buyer (New Customer) or a repeat buyer (Returning C…

### EmailMarketing
Business terms related to email and SMS marketing performance via Klaviyo. Klaviyo is treated as an eCommerce engagement channel — flows are triggered by Shopify order events, revenue attribution is t…

- `EmailMarketing.EmailOpenRate` — The percentage of delivered emails that were opened by recipients. Calculated as (Unique Opens / Delivered Emails) * 100…
- `EmailMarketing.EmailClickRate` — The percentage of delivered emails where at least one link was clicked. Also called Click-to-Open Rate (CTOR) when measu…
- `EmailMarketing.KlaviyoFlow` — An automated email or SMS sequence in Klaviyo triggered by a specific customer action or Shopify order event (e.g., Welc…
- `EmailMarketing.KlaviyoCampaign` — A one-time broadcast email or SMS send in Klaviyo targeted to a specific segment or list. Unlike flows, campaigns are ma…
- `EmailMarketing.EmailAttributedRevenue` — Revenue attributed to Klaviyo email campaigns or flows within the platform's attribution window. Klaviyo uses last-touch…
- `EmailMarketing.ListGrowthRate` — The rate at which the Klaviyo subscriber list is growing net of unsubscribes and bounces. Calculated as ((New Subscriber…

### SignalsAndAlerts
Terms defining the alert taxonomy, severity model, and signal types produced by the Madgicx platform. Alerts are consumed by the AI Campaign Management agent to trigger or suppress automated actions, …

- `SignalsAndAlerts.AlertSeverity` — The urgency classification assigned to a signal or alert. Determines routing, escalation, and automated response behavio…
- `SignalsAndAlerts.PerformanceThreshold` — A predefined boundary value for an ad performance metric beyond which an alert is triggered. Thresholds are defined per …
- `SignalsAndAlerts.AnomalySignal` — A structured signal produced when a metric exhibits statistically anomalous behaviour relative to its historical baselin…
- `SignalsAndAlerts.SLABreach` — An alert produced when a data freshness or pipeline health SLA is violated. For example, a Facebook Ads sync that has no…
- `SignalsAndAlerts.AdFatigue` — A signal indicating that an ad creative has been shown to its target audience too many times, resulting in declining eng…

### ActivityLogs
Terms defining the event log taxonomy, trace types, and data retention concepts for the Madgicx platform. Covers AI agent traces, frontend session events, ad action execution records, and platform orc…

- `ActivityLogs.AgentTrace` — A complete execution record of a single AI agent run captured via Langfuse. Contains prompt inputs, model outputs, tool …
- `ActivityLogs.ActionExecution` — An immutable record of a single action executed by the AI Campaign Management agent against an ad platform. Records acti…
- `ActivityLogs.CDCEvent` — A Change Data Capture event produced by the PRISM platform via Debezium. Records row-level inserts, updates, and deletes…
- `ActivityLogs.SessionTrace` — A user session record captured from the Madgicx web application via FullStory. Contains page views, feature interactions…
- `ActivityLogs.RetentionTier` — The data retention classification applied to a log or trace dataset determining how long records are kept in hot (querya…

### CreativeLibrary
Terms defining the creative asset lifecycle, performance scoring model, and metadata concepts for the Madgicx Creative Studio. Covers asset states from generation through archival, enrichment scoring …

- `CreativeLibrary.CreativeAsset` — A single advertising creative unit produced by or managed within the Madgicx Creative Studio. Can be a video, static ima…
- `CreativeLibrary.AssetLifecycleStatus` — The current state of a creative asset in its lifecycle. Controls whether the asset is eligible for ad delivery, under re…
- `CreativeLibrary.PerformanceScore` — A composite score written back to a creative asset by the AI Campaign Management agent based on observed ad performance.…
- `CreativeLibrary.CreativeFatigue` — The state in which a creative asset has been shown to its target audience so frequently that engagement metrics decline …
- `CreativeLibrary.ABTestAssignment` — The experimental assignment of a creative asset to a specific test variant (control or treatment) within a structured A/…

### Finance
Financial reporting and unit economics terms for the Madgicx platform. Covers subscription revenue metrics, profitability measures, and investor reporting concepts. All assets in this domain are CONFI…

- `Finance.MRR` — Monthly Recurring Revenue. The predictable, normalised revenue generated from all active subscriptions in a given month.…
- `Finance.ARR` — Annual Recurring Revenue. MRR multiplied by 12. Represents the annualised value of all active subscriptions. Used for in…
- `Finance.ChurnRate` — The percentage of subscribers who cancel or do not renew their subscription within a given period. Calculated as (Churne…
- `Finance.CAC` — Customer Acquisition Cost. The total sales and marketing spend required to acquire one new paying customer. Calculated a…
- `Finance.LTV` — Customer Lifetime Value. The total revenue expected from a customer over their entire relationship with Madgicx. Calcula…
- `Finance.PaybackPeriod` — The number of months required to recover the CAC from a customer's gross margin contribution. Calculated as CAC divided …
- `Finance.GrossMargin` — The percentage of revenue remaining after deducting the cost of goods sold (infrastructure, hosting, third-party API cos…
- `Finance.Chargebee` — The subscription billing system and sole authority for MRR at Madgicx. Provides a monthly view of MRR per subscription i…
- `Finance.StripeSource` — The payment gateway and sole record of cash movement between customers and Madgicx. The balance_transactions table is th…

### HR
Human resources data concepts for the Madgicx organisation. Covers headcount, compensation, equity, and organisational structure terminology. All assets in this domain are CONFIDENTIAL_RESTRICTED — co…

- `HR.Headcount` — The total number of active employees at Madgicx at a given point in time. Tracked by department, location, and employmen…
- `HR.SalaryBand` — A defined range of compensation (minimum and maximum) for a specific role or job level at Madgicx. Salary bands ensure p…
- `HR.EquityGrant` — A grant of company equity (options or restricted stock units) awarded to an employee as part of their compensation packa…
- `HR.OrganisationalStructure` — The hierarchical reporting structure of the Madgicx organisation. Records manager-report relationships, department hiera…

### Operations
Organisational operations and planning terms for the Madgicx platform. Covers OKR methodology, standard operating procedures, execution tracking, and operational governance concepts. Owned by the Oper…

- `Operations.OKR` — Objectives and Key Results. A goal-setting framework used at Madgicx to align teams around measurable outcomes. An Objec…
- `Operations.SOP` — Standard Operating Procedure. A documented step-by-step process defining how a recurring operational task should be perf…
- `Operations.ExecutionTicket` — A structured work item representing a discrete operational task, feature request, or bug fix tracked in a project manage…
- `Operations.Roadmap` — A time-bounded plan documenting the sequence of initiatives, features, and milestones Madgicx intends to deliver. Roadma…
- `Operations.InitiativeLifecycle` — The end-to-end progression of a strategic initiative from ideation through delivery. Stages: IDEATION -> PLANNING -> IN_…
  > Artefacts: IDEATION:default-brief, PLANNING:default-prd+default-epic+default-feature, IN_PROGRESS:default-user-story+default-tech-story, REVIEW:default-release-note, COMPLETED:default-white-paper

### BusinessGoals
The six strategic objectives that define how Madgicx measures whether something is worth building. Every initiative, product brief, architectural decision, and data asset should connect to at least on…

- `BusinessGoals.OperationalEfficiency` — Ensure the right information reaches the right people at the right time — enabling informed decisions that reduce waste,…
  > Signal: Does this reduce manual effort or cognitive load? Does it give people better context to make faster decisions? Does it e…
- `BusinessGoals.ProcessOptimisation` — Continuously refine workflows based on data-driven insights — analysing performance metrics, identifying bottlenecks, au…
  > Signal: Does this create a more scalable, repeatable process? Does it replace a manual step with a governed, automated one? Does…
- `BusinessGoals.CustomerRetention` — Build a product customers love to interact with daily — one that fits seamlessly into their workflows and delivers measu…
  > Signal: Does this make the product stickier? Does it help users prove value? Does it reduce friction at a known drop-off point?
- `BusinessGoals.RevenueGrowth` — Revenue growth extends beyond retention. Data science supports product marketing by exposing key tools and insights as v…
  > Signal: Does this create a monetisable capability? Does it support trial-to-paid conversion? Does it enable a data-driven pricin…
- `BusinessGoals.RiskMitigation` — Eliminate single-platform dependencies (e.g. Meta), build a fluid and adaptable product architecture, and maintain feedb…
  > Signal: Does this reduce platform, vendor, or person dependency? Does it add an earlier feedback loop? Does it increase architec…
- `BusinessGoals.QualityOfService` — Consistent, reliable data, intelligence, and platform performance — 24/7. This covers system uptime, data accuracy, algo…
  > Signal: Does this improve reliability, accuracy, or latency of something users depend on? Does it reduce the blast radius of a f…

### ValueStreams
The three value streams that define how Madgicx delivers value to its stakeholders. Based on SAFe / Lean product thinking — a value stream is the sequence of steps that delivers value to a specific st…

- `ValueStreams.CustomerX` — The Customer Experience Value Stream. The external-facing product surface — every workflow a media buyer touches to mana…
- `ValueStreams.OperX` — The Operational Excellence Value Stream. The internal-facing product surface — every AI & Data product that makes Madgic…
- `ValueStreams.TrustX` — The Trusted AI & Data Foundation. Not a value stream beside the others — TrustX is the governed base that CustomerX and …

### ControlLoops
The nine Supervisory-MRAC observability loops that monitor Madgicx platform steady state. A Model Reference Adaptive Controller operating as a supervisory controller compares observed platform behavio…

- `ControlLoops.CL1` — Data trust and pipeline integrity. Senses whether certified data arrived complete, on time, and lineage-registered — pip…
- `ControlLoops.CL2` — Ad performance and creative health. Senses whether advertising outcomes and creative assets are behaving within expectat…
- `ControlLoops.CL3` — Agent permission and boundary integrity. Senses whether AI agents are acting inside their declared authority — tool call…
- `ControlLoops.CL4` — Release health and adoption outcomes. Senses whether shipped change is landing well — release health signals (NMRR, CSD,…
- `ControlLoops.CL5` — Security posture and incident response. Senses the security state of the platform and the effectiveness of response to i…
- `ControlLoops.CL6` — Governance canonical integrity. Senses whether the governed vocabulary is internally consistent and whether every consum…
- `ControlLoops.CL7` — Financial health and revenue anomaly. Senses subscription and revenue behaviour for anomaly — billing events, revenue mo…
- `ControlLoops.CL8` — Onboarding and first time-to-value. Senses whether new accounts reach first value and how quickly — onboarding progressi…
- `ControlLoops.CL9` — Model and AI/ML integrity. Senses whether models and agents behave as they did at qualification — behavioural deviation …

### SensorClusters
The eight sensor clusters that emit into the Behavioral Signal Layer. Each cluster is a class of observed platform event; together they are the only input to the Supervisory-MRAC controller, so a clus…

- `SensorClusters.AdPerformance` — Cluster C1. Advertising outcome events — spend, ROAS, clicks and impressions. The one cluster sourced outside Activity L…
- `SensorClusters.MediaBuyerBehaviour` — Cluster C2. Actions taken by media buyers and ROI patterns, including changes made outside the Madgicx platform, which i…
- `SensorClusters.AIModelTraces` — Cluster C3. Every model call logged — prompts, tool invocations, decision traces and evaluation scores, captured in Lang…
- `SensorClusters.AgentExecution` — Cluster C4. Agent actions captured before they fire, carrying the two-timestamp kill-switch pattern: dispatched_at and c…
- `SensorClusters.DataPipelineEvents` — Cluster C5. Pipeline throughput and data quality events across the PRISM certification path, carrying source_subdomain s…
- `SensorClusters.AutomationActivity` — Cluster C6. Orchestration events from theta-Cortex automation — Temporal workflow and saga activity. Emits no loop signa…
- `SensorClusters.OperationalActions` — Cluster C7. Platform operational events — the sub-domain omitted from the activity_logs prose description in domains.yam…
- `SensorClusters.UserSessions` — Cluster C8. Frontend session behaviour including onboarding progression and first-value outcomes, captured via FullStory…

### Workflows
The primary product workflows fulfilling Madgicx 2.0 software services, bound by business value objectives. All 14 currently defined workflows belong to the CustomerX value stream. Three workflows (Tr…

- `Workflows.Onboarding` — Onboarding Madgicx Users [onboarding]. Analyses and profiles new accounts to understand business model, validates tracki…
- `Workflows.ChatWithData` — Chat with Data [chatwdata]. Universal conversational co-pilot for querying advertising performance, executing account ac…
- `Workflows.MakingAds` — Making Ads with AI [makeads]. Generates creative variants, copy variations, and platform-optimised formats using AI base…
  > Depends on: `classification, creatives`
- `Workflows.AdQueueManagement` — Ad Queue Management [adqueue]. Manages the pipeline of ads waiting to launch, schedules creative rotations, handles appr…
  > Depends on: `makeads, campaigns`
- `Workflows.CreativeAnalysis` — Creative Analysis [creatives]. Detects creative fatigue, identifies winning elements, monitors competitive strategies, a…
  > Depends on: `classification`
- `Workflows.ScalingAndExpanding` — Scaling and Expanding [scaling]. Identifies and scales winning campaigns, expands to new geographies and audiences, dete…
  > Depends on: `creatives, tracking`
- `Workflows.BudgetManagement` — Budget Management [budget]. Optimises daily budget pacing, implements margin-based bidding, prevents exhaustion, redistr…
  > Depends on: `tracking, campaigns`
- `Workflows.AICommenter` — AI Commenter [commenter]. Automatically responds to ad comments, moderates harmful content, and extracts customer feedba…
  > Depends on: `creatives`
- `Workflows.CreatingCampaigns` — Creating Campaigns [campaigns]. Builds optimal campaign structures, configures audiences and delivery settings, launches…
  > Depends on: `classification, budget`
- `Workflows.Reporting` — Reporting [reporting]. Generates executive summaries, builds custom dashboards, creates attribution reports, and provide…
  > Depends on: `tracking`
- `Workflows.TrackingAndAttribution` — Tracking and Attribution [tracking]. Validates pixel implementation, optimises attribution windows, reconciles platform …
- `Workflows.DataClassification` — Data Labeling and Classification [classification]. Tags campaigns by funnel stage, labels creative attributes and elemen…
- `Workflows.AdAccountRestructuring` — Ad Account Restructuring [restructuring]. Audits and reorganises campaign structure to align with business goals, consol…
  > Depends on: `campaigns, budget`
- `Workflows.ActivityLog` — Activity Logs [activity]. The system memory and audit trail — tracks everything that happens and why. Provides the audit…
- `Workflows.MadgicxBI` — Madgicx Business Intelligence [madgicxbi]. Unified analytics layer providing cross-channel performance visibility, custo…
  > Depends on: `reporting, tracking`
- `Workflows.EngineeringDocumentation` — Engineering Documentation Management [engdocs]. AI-governed documentation co-pilot that eliminates manual document autho…

### AIDataVision
The AI and Data vision, value stream framework, and capability architecture for the Madgicx platform. This node is the strategic anchor — every initiative, data asset, and platform capability must con…

- `AIDataVision.PlatformVision` — Empower social media marketers with trusted AI and data intelligence that improves advertising performance, accelerates …
- `AIDataVision.SAFeFramework` — Scaled Agile Framework (SAFe) value stream thinking is the strategic delivery model for Madgicx. SAFe value streams defi…
- `AIDataVision.CapabilityAreas` — Three capability areas — the 3 As — that value streams inherit as a combination of Activation, Awareness, and Adaptive c…
- `AIDataVision.StakeholderAlignment` — The stakeholder alignment matrix maps each value stream to its primary stakeholder group and the business goals that gov…

### PlatformCapabilities
The canonical catalogue of all Madgicx platform capabilities. Each term maps to a PLAT-CAP-ID and defines what the capability does, which service layer it belongs to, and how it connects to the value …

#### Orchestration
Platform capabilities responsible for sequencing, executing, and routing work across services, pipelines, and external APIs. Covers agent orchestration, durable workflow execution, API gateway, data i…

- `PlatformCapabilities.Orchestration.AgentForge` — PLAT-CAP-01. Multi-step AI agent orchestration — sequencing, memory, and compound workflows. The runtime that executes θ…
- `PlatformCapabilities.Orchestration.TemporalOrchestration` — PLAT-CAP-02. Durable workflow execution — long-running, retryable, stateful process pipelines. Powers PRISM sagas (L0→L3…
- `PlatformCapabilities.Orchestration.KongAPIGateway` — PLAT-CAP-03. API traffic management, authentication, and rate limiting between Madgicx services and external providers. …
- `PlatformCapabilities.Orchestration.MCPTool` — PLAT-CAP-04. Model Context Protocol tool. Connects Claude to live Madgicx or third-party data at runtime during agent ex…
- `PlatformCapabilities.Orchestration.Fetcher` — PLAT-CAP-05. Structured ingestion framework implementing the L0→L3 pipeline — raw API landing through domain-modelled ce…
- `PlatformCapabilities.Orchestration.ActionExecutor` — PLAT-CAP-06. Carries out approved ad actions — pauses, budget changes, bid adjustments, and launches — against the ad pl…
- `PlatformCapabilities.Orchestration.DataFabric` — PLAT-CAP-07. Semantic integration layer wiring data sources to governed domain outputs. Implemented via DataHub as the m…
- `PlatformCapabilities.Orchestration.CDC` — PLAT-CAP-08. Real-time row-level change streaming from operational databases via Debezium. Captures inserts, updates, an…
- `PlatformCapabilities.Orchestration.ReverseETL` — PLAT-CAP-09. Syncs warehouse outputs back to operational tools — CRM, ad platforms, and support systems. Enables warehou…

#### AIIntelligence
Platform capabilities delivering AI-powered intelligence to users and internal systems. Covers conversational AI, Claude skills, and the four ML model types (predictive, prescriptive, descriptive, dia…

- `PlatformCapabilities.AIIntelligence.AICopilot` — PLAT-CAP-10. User-facing conversational AI — natural language query and recommendation. The CustomerX Chat with Data wor…
- `PlatformCapabilities.AIIntelligence.ClaudeSkills` — PLAT-CAP-11. Structured prompt playbooks — documentation and structured output generation. Skills encode governance rule…
- `PlatformCapabilities.AIIntelligence.PredictiveModels` — PLAT-CAP-12. Trained predictive and classification models. Covers fatigue scoring, churn prediction, bid optimisation, a…
- `PlatformCapabilities.AIIntelligence.PrescriptiveModels` — PLAT-CAP-13. Optimisation models that recommend or autonomously execute the best next action — budget reallocation, bid …
- `PlatformCapabilities.AIIntelligence.DescriptiveModels` — PLAT-CAP-14. Summarise what has happened — aggregating performance history, spend patterns, and engagement trends into i…
- `PlatformCapabilities.AIIntelligence.DiagnosticModels` — PLAT-CAP-15. Identify why something happened — root cause analysis, anomaly attribution, and correlation detection acros…
- `PlatformCapabilities.AIIntelligence.LangfuseTracing` — PLAT-CAP-16. AI observability — traces, evaluations, latency, and quality monitoring per agent run. Every AgentForge exe…
- `PlatformCapabilities.AIIntelligence.KnowledgeRetrieval` — PLAT-CAP-29. Retrieval-augmented generation over internal documentation, code, and governance content — chunking, embedd…
- `PlatformCapabilities.AIIntelligence.AIEvaluation` — PLAT-CAP-30. Scoring, validation, and guardrail enforcement on AI outputs — offline evaluation of prompt and model chang…

#### DataStorage
Platform capabilities defining how and where data is stored across the Madgicx stack. Covers the central data warehouse, subdomain data marts, ML feature store, and semantic layer. Each capability map…

- `PlatformCapabilities.DataStorage.DataWarehouse` — PLAT-CAP-17. Central historical store in BigQuery — ML training, trend analysis, and heavy aggregation. Holds L3-certifi…
- `PlatformCapabilities.DataStorage.DataMart` — PLAT-CAP-18. Subdomain-scoped query-optimised store for reporting, dashboards, and analytical steps. Implemented as BigQ…
- `PlatformCapabilities.DataStorage.FeatureStore` — PLAT-CAP-19. Curated ML-ready feature sets — serves low-latency features to models at inference time and point-in-time c…
- `PlatformCapabilities.DataStorage.SemanticLayer` — PLAT-CAP-20. Consistent business metric definitions across all consumers — single authoritative definition of ROAS, MRR,…

#### Governance
Platform capabilities enforcing data governance, quality, and access control across the Madgicx stack. Covers the DataHub metadata catalogue, automated data quality engine, and policy tag enforcement …

- `PlatformCapabilities.Governance.DataHubGovernance` — PLAT-CAP-21. Metadata catalogue, lineage, ownership, and policy enforcement. DataHub OSS 0.13.1 is the governance backbo…
- `PlatformCapabilities.Governance.DataQualityEngine` — PLAT-CAP-22. Automated schema, freshness, and anomaly checks on pipeline outputs. Runs after each L2→L3 promotion step. …
- `PlatformCapabilities.Governance.PolicyTagEnforcement` — PLAT-CAP-23. Runtime access control tied to DataHub policy tag classifications. Sensitivity and PII tags applied in Data…
- `PlatformCapabilities.Governance.AdminControlPlane` — PLAT-CAP-31. Operator surface for administering the platform itself — provisioning and revoking access, managing agent r…

#### Serving
Platform capabilities that deliver data, insights, and actions to end users and downstream systems. Covers self-serve analytics, frontend widgets, the Data API, alerting, and omnichannel delivery.

- `PlatformCapabilities.Serving.SupersetAnalytics` — PLAT-CAP-24. Self-serve BI, dashboards, and alert threshold configuration via Apache Superset. Consumes from the Data Ma…
- `PlatformCapabilities.Serving.FEWidget` — PLAT-CAP-25. Frontend UI component that surfaces data or triggers a user-confirm action within the Madgicx product. Cons…
- `PlatformCapabilities.Serving.DataAPI` — PLAT-CAP-26. Programmatic access layer exposing domain data as versioned REST or GraphQL endpoints. Consumed by FE widge…
- `PlatformCapabilities.Serving.AlertingAndNotification` — PLAT-CAP-27. Threshold-based and anomaly-driven alerts delivered to users or downstream systems. Consumes signals from t…
- `PlatformCapabilities.Serving.Omnichannel` — PLAT-CAP-28. Unified delivery of alerts, insights, and recommendations across all customer touchpoints — in-app, email, …


### SecurityPolicies
Madgicx Tier 1 security and AI governance policies. Each term maps one-to-one onto a numbered Tier 1 policy in the live ClickUp framework — P1, P2, P4, P5, P6, P7. P3 (Data Protection Policy) is not y…

- `SecurityPolicies.InformationSecurityPolicy` — P1 umbrella policy covering CIA triad (Confidentiality, Integrity, Availability) plus Accountability and AI Trustworthin…
- `SecurityPolicies.RiskManagementPolicy` — P2 risk management framework governing how Madgicx identifies, scores, treats, and monitors information security and AI/…
- `SecurityPolicies.AccessControlPolicy` — P4 identity and access governance policy. Principles: least privilege, RBAC, separation of duties, default deny, zero tr…
- `SecurityPolicies.LoggingMonitoringDetectionPolicy` — P5 three-pillar policy: logging + monitoring + detection. ELK stack (Elasticsearch/Logstash/Kibana) is the SIEM; Langfus…
- `SecurityPolicies.IncidentResponsePolicy` — P6 incident response policy aligned to NIST SP 800-61 six-phase lifecycle: Preparation → Detection & Analysis → Containm…
- `SecurityPolicies.AIAgenticGovernancePolicy` — P7 governance framework for all Madgicx AI agents and agentic systems — internal tools, customer-facing product agents (…

### SecurityRunbooks
Step-by-step operational runbooks for responding to security incidents, data quality failures, and agentic AI boundary violations. Runbooks are the executable layer beneath policies — they tell the on…

- `SecurityRunbooks.AgentKillSwitchRunbook` — Procedure for activating a kill switch on a rogue or boundary-violating AI agent. Graceful stop: invoke LangGraph Cancel…
- `SecurityRunbooks.EvidenceCollectionRunbook` — Chain-of-custody procedure for capturing and storing incident evidence. Evidence must be preserved from the moment an in…
- `SecurityRunbooks.NetworkAttackContainmentRunbook` — Response procedure for confirmed or suspected unauthorised access to Madgicx GCP infrastructure or lateral movement acro…
- `SecurityRunbooks.CustomerDataBreachRunbook` — Response procedure for a confirmed or suspected breach of Madgicx customer personal data. Automatically Critical severit…
- `SecurityRunbooks.CredentialCompromiseRunbook` — Response procedure for confirmed or suspected credential theft, account takeover, or credential stuffing. Immediate acti…
- `SecurityRunbooks.AIAgentCriticalContainmentRunbook` — Response procedure for a Critical or High AI/agentic incident (AGT-RISK-001 through AGT-RISK-005). Command authority fol…
- `SecurityRunbooks.MCPExploitationRunbook` — Response procedure for confirmed or suspected exploitation of a Madgicx MCP server. Known security gap KG-P7-04: MCP ser…
- `SecurityRunbooks.MaliciousArtefactRemovalRunbook` — Eradication procedure for removing malware, malicious scripts, or persistence mechanisms from Madgicx infrastructure. Er…
- `SecurityRunbooks.CredentialRotationRunbook` — Procedure for rotating credentials post-incident or on scheduled cadence. Scheduled cadence per P4: model provider API k…
- `SecurityRunbooks.AIAgentRootCauseRemediationRunbook` — Post-containment root cause analysis and remediation for AI/agentic incidents. Root cause is classified against the five…
- `SecurityRunbooks.SystemRecoveryRunbook` — Post-eradication system restoration procedure aligned to BackupAndRecoveryStandard (SEC-STD-S2). Restore sequence: (1) d…

### SecuritySOPs
Standard Operating Procedures for routine security, governance, and compliance operations at Madgicx. SOPs are the day-to-day operational layer — repeated, scheduled tasks that maintain platform secur…

- `SecuritySOPs.QuarterlyIAMAuditSOP` — Quarterly review of all GCP service account permissions, BigQuery dataset ACLs, and GCS bucket policies. Checklist: (1) …
- `SecuritySOPs.CanonicalSyncVerificationSOP` — Weekly check that governance-canonical.md in _context/ matches the deterministic output of generate_canonical.py. Proced…
- `SecuritySOPs.AgentTraceAuditSOP` — Monthly review of Langfuse agent traces to verify traceability chain integrity. Procedure: (1) Pull last 30 days of Agen…
- `SecuritySOPs.BlamelessPostMortemSOP` — Facilitation procedure for post-incident reviews after CRITICAL and HIGH incidents. Timing: CRITICAL/HIGH post-mortem co…
- `SecuritySOPs.EvidenceArchivingSOP` — Procedure for archiving evidence at incident closure. At closure: (1) Confirm all evidence is attached to the ClickUp in…
- `SecuritySOPs.TabletopExerciseSOP` — Facilitation procedure for semi-annual incident response tabletop exercises. Cadence: minimum twice per year. Requiremen…
- `SecuritySOPs.IRRolesResponsibilitiesSOP` — Operational reference detailing the two-path command model that IncidentResponsePolicy (SEC-POL-P06) defines. P6 is the …
- `SecuritySOPs.IncidentCommunicationSOP` — Procedure for managing all internal and external communications during an incident. Pre-approved templates (stored in ju…

### SecurityStandards
Technical and architectural security standards that all Madgicx platform components must comply with. Standards define the measurable baseline — they are testable, version-controlled, and reviewed on …

- `SecurityStandards.IAMProvisioningStandard` — All GCP IAM grants — service accounts, dataset permissions, bucket ACLs — must be provisioned via the mdx-gov-hub IAM re…
- `SecurityStandards.CanonicalGenerationStandard` — The governance-canonical.md must be generated deterministically from mdx-gov-hub YAML via generate_canonical.py. It must…
- `SecurityStandards.MCPToolCallValidationStandard` — All MCP tool calls from AgentForge agents to external ad platforms (Facebook Ads, Google Ads) must pass the evalTools ha…
- `SecurityStandards.IncidentMetricsStandard` — Standard defining consistent measurement of MTTD, MTTC, and MTTR across all incidents. MTTD = earliest log evidence of i…
- `SecurityStandards.VulnerabilityManagementStandard` — S1 standard defining how vulnerabilities are identified, tracked, owned, and remediated across GCP infrastructure, GKE w…
- `SecurityStandards.BackupAndRecoveryStandard` — S2 standard defining backup schedules, retention periods, RTO/RPO targets, and quarterly restore validation for all Madg…
- `SecurityStandards.VendorAndThirdPartyRiskStandard` — S3 standard defining how Madgicx assesses and manages the security and privacy risk of third-party vendors, SaaS tools, …
- `SecurityStandards.NetworkSecurityStandard` — S4 standard defining the preventive network control set — the rules, segmentation, and configuration that keep untrusted…
- `SecurityStandards.DataLossPreventionStandard` — S5 standard defining how Madgicx prevents sensitive data — customer personal data, credentials, secrets, and confidentia…
- `SecurityStandards.ChangeManagementStandard` — S6 standard defining one change process for all production systems at Madgicx, so that every change is classified, appro…
- `SecurityStandards.AcceptableUseStandard` — S7 standard setting the rules for acceptable use of Madgicx systems, tools, data, and AI capabilities by staff and contr…

### DataGovernance
Terms related to data quality, pipeline reliability, ingestion health, and attribution governance for the Madgicx data platform. These concepts are the basis for the alerts and signals produced in the…

#### Attribution
Concepts and models governing how credit for a conversion is assigned to one or more ad touchpoints across the customer journey.

- `DataGovernance.Attribution.LastClickAttribution` — An attribution model that assigns 100% of conversion credit to the last ad clicked before conversion. Simple but underva…
- `DataGovernance.Attribution.DataDrivenAttribution` — A machine-learning-based attribution model available in Google Ads and GA4 that distributes conversion credit across all…
- `DataGovernance.Attribution.MetaAttributedConversions` — Conversions reported within Meta Ads Manager based on the Meta pixel, Conversions API (CAPI), or app SDK. Subject to iOS…

#### IngestionHealth
Metrics and flags monitoring the reliability and completeness of data ingestion pipelines from all advertising and eCommerce sources. Breaches of these thresholds produce alerts in the Signals & Alert…

- `DataGovernance.IngestionHealth.DataFreshness` — The recency of ingested data relative to the current timestamp. Defined as the time elapsed since the last successful da…
- `DataGovernance.IngestionHealth.APIRateLimit` — The maximum number of API calls permitted by a platform within a given time window. Key limits: Facebook Marketing API (…
- `DataGovernance.IngestionHealth.DataGap` — A period of missing or incomplete data in an ingested dataset, caused by API outages, rate limiting, credential expiry, …
- `DataGovernance.IngestionHealth.ConversionDelay` — The latency between a conversion event occurring and it appearing in platform reporting APIs. Facebook can delay up to 7…


### DataSources
Catalogue of all external and internal data sources that feed the Madgicx platform. Each term documents the source's domain ownership, group, policy classification, warehouse statistics, and strategic…

- `DataSources.MetaAdsAPI` — Data directly from Meta's advertising platforms (Facebook and Instagram) via the Marketing API. Covers campaign performa…
- `DataSources.MadgicxAuxiliaryAdData` — Proprietary data gathered from external sources outside official APIs. Covers competitor ads, offers, product catalogues…
- `DataSources.GoogleAdsAPI` — Data imported from Google's advertising platforms (Search, Display, YouTube) via the Google Ads API. Includes clicks, co…
- `DataSources.GoogleAnalyticsGA4` — Website user behaviour and conversion data via GA4 BigQuery export. Provides traffic sources, user engagement (session d…
- `DataSources.ShopifySource` — Direct connection to client Shopify stores pulling product, customer, and order data — product IDs, titles, prices, inve…
- `DataSources.KlaviyoSource` — Connection to client Klaviyo accounts providing email and SMS marketing performance, customer segments, and lifecycle st…
- `DataSources.TikTokAdsAPI` — API-led connection to TikTok Ads Manager pulling campaign, ad group, and ad performance data — impressions, clicks, spen…
- `DataSources.MadgicxActivityLogs` — Internal PostgreSQL production database — the product's own operational database and the largest data input at approxima…
- `DataSources.IntercomSource` — Customer support data from Intercom covering contacts, conversations, and companies. Core tables: conversations (254,401…
- `DataSources.LangfuseSource` — AI agent tracing and evaluation platform. Planned to provide full AgentTrace records per θCortex agent run — prompt inpu…
- `DataSources.ClickUpSource` — Support tickets and feature requests from ClickUp. Planned to provide execution ticket data linking operational decision…

### DataWarehouseArchitecture
The value-stream-scoped BigQuery data warehouse architecture for the Madgicx platform. Three warehouse datasets exist within the BigQuery project — one per value stream (CustomerX, OperX, TrustX) — ea…

#### CustomerXWarehouse
The CustomerX value stream warehouse — the primary analytical store for all external-facing product data. Contains all ad performance, ecommerce, creative, audience, attribution, and signals data used…

- `DataWarehouseArchitecture.CustomerXWarehouse.AccountIntelligence` — Subdomain: account-level intelligence combining static and dynamic data. Static layer: account details, industry classif…
- `DataWarehouseArchitecture.CustomerXWarehouse.AudienceInsights` — Subdomain: audience composition, overlap, and performance data. Covers custom audience sizes, lookalike similarity distr…
- `DataWarehouseArchitecture.CustomerXWarehouse.AlertsAndAnomalies` — Subdomain: alert history and anomaly detection outputs. Stores threshold breach events, anomaly signals, SLA breach reco…
- `DataWarehouseArchitecture.CustomerXWarehouse.ActivityInsights` — Subdomain: user and platform activity analytics derived from the Madgicx Activity Logs source. Covers feature adoption, …
- `DataWarehouseArchitecture.CustomerXWarehouse.BudgetAndPacing` — Subdomain: budget allocation, daily pacing, and spend velocity data. Tracks budget utilisation rates, pacing deviation f…
- `DataWarehouseArchitecture.CustomerXWarehouse.AttributionAndConversion` — Subdomain: conversion attribution data across all platforms and models. Holds click-through and view-through conversion …
- `DataWarehouseArchitecture.CustomerXWarehouse.CompetitorIntelligence` — Subdomain: competitive intelligence derived from the Madgicx Auxiliary Ad Data source. Covers competitor ad creative ana…
- `DataWarehouseArchitecture.CustomerXWarehouse.WebAppAnalytics` — Subdomain: website and app user behaviour data from GA4 BigQuery export. Covers session events, traffic sources, user en…
- `DataWarehouseArchitecture.CustomerXWarehouse.ProductCatalogAndInventory` — Subdomain: Shopify product catalogue and inventory data. Covers product IDs, titles, variants, pricing, inventory levels…
- `DataWarehouseArchitecture.CustomerXWarehouse.FirmographicAndIntent` — Subdomain: firmographic, technographic, and intent signal data enriching ad account and customer profiles. Covers indust…
- `DataWarehouseArchitecture.CustomerXWarehouse.Metadata` — Subdomain: platform metadata and configuration reference data. Covers DataHub entity metadata snapshots, pipeline config…
- `DataWarehouseArchitecture.CustomerXWarehouse.ABTestingAndExperiments` — Subdomain: A/B test assignment, variant performance, and experiment result data. Covers test configurations, traffic spl…
- `DataWarehouseArchitecture.CustomerXWarehouse.ExternalFactors` — Subdomain: external market signals that contextualise ad performance — seasonality indices, public holidays by market, e…
- `DataWarehouseArchitecture.CustomerXWarehouse.CustomerCRMAndRevenue` — Subdomain: customer identity, purchase history, and revenue data combining Shopify customer records, Klaviyo engagement …

#### OperXWarehouse
The OperX value stream warehouse — holds internal operational and engineering data supporting Madgicx teams. Covers engineering documentation metadata, execution ticket analytics, OKR tracking data, a…

- `DataWarehouseArchitecture.OperXWarehouse.EngineeringOps` — Subdomain: engineering operations data — documentation metadata, code review patterns, deployment frequency, and inciden…

#### TrustXWarehouse
The TrustX value stream warehouse — holds governance, quality, observability, and compliance data. Not customer-facing ad performance data. Covers Data Quality Engine outputs, OTEL traces, CDC event a…

- `DataWarehouseArchitecture.TrustXWarehouse.DataQualityResults` — Subdomain: outputs from the Data Quality Engine (PLAT-CAP-22). Stores per-pipeline DQ check results — schema validation …
- `DataWarehouseArchitecture.TrustXWarehouse.PipelinePerformance` — Subdomain: ingestion pipeline health and performance metrics. Covers Temporal workflow execution times, Fetcher run dura…
- `DataWarehouseArchitecture.TrustXWarehouse.AuditAndCompliance` — Subdomain: immutable audit trail records for compliance and governance reporting. Covers ad action execution records (in…
- `DataWarehouseArchitecture.TrustXWarehouse.OTELTraces` — Subdomain: OpenTelemetry infrastructure traces covering service latency, error rates, and distributed tracing across the…

#### CustomerXMart
The CustomerX Data Mart — subdomain-scoped BigQuery materialised views and purpose-built tables derived from customerx_warehouse. Optimised for fast dashboard and API queries. Serves Superset, FE widg…

- `DataWarehouseArchitecture.CustomerXMart.AdPerformanceMart` — Materialised view layer for ad performance dashboards. Pre-aggregates daily and weekly campaign, ad set, and ad metrics …
- `DataWarehouseArchitecture.CustomerXMart.CustomerRevenueMart` — Materialised view layer for customer revenue and CLV reporting. Pre-joins Shopify order data with ad attribution records…

#### CustomerXFeatureStore
The CustomerX Feature Store — curated ML-ready feature sets serving low-latency features to predictive and prescriptive models at inference time, and point-in-time correct features for model training.…

- `DataWarehouseArchitecture.CustomerXFeatureStore.AccountPerformanceFeatures` — Feature set: account-level performance signals for churn prediction and bid optimisation models. Covers rolling 7d/30d/9…
- `DataWarehouseArchitecture.CustomerXFeatureStore.CreativeFatigueFeatures` — Feature set: creative-level fatigue signals for the fatigue scoring model. Covers frequency progression, CTR decay rate …



## Asset Registry

Real confirmed BigQuery tables in governed scope. L0 excluded by policy.

**BigQuery project:** `madgicx-development`

### Source: `meta_activity_logs`

**`activity-logs-staging.activity_log_events`**
URN: `urn:li:dataset:(urn:li:dataPlatform:bigquery,madgicx-development.activity-logs-staging.activity_log_events,PROD)`
Domain: `activity_logs__ad_provider_activity_logs` | Tier: L1_STANDARDIZED | Env: STAGE
L1 standardised activity log events from the Meta Ads API activity log endpoint. Records platform-side events including campaign status changes, budget modifications, audience updates, and API-reporte…
Upstream: none (L1 lineage start)
Glossary terms: `DataSources.MetaAdsAPI`, `PlatformCapabilities.Orchestration.Fetcher`, `PlatformCapabilities.Orchestration.TemporalOrchestration`, `ActivityLogs.RetentionTier`, `DataGovernance.IngestionHealth.DataFreshness`, `DataGovernance.IngestionHealth.APIRateLimit`

**`activity-logs-production.activity_log_events`**
URN: `urn:li:dataset:(urn:li:dataPlatform:bigquery,madgicx-development.activity-logs-production.activity_log_events,PROD)`
Domain: `activity_logs__ad_provider_activity_logs` | Tier: L2_NORMALIZED | Env: PROD
L2 normalised activity log events from the Meta Ads API — the production source of truth for ad provider activity. Derived from activity-logs-staging.activity_log_events via the PRISM normalisation an…
Upstream: `urn:li:dataset:(urn:li:dataPlatform:bigquery,madgicx-development.activity-logs-staging.activity_log_events,PROD)`
Glossary terms: `DataSources.MetaAdsAPI`, `PlatformCapabilities.Orchestration.Fetcher`, `PlatformCapabilities.Orchestration.TemporalOrchestration`, `ActivityLogs.ActionExecution`, `ActivityLogs.RetentionTier`, `DataGovernance.IngestionHealth.DataFreshness`


## Tag Vocabulary

Only these tags may be applied to assets in `assets.yaml`.

### Technical Tags

**FormatAndStructure**
- `data_format__JSON` — Format: JSON. Semi-structured. Common for API responses from Meta, Google, Shopify, Klaviyo. Schema …
- `data_format__Parquet` — Format: Apache Parquet (columnar). Optimized for BigQuery analytical queries. Used for L2+ processed…
- `data_format__CSV` — Format: CSV. Flat structure. Common for manual batch uploads and legacy exports. Risk: schema_drift,…
- `data_format__Avro` — Format: Apache Avro (row-based with embedded schema). Used for PRISM CDC streaming via Debezium. Sch…

**FreshnessAndScheduling**
- `update_frequency__REAL_TIME` — Freshness: Real-time via streaming (Debezium CDC, Kafka, webhook). Expected latency: <5 minutes. SLA…
- `update_frequency__ON_EXTERNAL_EVENT` — Freshness: Triggered by external event (Shopify webhook, Klaviyo update). Not on fixed schedule. θCo…
- `update_frequency__HOURLY` — Freshness: Refreshed once per hour. Expected latency: 60 min ± overhead. SLA tier: GOLD. Typical for…
- `update_frequency__DAILY` — Freshness: Refreshed once per day (02:00-05:00 UTC). Expected latency: 24h. SLA tier: SILVER. Standa…
- `update_frequency__WEEKLY` — Freshness: Refreshed once per week. Expected latency: 7 days. SLA tier: BRONZE. Used for aggregated …
- `update_frequency__ON_DEMAND` — Freshness: Manual or ad-hoc refresh. No automated SLA applies. Used for historical loads, migrations…
- `refresh_window__15m` — SLA window: 15 minutes. Alerts fire in signals_and_alerts domain if no update received. Paired with:…
- `refresh_window__1h` — SLA window: 1 hour. Standard for hourly ad performance pipelines. Paired with: update_frequency__HOU…
- `refresh_window__24h` — SLA window: 24 hours. Grafana alerts after 26h (retry buffer included). Paired with: update_frequenc…
- `refresh_window__7d` — SLA window: 7 days. Lowest freshness SLA in the platform. Paired with: update_frequency__WEEKLY.

**OwnershipAndEnvironment**
- `owner_team__DEVX_DATA` — Owner: DevX Data team (devx-data). Responsible for data wrangling, pipeline reliability, schema mana…
- `owner_team__CORE_UI_UX` — Owner: CORE UI/UX team (core-ui-ux). Covers Creative Library domain data, AI agent output datasets, …
- `owner_team__CUSTOMER_SUCCESS` — Owner: Marketing and Customer Success team (customer-success). Covers Customer Success domain includ…
- `owner_team__FINANCE_HR` — Owner: Finance and HR team (finance-hr). Covers P&L, payroll, equity, and subscription revenue. All …
- `owner_team__OPERATIONS` — Owner: Operations team (operations). Covers OKRs, SOPs, roadmaps, and execution tickets from ClickUp…
- `environment__DEV` — Environment: Development. Synthetic or sampled data. Never joins production pipelines. BigQuery IAM:…
- `environment__TEST` — Environment: Test/QA. Anonymized or masked data. Used for integration testing and DQ check validatio…
- `environment__STAGE` — Environment: Staging. Real data with restricted access. Used for pre-production validation and stake…
- `environment__PROD` — Environment: Production. Live data for operational reporting, AI inference, executive dashboards, cu…

**QualityAndLifecycle**
- `data_quality_tier__TIER_1_RAW` — Quality: TIER_1_RAW. Raw, unverified data — no quality checks applied. usage_permission=EXPLORATORY_…
- `data_quality_tier__TIER_2_VERIFIED` — Quality: TIER_2_VERIFIED. Passed automated DQ checks (schema, null rate, referential integrity, busi…
- `data_quality_tier__TIER_3_CERTIFIED` — Quality: TIER_3_CERTIFIED. All quality gates passed + devx-data steward sign-off + cross-source reco…
- `processing_stage__L0_RAW` — Stage: L0_RAW. Raw ingestion state — no transformations applied. Stored in PRISM raw zone. DataHub l…
- `processing_stage__L1_STANDARDIZED` — Stage: L1_STANDARDIZED. Standardized by PRISM — snake_case fields, types enforced, UTC timestamps, p…
- `processing_stage__L2_NORMALIZED` — Stage: L2_NORMALIZED. Normalized and enriched — business rules applied, derived metrics calculated (…
- `processing_stage__L3_WAREHOUSED` — Stage: L3_WAREHOUSED. Fully processed and loaded into BigQuery by PRISM. Partitioned, clustered, Big…
- `dq_enabled__TRUE` — DQ: Active via θCortex data quality alerts pipeline. Checks: schema, null rate, row count anomaly, r…
- `dq_enabled__FALSE` — DQ: No automated checks active. Treated as TIER_1_RAW regardless of other tags. AI agents exclude th…

**SourceAndLineage**
- `source_system__META_ADS_API` — Source: Meta (Facebook) Marketing API. Includes campaign, ad set, ad, and insights data via Graph AP…
- `source_system__GOOGLE_ADS_API` — Source: Google Ads API (GAQL). Includes campaign, ad group, keyword, and performance metrics. Trust:…
- `source_system__MADGICX_PLATFORM` — Source: Internal Madgicx platform — PostgreSQL database, PRISM pipelines, θCortex orchestration outp…
- `source_system__SHOPIFY_API` — Source: Shopify Admin REST or GraphQL API. Includes orders, products, customers, and refunds. Trust:…
- `source_system__KLAVIYO_API` — Source: Klaviyo REST API. Includes email campaign metrics, flow performance, subscriber lists, and r…
- `source_system__EXTERNAL_SCRAPING` — Source: Web scraping of external sources (competitor ad libraries, public datasets, social media sig…
- `extraction_method__API_PULL` — Extraction: Active REST/GraphQL API call on scheduled or event-driven basis. Reliability: HIGH. Fail…
- `extraction_method__WEB_SCRAPE` — Extraction: Programmatic web page content extraction. Reliability: LOW. Always results in TIER_1_RAW…
- `extraction_method__BATCH_UPLOAD` — Extraction: Bulk file transfer (CSV, Parquet, JSON, Avro). Reliability: MEDIUM. Common for historica…
- `extraction_method__CDC_STREAM` — Extraction: Change Data Capture streaming via PRISM/Debezium. Records row-level inserts, updates, an…

### Policy Tags

**BusinessCriticality**
- `criticality__HIGH` — Criticality: HIGH (P1). Underpins core business operations — ROAS reporting, Shopify order data, liv…
- `criticality__MEDIUM` — Criticality: MEDIUM (P2). Supports important but non-critical functions — weekly performance summari…
- `criticality__LOW` — Criticality: LOW (P3). Supports analytical exploration and development with no production dependenci…

**PIIClassification**
- `pii__DIRECT_IDENTIFIER` — PII: DIRECT IDENTIFIER. Contains data that directly identifies an individual — name, email, phone, g…
- `pii__INDIRECT_IDENTIFIER` — PII: INDIRECT IDENTIFIER. Contains data that can identify individuals when combined — customer IDs, …
- `pii__FINANCIAL_SENSITIVE` — PII: FINANCIAL SENSITIVE. Contains financial data linked to identifiable clients or individuals — ad…
- `pii__NOT_PII` — PII: NOT PII. Confirmed to contain no personal data. Aggregated, anonymised, or purely operational d…

**RetentionPolicy**
- `retention__30_DAYS` — Retention: 30 days then deleted or archived. Applied to transient staging data, API response buffers…
- `retention__90_DAYS` — Retention: 90 days. Applied to AI agent traces (Langfuse hot storage) and operational activity logs.…
- `retention__1_YEAR` — Retention: 1 year. Standard for curated ad performance data and campaign analytics. Aligns with busi…
- `retention__7_YEARS` — Retention: 7 years. Applied to financial records, compliance audit trails, and GDPR data subject req…
- `retention__INDEFINITE` — Retention: Indefinite. Applied to immutable audit trails (ad action execution records) and source ar…

**SensitivityClassification**
- `sensitivity__CONFIDENTIAL_SOURCE_SYSTEM` — Sensitivity: CONFIDENTIAL - SOURCE SYSTEM (P0 — most restricted). Applied to raw API responses gover…
- `sensitivity__CONFIDENTIAL_OPERATIONAL` — Sensitivity: CONFIDENTIAL - OPERATIONAL (P1). Applied to client financial performance data and clien…
- `sensitivity__INTERNAL_USE_ONLY` — Sensitivity: INTERNAL USE ONLY (P2). Applied to curated operational data for internal reporting and …
- `sensitivity__PUBLIC` — Sensitivity: PUBLIC (P3 — least restricted). Applied to non-sensitive standard advertising metrics w…

