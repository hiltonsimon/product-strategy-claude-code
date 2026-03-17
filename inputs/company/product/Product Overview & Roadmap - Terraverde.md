# Product Overview & Roadmap

**Owner:** Jess Morales
**Status:** DRAFT — this is Jess's attempt to document what we actually have vs. what we tell customers we have. Please don't share externally.

---

## Current Product Suite

Marketing calls this "one unified platform." It's three products held together by shared auth and a common design system (that's only 70% adopted).

---

### Product 1: Risk Score API

**What it is:** RESTful API that returns environmental risk scores for any lat/long coordinate or address in the continental US. Scores cover flood, wildfire, wind/hurricane, seismic, extreme heat, and land subsidence. Each hazard gets a score from 1-100 plus a confidence interval and a 10/20/30-year projection.

**Tech stack:** Go microservices (new) + some Django endpoints (old, being migrated). PostGIS for geospatial queries. ML models run on AWS SageMaker. Redis caching layer.

**What customers love:**
- Response time is fast (<200ms p95 for single-point queries, <2s for batch)
- Documentation is excellent (one of the few things we got right from day one)
- Batch API for portfolio-level assessments (up to 10K addresses per request)
- Webhook support for async results
- SDKs in Python, JavaScript, and Java

**What customers complain about:**
- No international coverage (US only). This comes up constantly.
- Subsidence model is weaker than flood/wildfire — trained on less data
- Historical data only goes back to 2018 (we need 30+ years for some actuarial use cases)
- Rate limiting is aggressive for lower tiers — some mid-market customers hit limits
- The v1 → v2 API migration in 2024 was painful for early customers. Some are still on v1 endpoints we haven't deprecated yet. Should have done this better.

**Revenue attribution:** ~55% of total ARR flows through the API (either API-only customers or API + dashboard)

**Pricing:** Usage-based with committed tiers
- Starter: $500/mo (1K queries)
- Professional: $2,500/mo (10K queries)
- Enterprise: Custom ($50K-500K/yr depending on volume + features)

---

### Product 2: Terravue Dashboard

**What it is:** Web application for non-technical users to visualize climate risk across portfolios, generate reports, and explore risk data on a map interface.

**Launched:** Q2 2024

**Tech stack:** React + TypeScript frontend. Node.js BFF (backend-for-frontend). Calls the Risk Score API internally. Mapbox GL for map visualization. Some D3.js for custom charts.

**What customers love:**
- Map visualization is genuinely beautiful — this is the thing prospects see in demos and go "wow"
- Portfolio upload (CSV/Excel) → risk assessment workflow is smooth
- PDF report generation (branded, client-ready)
- Comparison views (compare risk across sites, or same site over time)

**What customers complain about:**
- Slow with large portfolios (>500 properties). The frontend wasn't built for this scale and it shows. Known issue, on the roadmap for Q2 2026.
- Limited customization of reports — customers want to white-label, add their own sections, etc. We have basic branding but not enough.
- No role-based access control beyond admin/viewer. Enterprise customers need teams, permissions, audit logs. This is a big gap.
- The name "Terravue" — multiple customers have told us it sounds like a budget hotel chain. We're not renaming it because Marcus thinks the brand will grow into the name. He's wrong but ok.
- Mobile experience is bad. The dashboard is technically responsive but practically unusable on tablets. Some field teams want to use it on-site.

**Revenue attribution:** ~30% of ARR includes dashboard access. Many dashboard customers also use the API.

**Pricing:** Included in Professional and Enterprise API tiers, or standalone at $1,500/mo (+ per-seat fees for additional users).

---

### Product 3: Monitoring & Alerts (BETA)

**What it is:** Continuous monitoring of saved locations/portfolios with configurable threshold-based alerts. "Tell me when the flood risk for my Miami Beach property crosses 75."

**Status:** Beta since Q1 2026. 6 customers using it. None paying. Was supposed to launch Q4 2025, slipped twice.

**Tech stack:** Event-driven architecture on AWS EventBridge + Lambda. New service, built outside the monolith (one thing we did right). Alert delivery via email, Slack, and webhook. PagerDuty integration in progress.

**What beta customers say:**
- The concept is exactly what they need (especially CRE customers — this is the retention play)
- Alert fatigue is a real concern — need better tuning of thresholds and suppression rules
- Want to correlate alerts with external events ("risk went up because of Hurricane X" not just "risk went up")
- Need historical alert log / audit trail for compliance
- Integration with Terravue dashboard is incomplete — alerts show up in email but not in the dashboard yet. This is embarrassing.

**Why it's late:**
1. Original technical architecture was over-engineered (Priya wanted a custom event processing system, Raj pushed for managed services, they compromised on something that was worse than either option. Eventually rewrote it on EventBridge.)
2. The risk model refresh pipeline wasn't designed for continuous processing — it was batch-oriented. Retrofitting it for near-real-time took longer than expected.
3. Team was understaffed — only 4 engineers on this for most of 2025. Now 7 but they're still onboarding.

**GA plan:** Targeting end of Q2 2026 for general availability. Pricing TBD — leaning toward bundling with Enterprise tier to drive upgrades and improve CRE retention.

---

## Integration Layer (the actual moat)

This is what really differentiates us. We have production integrations with:

| Platform | Type | Segment | Status | Notes |
|----------|------|---------|--------|-------|
| Procore | Construction PM | CRE | GA, mature | Our best integration. Bi-directional data flow. Risk scores show up directly in Procore project dashboards |
| Autodesk Construction Cloud | Construction PM | CRE | GA, basic | Read-only. Risk data appears in project context. Customer wants write-back (e.g., flag high-risk tasks). On roadmap |
| Guidewire | Insurance underwriting | Insurance | GA, mature | Deep integration with ClaimCenter and PolicyCenter. David's team sells this hard |
| Duck Creek | Insurance underwriting | Insurance | GA, basic | Newer, less deep than Guidewire. 3 customers using it |
| Esri ArcGIS | GIS / Mapping | Municipal, CRE | GA, mature | Our most-used integration by customer count. Data layers show up directly in ArcGIS |
| Dealpath | Real estate deal management | CRE | Beta | New, 2 customers testing. Promising |
| Juniper Square | Real estate investment mgmt | CRE | Planned | On roadmap for Q3 2026. Several customers have asked |
| Salesforce | CRM | Cross-segment | GA, basic | Mostly for our own internal use but some customers embed risk data in their Salesforce |
| Slack | Notifications | Cross-segment | GA | Alert delivery for Monitoring product |

**What's missing:**
- No SAP integration (federal/enterprise ask)
- No Workday/Oracle integration (HR-adjacent, probably not worth it)
- No Tableau/PowerBI native connectors (customers want this for custom reporting)
- No Snowflake/Databricks data sharing (some insurance analytics teams want raw data in their warehouse, not just API access)

---

## Roadmap (H1 2026)

**Theme: "Ship the monitoring product and stop the bleeding in CRE"**

### Q1 2026 (current quarter)
| Priority | Item | Status | Owner |
|----------|------|--------|-------|
| P0 | Monitoring product beta stabilization | In progress | Platform team |
| P0 | Fix auth system dual-running (caused Jan outage) | In progress | DevOps |
| P1 | Large portfolio performance in Terravue (>500 properties) | Planning | Product Eng Squad 2 |
| P1 | SOC 2 Type II audit prep | In progress | IT + Angela |
| P2 | Dealpath integration GA | In progress | Integrations team |
| P2 | API v1 deprecation plan | Planning | Platform team |

### Q2 2026
| Priority | Item | Status | Owner |
|----------|------|--------|-------|
| P0 | Monitoring product GA launch | Planned | Platform team + Product Eng |
| P0 | RBAC for Terravue (enterprise requirement) | Planned | Product Eng Squad 1 |
| P1 | Planet Labs data contract renegotiation | Planned | Angela + Priya |
| P1 | Tableau/PowerBI connectors | Planned | Integrations team |
| P2 | Subsidence model v2 (improved accuracy) | Planned | ML team |
| P2 | Mobile-responsive Terravue improvements | Not started | Design + Product Eng |

### H2 2026 (tentative, subject to board strategy discussion)
- International data coverage (EU first? APAC first? TBD based on customer demand — both Hines and Everest Re are asking for APAC)
- Snowflake data sharing integration
- "Climate Action Recommendations" feature — not just "your risk is high" but "here's what you should do about it" (Jess's pet project, not yet approved)
- Juniper Square integration
- Historical data expansion (back to 2000 for actuarial use cases)

---

## Product Debt / Technical Debt Inventory

Jess's honest accounting of what we owe:

1. **Two auth systems.** The old Django session-based auth and the new OAuth2 system run in parallel. ~40% of users are still on the old system. Migration was supposed to be done by Q4 2025. It's not. Every month we delay costs us in SRE toil and increases outage risk.

2. **Microservices migration at 60%.** Some API calls go through the old Django monolith, some through new Go services. Developers have to know which path their code takes. Onboarding new engineers is harder because of this. No clear timeline for completion.

3. **Data pipeline fragility.** The ingestion pipeline processes ~2TB/day of satellite and sensor data. It works but it's held together with bash scripts and cron jobs that João's team in Lisbon understands and nobody else does. Bus factor of approximately 2.

4. **No feature flags.** We deploy features by merging to main and deploying. No ability to gradually roll out, A/B test, or quickly kill a bad feature. Jess has been asking for LaunchDarkly or equivalent since she joined.

5. **Testing coverage.** API has good test coverage (~78%). Dashboard is at ~35%. Monitoring product at ~50%. The ML models have a validation framework but it's not integrated into CI. Priya's team validates models manually.

6. **Documentation.** Internal docs are scattered across Notion, Confluence (we migrated halfway and stopped), Google Docs, and README files. No single source of truth. External API docs are good. Everything else is not.

7. **Accessibility.** Terravue dashboard fails WCAG 2.1 AA on several criteria. One municipal customer (city of Portland, in pipeline) requires ADA compliance. We'd need 4-6 weeks of focused work to fix this.
