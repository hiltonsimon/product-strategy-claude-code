# Product Strategy — Key Decisions & Open Questions

**Owner:** Jess Morales
**Status:** This is the strategy doc that should exist but doesn't formally. These are the big decisions facing the product org in H1-H2 2026. Some have preliminary answers. Most don't.

**Context:** April board meeting will likely set company direction (Series D vs. profitability push). Product strategy depends heavily on which path we take. This doc captures the decisions we can frame now.

---

## Decision 1: What is the monitoring product FOR?

**Status:** NEEDS DECISION BEFORE GA (target: end of Q2 2026)

**Options:**
| Option | Target User | Pricing | Product Shape | Business Impact |
|--------|-------------|---------|---------------|-----------------|
| (a) CRE retention tool | Existing CRE customers | Bundled with Enterprise | Lightweight, portfolio-focused, branded alerts | Fixes 18% churn (biggest business problem) |
| (b) Standalone monitoring | Asset managers, REITs | $50-150K/yr, own sales motion | Deep, configurable, enterprise-grade | New revenue stream but new sales motion needed |
| (c) Insurance product | Underwriting teams | API-first, regulatory features | Event correlation, actuarial integration, audit trails | Extends best segment but different features |
| (d) Emergency management | Municipal emergency managers | Part of municipal deal | Real-time crisis UX, mobile-first, public-facing | Deepens municipal offering but tiny segment |

**Jess's recommendation:** Start with (a), design for (b). Ship monitoring GA as a CRE retention tool bundled with Enterprise tier. But architect it so we can evolve toward standalone in H2 2026. Don't try to serve insurance or municipal until 2027.

**Arguments against:** David thinks (c) is more lucrative and insurance customers have explicitly asked. Priya thinks we should build it right for all use cases from the start (she would).

**Decision maker:** Jess proposes, Marcus decides. Targeting decision by end of March.

---

## Decision 2: Platform or product company?

**Status:** PHILOSOPHICAL BUT AFFECTS EVERY PRIORITIZATION

Right now we're a multi-product company with shared data infrastructure. A real platform would mean:
- Customers build on top of us (custom dashboards, models, embedded analytics)
- Third parties build integrations FOR us (not just ones we build)
- The data layer is the product, and applications are expressions of it

**The views:**
- **Marcus:** "We're a platform" (says this in investor meetings)
- **Priya:** "We could be, but need developer experience — APIs, sandboxes, docs, partner ecosystem. Multi-year, multi-million dollar bet"
- **David:** "I don't care what we call it. I need products that solve customer problems. 'Platform' is a fundraising word."
- **Jess:** "Act like a product company for 18 months (ship monitoring, fix retention, grow insurance). Build platform foundations quietly (better APIs, docs, extensibility). Don't promise 'platform' externally until we deliver."

**Why it matters for product:**
- If platform: invest in developer experience, partner API program, extensibility
- If product: invest in segment-specific features, UX, and integrations WE build
- The answer affects headcount allocation, tech architecture, and roadmap shape

**Jess's recommendation:** Product-first for H1-H2 2026. Platform foundations in background. Revisit platform strategy when we hit $50M ARR and have the engineering capacity.

---

## Decision 3: Where to expand first — APAC or EU?

**Status:** NEEDS DECISION BY Q3 2026 for H2/2027 planning

**The ask:**
- Hines ($1.8M, expanding) wants APAC
- Everest Re ($1.4M, expanding) wants APAC
- Lendlease ($3.2M, renewal risk) is Australian — APAC would delight them
- EU market is ahead on climate regulation — bigger long-term TAM

**The options:**
| Option | Cost | Timeline | Revenue Impact | Risk |
|--------|------|----------|---------------|------|
| Build APAC in-house | $3-5M | 12-18 months | Protect $6.4M existing ARR | Slow, expensive, quality control |
| Partner for APAC data | $500K-1M/yr | 3-6 months | Same | Less control, margin hit |
| Acquire APAC company | $5-15M | 6-12 months | ARR + team + data | Expensive, integration risk |
| Build EU first | $3-5M | 12-18 months | New market, regulatory tailwind | Doesn't address customer asks |
| Wait | $0 | — | Risk losing Hines/Everest | Cedes ground to Jupiter (already global) |

**The exec positions:**
- Priya: Build (quality control)
- David: Partner (speed to market)
- Marcus: Acquire (good Series D story)
- Angela: Wait (cash preservation)

**Jess's take:** Partner for APAC short-term (satisfy Hines/Everest), build proprietary data for key APAC markets over 12-18 months, evaluate EU in 2027. This is the "both/and" answer that costs more but reduces risk.

---

## Decision 4: How to fix CRE retention (NRR 89%)

**Status:** MOST URGENT PRODUCT PROBLEM

CRE is our largest segment (48% of ARR) with our worst retention. NRR below 100% means we're shrinking per-customer. Root causes:

1. **Transactional use pattern:** Customers buy for a specific project, get the assessment, leave until next project
2. **No ongoing value between deals:** Nothing pulls them back to the product between acquisitions
3. **Monitoring product isn't ready:** The thing that would create ongoing engagement is still in beta
4. **Per-site pricing reinforces transactional behavior:** They pay per project, so they think per project

**Product levers being considered:**

| Lever | Effort | Impact Estimate | Status |
|-------|--------|-----------------|--------|
| Ship monitoring product (bundled) | HIGH (Q2 target) | Medium-high — creates ongoing engagement | In progress |
| "Portfolio health" dashboard | MEDIUM | Medium — gives value between deals | Concept only |
| Deeper Dealpath integration | LOW-MEDIUM | Medium — embeds us in acquisition workflow | Beta with 2 customers |
| Custom report templates | LOW | Low-medium — makes us harder to replace | Not started |
| Multi-year contracts with expansion pricing | N/A (sales lever) | Medium — locks in revenue | David is exploring |
| Self-serve portfolio re-scoring | LOW | Low — makes product stickier at margins | Not started |

**Jess's recommendation:** Ship monitoring (P0), build portfolio health dashboard (P1), deepen Dealpath integration (P1), push sales on multi-year contracts. Target: get CRE NRR to 100% by Q4 2026, 110% by Q2 2027.

---

## Decision 5: Enterprise feature gap

**Status:** BLOCKING DEALS

14 enterprise customers have requested RBAC. Multiple insurance deals are blocked by SOC 2 Type II (audit Q2). Other gaps:

| Feature | Deals Blocked/Revenue at Risk | Target |
|---------|-------------------------------|--------|
| RBAC (roles, permissions, teams) | $4.8M in pipeline | Q2 2026 |
| SOC 2 Type II | $3.2M in pipeline | Q2 2026 (audit) |
| SSO (SAML/OIDC) | $1.5M in pipeline | Not on roadmap — should it be? |
| Audit logs | $1.2M blocked | Q2 2026 (with RBAC) |
| Admin console | $800K in pipeline | Not on roadmap |

**PM question:** How far up the enterprise maturity ladder do we need to climb? RBAC + SOC 2 gets us past the immediate blockers. But SSO, admin console, and enterprise-grade compliance are table stakes for $500K+ deals. Is that our market?

---

## Decision 6: Pricing model simplification

**Status:** DEFERRED FOR MONTHS, STILL PAINFUL

**Current state:** Per-site pricing (CRE), platform + API usage (insurance), annual license (municipal), per-site + monitoring (renewables). AEs get confused. Customers get confused.

**The debate:**
- Marcus wants usage-based API pricing (predictable for investor metrics)
- Jess worries it cannibalize platform revenue and creates cost uncertainty for customers
- David wants "just make it simpler — three tiers, clear escalation"
- Angela wants pricing that improves gross margin

**Options on the table:**
1. **Three tiers:** Starter / Professional / Enterprise. Segment-agnostic. Clear feature gates. Simplest to explain.
2. **Segment-specific pricing:** Keep current model but document it better. Highest revenue optimization but most complex.
3. **Usage-based + platform fee:** Base platform fee + API usage. Aligns revenue with customer value but unpredictable for customers.

**Jess's position:** Option 1 for new customers, grandfather existing customers for 12 months. But we need to do proper pricing research first — we've never actually studied willingness-to-pay.

---

## The Fantasy Roadmap (if Jess had a magic wand)

### Next 6 months:
1. Ship monitoring GA (CRE retention use case)
2. Kill the old auth system for real
3. RBAC + SOC 2 Type II
4. Run a proper product-market fit study per segment
5. Tableau/PowerBI connectors
6. Start CRE retention program (portfolio health, Dealpath)

### 6-18 months:
1. International data (partner model for speed, build plan for proprietary)
2. Enterprise features (SSO, admin, audit trails)
3. Complete microservices migration
4. Developer platform foundations (sandbox, docs, partner API program)
5. Pricing simplification
6. Self-serve trial / freemium motion

### 18-36 months:
1. "Climate Action Recommendations" product line
2. Real platform play (third-party integrations, marketplace, embedded analytics)
3. International expansion with local teams
4. Operational monitoring as distinct product (beyond alerts)

This is a path from $30M to $100M+ ARR. It's ambitious. The market is giving us a window and the question is whether we can execute.

---

## What Product Needs from the Rest of the Company

1. **From Marcus:** A decision on monitoring product positioning. A decision on pricing. A decision on international. Stop deferring.
2. **From David:** Systematic win/loss data. Customer access for research. Patience on deal-driven feature requests.
3. **From Priya:** Clear ownership boundaries with Raj. Acceptance that "80% right and shipped" beats "100% right and delayed."
4. **From Angela:** Analytics tooling budget. Contract researcher budget. Feature flag tooling budget. These are small investments with high leverage.
5. **From the Board:** Clarity on Series D vs. profitability by April. Product strategy is different depending on which path.

---

*Last updated: Feb 2026. This doc is Jess's brain dump. It represents her views, not company-approved strategy. If you're reading this and you're on the board, please understand this is the messy middle of strategy formation, not a finished plan.*
