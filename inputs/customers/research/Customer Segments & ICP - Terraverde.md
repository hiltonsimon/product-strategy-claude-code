# Customer Segments & Ideal Customer Profiles

**Owner:** David Okafor (CRO) / Jess Morales (Head of Product)
**Last meaningful update:** Oct 2025
**Note:** The segment splits below use Q4 2025 numbers. Finance is supposed to send updated Q1 2026 numbers but hasn't yet.

---

## Segment 1: Commercial Real Estate Developers

**ARR:** $14.2M (48% of total)
**Customer count:** 87 accounts (but top 10 = 62% of segment ARR)
**Average deal size:** $163K ACV (skewed heavily — median is closer to $85K)
**Sales cycle:** 4-8 weeks for mid-market, 6-11 months for enterprise
**Churn:** 18% annual (BAD — see notes below)

### ICP:
- Mid-to-large developers with $50M+ annual project pipeline
- Active in climate-exposed geographies (Gulf Coast, Florida, California, Pacific NW)
- Has an in-house risk or sustainability team (even if it's one person)
- Currently spending on environmental consultants or has been burned by a climate event
- Uses Procore or Autodesk Construction Cloud (our integrations are strongest here)

### Buyer Personas:
- **Primary:** VP of Development / Head of Acquisitions — cares about speed of due diligence and defensibility of investment decisions
- **Secondary:** Sustainability Director / ESG Lead — cares about reporting and compliance, often the internal champion
- **Blocker:** CFO — sees us as a cost center unless we can quantify avoided losses

### Top Accounts:
| Account | ACV | Status | Notes |
|---------|-----|--------|-------|
| Lendlease | $3.2M | Healthy but took 11 months to close | Largest deal ever. Will it renew? Unclear. Champion (their VP Sustainability) just moved to a different division |
| Hines | $1.8M | Expanding | Using us for US + starting to ask about Australia/APAC. We don't have APAC data yet. This could be a problem |
| Tishman Speyer | $980K | At risk | Low usage last 2 quarters. CS flagged. David is doing an exec sponsor call in March |
| Greystar | $720K | Stable | Multifamily focused. Good reference customer |
| Trammell Crow | $650K | New (Q3 2025) | Too early to tell |

### Why Churn Is High:
The honest answer is that many CRE customers buy us for a specific project or portfolio assessment, get what they need, and don't come back until their next big acquisition cycle. We're transactional in a segment where we should be embedded.

What we're trying:
- Continuous monitoring product (when it actually launches) should increase stickiness
- "Portfolio health" dashboard that gives ongoing value between acquisitions
- Multi-year contracts with built-in expansion (David hates discounting but might have to)

### Competitive Notes:
- **Jupiter Intelligence** — our main competitor here. Better brand, weaker integrations. They win on name recognition with Fortune 500 CRE firms. We win on mid-market and speed.
- **First Street Foundation** — went commercial in 2023. Strong flood data but narrow (no wildfire, no seismic, no subsidence). More of a data provider than a platform. Some customers use both us and First Street, which is annoying.
- **Environmental consultants** (AECOM, Arcadis, etc.) — the incumbent. We're displacing them on speed and cost but they still win when the customer needs a "name brand" report for regulatory filings.

---

## Segment 2: Property & Casualty Insurance

**ARR:** $9.1M (31% of total)
**Customer count:** 23 accounts
**Average deal size:** $396K ACV
**Sales cycle:** 9-14 months (kill me)
**Churn:** 4% annual (excellent)

### ICP:
- Mid-tier P&C carriers ($1-20B GWP)
- Active in property lines (homeowners, commercial property, specialty)
- Has a data science or analytics team in underwriting
- Currently using RMS or AIR for cat modeling and looking to supplement
- Frustrated with the lag time on traditional cat model updates (we update weekly, they update annually or quarterly)

### Buyer Personas:
- **Primary:** Head of Underwriting Analytics / Chief Actuary — cares about model accuracy and regulatory defensibility
- **Secondary:** CTO / Head of Data — cares about API quality and integration with existing systems
- **Blocker:** Chief Underwriting Officer — conservative, needs proof we won't introduce model risk. Often wants a 6-month pilot before committing

### Top Accounts:
| Account | ACV | Status | Notes |
|---------|-----|--------|-------|
| Markel | $1.6M | Strong | Our longest insurance customer (since 2023). Great reference. |
| Everest Re | $1.4M | Expanding | Started with US property, now looking at international. Same APAC data gap problem as Hines |
| [Lloyd's Syndicate - NDA] | $1.1M | Stable | Can't name publicly. London market. |
| CSAA Insurance | $890K | Healthy | AAA-affiliated. Strong wildfire use case |
| Cincinnati Financial | $780K | New (Q4 2025) | Just signed, implementation in progress |

### Why This Segment Works:
- Massive pain point — carriers are literally exiting states because they can't price risk. We help them stay.
- Sticky — once our data is in their pricing models, switching cost is very high
- Land and expand — start with one line of business, expand to others
- Reinsurance tailwind — reinsurers are demanding better data from cedants, which pushes carriers to buy tools like ours

### Why Growth Is Slow:
- Sales cycles are brutal. Insurance is a conservative industry. Every deal requires security review, model validation, actuarial sign-off, legal review, sometimes regulatory review.
- We lost Rachel Kim (VP Sales who built this book) in Jan 2026. She took two senior insurance AEs. We're rebuilding.
- We need SOC 2 Type II (have Type I, audit for Type II is scheduled for Q2 2026). Some larger carriers won't even talk to us without it.

### Competitive Notes:
- We don't directly compete with **RMS** (now Moody's) or **AIR** (Verisk) — we complement them. But there's a risk that Moody's builds something similar in-house now that they own RMS. Verisk too.
- **One Concern** pivoted hard to insurance in 2024 and is struggling. Heard they might be acquired or shut down. Not a real threat right now.
- **Descartes Underwriting** — parametric insurance platform, different model but some overlap in data sourcing. They're a potential partner honestly.

---

## Segment 3: Municipal Governments

**ARR:** $3.5M (12% of total)
**Customer count:** 14 accounts (cities/counties)
**Average deal size:** $250K ACV (but wildly variable — from $45K to $800K)
**Sales cycle:** 6-18 months (procurement is procurement)
**Churn:** 8% (but sample size is small so this number is noisy)

### ICP:
- Cities/counties with population 100K-2M
- In climate-exposed regions (coastal, flood plains, wildfire interface)
- Has received or is applying for federal resilience funding (FEMA BRIC, HUD CDBG-DR, EPA climate grants)
- Has a GIS team (even a small one)
- Ideally has an existing Esri ArcGIS deployment (our integration is good here)

### Buyer Personas:
- **Primary:** City Resilience Officer / Director of Emergency Management
- **Secondary:** City CTO or IT Director
- **Influencer:** City Manager / Mayor's office (political will matters)
- **Funder:** Federal grant program officer (they literally decide if the money exists)

### Top Accounts:
| Account | ACV | Status | Notes |
|---------|-----|--------|-------|
| City of Miami Beach | $800K | Complex | Largest muni deal. Funded by FEMA BRIC grant. Scope keeps expanding. They want custom flood modeling for specific neighborhoods. We're losing money on this contract |
| Harris County, TX | $520K | Stable | Post-Harvey flood management. Good use case, published a case study |
| City of Oakland | $380K | Healthy | Wildfire + seismic. Interesting multi-hazard use case |
| Pinellas County, FL | $290K | At risk | Champion left the county government. New director isn't sure they need us |

### The Honest Assessment:
This segment is strategically important but operationally painful:
- **Pros:** Incredible case studies, civic impact narrative investors love, builds brand credibility, positions us for the $300B+ federal infrastructure spending wave
- **Cons:** Long sales cycles, net-90 (sometimes net-120) payment terms, constant scope creep, requires dedicated implementation support, grant-funded = unpredictable revenue timing, sometimes we literally have to help them write the grant application to fund our own deal

David's take: "We should do 3-5 flagship municipal deals really well and stop trying to scale this segment until the monitoring product is ready."

Marcus's take: "Every board meeting Linda asks about our civic impact metrics. We need the municipal story."

Jess's take: "We need to productize the municipal offering — right now every deal is bespoke and we're doing $300/hr consulting disguised as SaaS."

---

## Segment 4: Renewable Energy Developers

**ARR:** $2.7M (9% of total)
**Customer count:** 31 accounts
**Average deal size:** $87K ACV
**Sales cycle:** 3-6 weeks (fastest of any segment!)
**Churn:** Too early to measure (most customers signed in 2025)

### ICP:
- Solar and wind developers with 1GW+ pipeline
- Active in ERCOT, CAISO, PJM, or MISO interconnection queues
- Has a site selection or land acquisition team
- Doing greenfield development (not just acquiring operating assets)

### Buyer Personas:
- **Primary:** VP of Development / Head of Site Selection
- **Secondary:** Project Finance lead (they care about risk for financing docs)
- **No real blocker** — deals are small enough to close without executive approval usually

### Top Accounts:
Honestly no dominant accounts yet. Biggest deal is $180K with a solar developer in Texas. Lots of $30-80K deals. This is a volume game so far.

### Why We're Excited:
- 140% YoY growth (from small base but still)
- Fastest sales cycle of any segment
- Interconnection queue backlog is 2,600 GW nationally — these developers NEED to make better site decisions upfront because the cost of a bad site is 3-5 years of wasted queue position
- Natural expansion path: site selection → construction monitoring → operational risk management (we only do step 1 today)
- Less competitive — Jupiter and First Street aren't focused here

### Why We're Cautious:
- Small deal sizes — hard to build a big business at $87K ACV
- Renewables market is cyclical and policy-dependent (IRA extension uncertainty)
- We need to build specific features for this segment (interconnection queue data integration, PPA risk analysis) and product hasn't prioritized it yet
- The expansion path to "operational risk management" requires the monitoring product, which is... in beta

### Open Question:
Should we invest heavily in this segment or stay opportunistic? David wants to hire 2 dedicated renewables AEs. Jess wants to build the product first. Marcus is noncommittal. This needs to be decided by Q2 2026.

---

## Segments We've Explored and Passed On (for now):

1. **Federal Government (DoD, DOE, etc.)** — TAM is huge but FedRAMP certification would cost $500K-1M and take 12-18 months. Not worth it yet. Revisit at $50M ARR.

2. **Banks / Mortgage Lenders** — They need climate risk for lending decisions but the regulatory framework (OCC guidelines) is still evolving. Early conversations with two regional banks went nowhere. Revisit in 2027.

3. **Agriculture** — Crop risk is adjacent to what we do but the data requirements are totally different (soil data, weather patterns, crop models). Would need to build a new product line. Not our game.

4. **Corporate Real Estate (occupiers, not developers)** — Large companies assessing climate risk for their office/warehouse portfolios. A few inbound leads from Fortune 500 sustainability teams. Could be interesting but we haven't pursued it. Might overlap with CRE segment.
