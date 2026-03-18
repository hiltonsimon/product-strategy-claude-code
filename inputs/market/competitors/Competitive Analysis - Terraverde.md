# Competitive Analysis — Product Perspective

**Owner:** Jess Morales + David Okafor
**Last updated:** Feb 2026
**Caveat:** Half of this is vibes-based from AE conversations and prospect feedback. We haven't done a proper win/loss analysis (no VP Sales, CRM data is a mess). Take with salt.

---

## Landscape Overview

Three types of players converging into our market:
1. **Pure-play climate risk startups** — us, Jupiter, One Concern, First Street
2. **Legacy incumbents** expanding into climate — Verisk, Moody's/RMS, MSCI
3. **Geospatial/satellite companies** — Planet, Orbital Insight, Descartes Labs

Nobody does exactly what we do. But everybody does *part* of what we do, and the overlaps are growing.

---

## Competitor Deep Dives

### 1. Jupiter Intelligence — PRIMARY THREAT
**Funding:** ~$110M (Series C) | **HQ:** San Mateo

**Their product vs. ours:**
| Dimension | Jupiter | Terraverde | PM Takeaway |
|-----------|---------|------------|-------------|
| Analytics depth | Best-in-class. Models to 2100 with multiple scenarios | Good. 10/20/30-yr projections | They'll always out-science us. Don't compete here. |
| UX | "Academic tool wrapped in a dashboard" (prospect quote) | Beautiful maps, clean workflow | Our advantage. Protect it. |
| Integrations | PDF/portal delivery. No workflow integration | Procore, Guidewire, ArcGIS, etc. | Our biggest differentiator. Widen the gap. |
| Speed to deploy | 6-9 months | Days to weeks | Massive advantage in mid-market |
| Price | High ($150K+ minimum) | Mid (starts at $500/mo) | We own mid-market. They own large enterprise |
| International | Yes | US only | Their advantage. Hurts us with global accounts |

**Where we win:** Mid-market, speed-to-value, anywhere integration matters
**Where we lose:** Large enterprise/government where scientific credibility decides, international deals
**Split decisions:** Insurance — depends on buyer valuing depth vs. integration

**Product implications:**
- Don't try to match their science — invest in integrations and developer experience instead
- The mid-market gap ($15K-$150K) is ours to own
- If they ever build good integrations, we have a problem. Monitor their product closely
- Hiring 2-3 climate scientists could close the credibility gap enough (Priya pushing for this)

---

### 2. First Street Foundation — BRAND THREAT
**HQ:** Brooklyn | Went commercial 2022 | **Known for:** "Flood Factor" on Realtor.com

**Their product vs. ours:**
| Dimension | First Street | Terraverde | PM Takeaway |
|-----------|-------------|------------|-------------|
| Brand awareness | Incredible. Millions of consumers know "Flood Factor" | Low outside our customer base | They get the first meeting. We need to win the second |
| Data breadth | 142M+ US properties scored | Comparable US coverage | Parity |
| Enterprise depth | Thin. Basic API, limited portfolio tools | Strong. Full platform + integrations | Our advantage. Significant gap |
| Accuracy | Directional (good enough for screening) | Institutional-grade (good enough for underwriting) | Different markets, but converging |
| Pricing | Low-mid, freemium model | Mid | They'll undercut on price. We sell on depth |

**Where we win:** Enterprise deals every time on depth, accuracy, integration
**Where we lose:** Brand. They get the first call.

**Product implications:**
- We need a "freemium" story or at least a compelling entry point. Currently our cheapest option is $500/mo. Is there a self-serve trial play?
- Their consumer brand drives enterprise inbound. We have nothing comparable. Product marketing problem.
- Watch for them building enterprise features — if they add RBAC, integrations, and portfolio tools, they become dangerous
- Potential partnership? "Use Flood Factor for screening, Terraverde for precision" — David has floated this

---

### 3. One Concern — DECLINING
**Pivoted hard to insurance 2023-2024. Struggling.**

- 30%+ engineering turnover
- Non-seismic models are derivative (licensed, not proprietary)
- Revenue growth stalled, reportedly struggling to raise
- Possible acquisition target (Verisk? Swiss Re?)

**Threat level: LOW** — but watch for acquisition by a larger player that could revive them

---

### 4. Verisk Analytics — EXISTENTIAL THREAT (future)
**Public (VRSK), ~$35B market cap. Owns ISO + AIR Worldwide.**

**The threat in PM terms:** If Verisk builds a "good enough" climate module and bundles it with their existing insurance platform at no incremental cost, our insurance segment ($9.1M ARR) is at risk. This is the "Microsoft Teams killing Slack" scenario.

**Current state:** Their climate product is vaporware. "Verisk Climate" announced but nobody's seen a working product. Tech stack is from 2008. Talent problem (climate scientists don't want to work there).

**Why it might not happen:** Organizational complexity, slow innovation, talent drain
**Why it might happen:** Deep pockets, they could acquire Jupiter or someone else, captive distribution to every insurance carrier

**David's estimate: 18-24 months before this becomes real.** We need to deepen integrations and lock in multi-year contracts before then.

**Product implications:**
- Speed matters. Every month we don't ship, we're closer to Verisk catching up
- Multi-year contracts with deep integrations create switching costs. Product should make us harder to rip out
- The integration story is what Verisk can't easily replicate (their tech is monolithic)

---

### 5. Moody's (via RMS acquisition)
**Public (MCO), ~$80B market cap. RMS is the cat modeling gold standard.**

- Global coverage (we're US only)
- Eye-watering pricing — we win on cost in mid-market
- RMS integration into Moody's has been painful (customer support degraded)
- Focused on large financial institutions/reinsurers, not our core segments

**Threat level: MEDIUM** — formidable in their lane, unlikely to invade ours

---

### 6. Planet Labs / Orbital Insight — ENABLER THREAT
- Planet has best satellite imagery. We USE them as a data input
- Neither has climate science or domain expertise
- Risk: Planet goes vertical and builds climate analytics
- Risk: A startup builds on Planet imagery + open data + AI foundation models and undercuts everyone

**Product implications:** Our moat must be domain expertise + integrations, not data or models alone. Models are getting commoditized.

---

## Positioning Matrix (Product Lens)

| Capability | Us | Jupiter | First Street | Verisk | Moody's/RMS |
|---|---|---|---|---|---|
| Integration layer | **Best** | Weak | Weak | Strong (insurance only) | Growing |
| UX / Design | **Strong** | Weak | Good (consumer) | Dated | Dated |
| Scientific depth | Good | **Best** | Good | Strong | **Strong** |
| Time to value | **Days** | Months | Hours (API) | Months | Months |
| International | None | **Yes** | None | **Global** | **Global** |
| Real-time data | **Strong** | Batch | Batch | N/A | Basic |
| Enterprise features (RBAC, etc.) | Weak | Strong | Weak | **Strong** | **Strong** |
| Price accessibility | Mid | High | **Low** | High | Very High |

**The product strategy takeaway:**
We win on **integration + speed + UX**. We lose on **international + enterprise features + scientific credibility**. The H1 2026 roadmap (monitoring GA, RBAC, performance) is fixing real competitive gaps. H2 should address international and enterprise maturity.

---

## What Keeps the PM Org Up at Night

1. **Integration moat erosion.** Jupiter or First Street could build integrations. Verisk has them in insurance. We need to widen the gap, not just maintain it.

2. **The "AI + open data" unbundling.** A startup with foundation models + FEMA + Planet imagery could replicate 70% of our risk scoring. Our moat has to be the integration layer and domain expertise, not the models themselves.

3. **Enterprise feature gap.** No RBAC, limited audit trails, no SSO (planned), weak admin controls. We're losing enterprise deals on this. Q2 RBAC is critical.

4. **No international = ceiling on growth.** Our two largest customers (Hines, Everest Re) want APAC. If Jupiter serves them and we can't, we risk losing them entirely.

5. **We've never done systematic win/loss.** We don't really know why we win or lose. Everything is anecdotal. This needs to be a Q2 priority — even before the VP Sales hire is resolved.
