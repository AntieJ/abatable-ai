# DD Hub

> **Status:** Discovery
> **Owner:** Anton Jidkov
> **Last updated:** 2026-03-19
> **Linear:** [Design] DD Hub

## Summary

A use-case-driven due diligence hub that combines geospatial analysis with policy, pricing, and funding insights — positioning Abatable as an end-to-end DD platform, not just a geospatial screening tool. The DD hub is the north star product direction: geo is one pillar within broader due diligence that includes country profiles, methodology guidance, credit issuance estimates, and market context. The standalone geo app ([geo-standalone-prd.md](geo-standalone-prd.md)) is stage zero — useful for customer validation and the Bregal beta. The DD hub is where the product goes next.

This may sit under a broader MMI platform re-architecture (per Lucija's input at kickoff) rather than purely under the geospatial workstream — treating it as a platform evolution opportunity alongside pricing and contact improvements.

## Goals

**Business goals**

1. Position Abatable as an end-to-end DD platform, moving beyond the "geo tool" perception to a broader value proposition that justifies MI-bundled pricing
2. Expand the addressable market beyond geo-only — investors, developers, and advisory teams all need DD context that goes beyond land suitability
3. Support a modular commercial model where geo, pricing, policy, and funding insights can be sold as a bundle (preferred) or selectively accessed

**User goals**

4. Provide L1 automated screening that combines geospatial analysis with non-geo data (policy, pricing, funding) in a single project view — reducing the need to manually assemble DD context from multiple sources
5. Enable L2 deeper analysis for single-project evaluation, with methodology-specific detail that approaches (but does not replace) specialist DD providers
6. Deliver methodology comparison across a single site — "which methodology best fits this land?" with issuance projections and forward pricing context
7. Give investors credit issuance estimates alongside land analysis, so screening produces actionable numbers (not just eligibility scores)

### Non-goals

- Replacing the existing MI product — the DD hub extends MI, it doesn't supplant it
- Building a full GIS platform — geo remains one pillar; the differentiator is the integration with market and policy context
- Replicating Sylvera/BeZero ratings — our positioning is "reduce what you send to L2 providers," not "replace L2 DD"
- Competing with insurers' internal modelling (Aon's Monte Carlo, climate scenarios) — insurance value comes through MI bundle, not standalone

## Users

| User | Role | Key needs |
|------|------|-----------|
| **Investor — Fund manager** (New Forests archetype) | Launching a carbon fund, evaluating hundreds of projects for pipeline management | Volume screening with geo + policy + pricing context; portfolio valuation / NAV for auditors; methodology coverage across ARR, REDD+, peatland |
| **Investor — Impact team** (Bregal archetype) | Screening projects pre-IC; no in-house GIS or policy research capability | Quick DD context combining land suitability with market positioning; exportable outputs for internal investment committee papers |
| **Developer — Mid-tier** | Multi-project NBS developer without full in-house science capability | Methodology guidance alongside land data; credit issuance estimates; comparative context against peer projects; stakeholder-ready reporting |
| **Advisory team** (internal Abatable or external) | Supporting DD engagements for clients | Single-project deep analysis combining geo, policy, and pricing; exportable branded DD reports |

## Team

| Role | Contributor | RACI |
|------|-------------|------|
| Product | Anton Jidkov | A |
| Design | Lucija Penko | R — DD hub design after standalone app improvements (~1 week on standalone, then moves to DD hub) |
| Knowledge / Science | Pete Wooldridge | C — data sources, methodology depth |
| Data Science | Rey Esmaielbeiki | C — benchmarking, scoring models |

## Customer context

The DD hub direction emerged from a consistent pattern across customer conversations and internal strategy sessions. No customer has asked for "just a geo tool" — every conversation pointed toward broader DD context.

**New Forests** validated the pipeline management vision most clearly: they need to screen hundreds of projects per week across ARR, REDD+, and peatland, and they want portfolio valuation / NAV capabilities that go far beyond geospatial. Their request for pricing data filtered by region, developer financial stability assessment, and methodology-specific screening all point toward a hub that integrates geo with market intelligence.

**ClimeCo** validated the L2 DD need. Their workflow (3–6 month feasibility assessments covering methodology eligibility, additionality, baseline, and financial feasibility) maps to the deeper end of what the DD hub could support. Rehana explicitly requested a Level 2 demo when the product is further developed. The reporting use case surfaced by Karina (stakeholder presentations, conference showcases) also fits the DD hub better than standalone geo.

**MoCo2 / MISA Group** reinforced that investors want methodology recommendation from land data, credit issuance estimates benchmarked against comparable projects, and Article 6 / CORSIA / Singapore standards alignment — all non-geo capabilities that sit naturally in a DD hub.

**Brainstorm (11 March):** The session consensus was explicit: "the geospatial tool is not seen as a standalone product but as one pillar within a broader due diligence process encompassing country policy, pricing trends, and project type analysis." The brainstorm generated the "investor hub" concept — geo analysis + credit issuance + methodology benchmarking + pricing + funding insights in one place. See [brainstorm-analysis.md](brainstorm-2026-03-11/brainstorm-analysis.md) §2.

**Kickoff (18 March):** L1 automated screening and the DD hub were explicitly aligned as the same concept — "a versioned, project-type-specific analysis suite that expands incrementally." Lucija raised that the DD hub may sit under a broader MMI re-architecture rather than purely under the geospatial workstream. See [meeting-notes.md](kickoff-2026-03-18/meeting-notes.md).

## Future work

Items below are scoped as DD hub features, not standalone geo features. They represent the expansion from "geo tool" to "DD platform."

- **Methodology comparison feature:** Upload a KML, receive a ranked view of eligible methodologies with issuance projections and forward pricing curves. Bryan's brainstorm idea — high-value for investors evaluating multiple methodology options for a single site. Feasible once ARR, REDD+, and IFM scorecards are built.
- **Country profiles and policy context:** Non-KML features — invasive species lists, Article 6 readiness, regulatory environment, and policy risk. Dataset already available internally (Pete). Quick wins that widen utility beyond shapefile-dependent analysis.
- **Credit issuance estimates:** Sequestration potential using Harvard dataset, growth curve modelling, and dynamic baselines. Allows the platform to answer "how many credits could this project generate?" — moving from eligibility to economics.
- **Pricing and funding insights:** Market-relative pricing data by methodology and geography, and signals on which projects are receiving funding. Powerful for investors deciding where to deploy capital. Data availability is the key constraint.
- **Exportable branded DD reports:** Polished, stakeholder-ready documents combining geo analysis, policy context, and market positioning. Per-report pricing model for advisory engagements. Surfaced by ClimeCo (Karina) and aligns with the advisory-led commercial model.
- **Portfolio valuation / NAV:** Defensible valuation methodology for auditors unfamiliar with carbon credit valuation. Three approaches discussed with New Forests: benchmark price, comparable projects, model price. Links to the broader MI product.
- **Biodiversity premiums and species mix recommendations:** Suggest species that command market premiums based on biome. Maria's brainstorm idea — differentiates from what developers can assess internally. Requires a dataset mapping species to biomes to market premiums (feasibility TBC).
- **Cluster-based peer comparison:** Group projects with similar profiles using k-means/DBSCAN, rank within clusters. Reports as percentile bands to avoid developer sensitivity. Phase 2 of benchmarking, conditional on ≥100 records per project type.
- **Monitoring and deforestation alerts:** Ongoing post-investment monitoring with near-real-time deforestation alerts. Expressed need from Bregal. Different product shape (alerting vs. analysis) but natural extension of the DD hub.

## Resources

- [Geo Standalone PRD](geo-standalone-prd.md) — the stage-zero product this builds on
- [Opportunity Solution Tree](opportunity-solution-tree.md)
- [Customer Call Summaries](context/calls/customer/call-summaries.md)
- [Brainstorm Analysis (11 March)](brainstorm-2026-03-11/brainstorm-analysis.md)
- [Kickoff Meeting Notes (18 March)](kickoff-2026-03-18/meeting-notes.md)
