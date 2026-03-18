# User Personas & Jobs to Be Done

**Owner:** Jess Morales (Head of Product)
**Last updated:** Feb 2026
**Source:** Mix of user research interviews (n=34 across segments, Q3-Q4 2025), AE anecdotes, CS call transcripts, and some educated guessing. The user research team is 3 people — they're doing what they can.

---

## Persona 1: "The Dealmaker" — CRE Acquisition Lead

**Who they are:**
VP of Development or Head of Acquisitions at a mid-to-large commercial real estate developer. Usually 35-50, often ex-finance or ex-brokerage. Has a pipeline of $50M-500M projects. Reports to a CEO or President who cares about speed.

**Name we use internally:** "Sarah at Hines" (based on an actual user who's been very generous with feedback)

**Environment:**
- Lives in Excel, Dealpath, and Procore
- Evaluates 20-50 potential sites per quarter, commits to 3-8
- Has a team of 2-5 analysts who do the groundwork
- Currently pays $80-150K per environmental consultant assessment, waits 6-12 weeks per site

**Jobs to Be Done:**

| Job | Frequency | Current Solution | Our Fit |
|-----|-----------|-----------------|---------|
| Screen potential acquisition sites for red flags | Weekly | Environmental consultants + gut feel + Google Earth | Strong — our "triage" use case, 48 hrs vs 3 months |
| Present climate risk data to investment committee | Monthly | Consultant PDF reports, manually compiled | Strong — branded PDF exports, portfolio views |
| Monitor existing portfolio for emerging risks | Ongoing | They don't. At all. Maybe an annual consultant review | This is the monitoring product opportunity |
| Satisfy investor/lender climate risk requirements | Per-deal | Scramble. Consultants, manual data gathering | Growing — we make this easy |
| Compare sites against each other on risk | Per-deal | Manual. Spreadsheets with consultant data | Strong — comparison views in Terravue |

**Key insight from research:**
"I don't care about your ML models or your data science. I care about two things: (1) will this site flood, and (2) will my insurance costs go through the roof. Give me that answer fast and I'll pay for it." — VP Dev, mid-size developer, Houston

**What they love about us:** Speed. The demo where we show their own portfolio on a map in the first meeting. The Procore integration.

**What frustrates them:** Dashboard is slow with large portfolios. They use us per-project and don't see ongoing value between acquisitions (our retention problem). The per-site pricing model means there's no "always on" relationship.

**Product opportunities:**
- Monitoring product (when it ships) is the retention play
- "Portfolio health score" that gives continuous value between deals
- Deeper Dealpath integration to embed risk data in the acquisition workflow
- White-label report customization (enterprise asks for this constantly)

---

## Persona 2: "The Underwriting Analyst" — Insurance Data Lead

**Who they are:**
Head of Underwriting Analytics or Senior Actuary at a mid-tier P&C carrier ($1-20B GWP). Quantitative, skeptical, rigorous. Needs to defend every model input to regulators. 40-55, has been in insurance for 15+ years.

**Name we use internally:** "James at Markel" (composite of several insurance users)

**Environment:**
- Lives in Guidewire/Duck Creek, Excel, R/Python, internal actuarial models
- Deals with regulatory scrutiny on model inputs
- Uses RMS or AIR for cat modeling — these are sacred, don't touch
- Frustrated by the lag time on cat model updates (annual/quarterly vs. our weekly)

**Jobs to Be Done:**

| Job | Frequency | Current Solution | Our Fit |
|-----|-----------|-----------------|---------|
| Supplement cat models with real-time risk data | Daily (in the pricing engine) | RMS/AIR batch updates + manual adjustments | Core use case — API feeds directly into rating engine |
| Identify overexposed properties in portfolio | Quarterly | Manual portfolio review + RMS outputs | Strong — portfolio-level risk aggregation |
| Respond to regulatory questions about climate risk pricing | Ad-hoc (but increasing) | Scramble. Pull data from multiple sources, write memos | Growing — "show them our dashboard" |
| Monitor emerging risks on insured properties | Ongoing | They mostly don't, until a loss event | Monitoring product opportunity |
| Validate model inputs for actuarial sign-off | Per-implementation | Internal model validation team | We provide methodology docs + backtesting support |

**Key insight from research:**
"I've been doing this for 22 years and I've never seen the data environment change this fast. FEMA maps are useless in half my coverage areas. I need something that updates faster than annually. But I can't just plug in any black box — my regulators will eat me alive." — Chief Actuary, regional carrier

**What they love about us:** API quality. Guidewire integration. The "supplement, don't replace" positioning. Our willingness to do model validation with their team.

**What frustrates them:** They want historical data going back 30+ years (we only have 2018+). The sales cycle takes too long from THEIR side (internal approvals). They want to see our methodology in more detail before buying. SOC 2 Type II gap (we have Type I, audit for II is Q2 2026).

**Product opportunities:**
- Historical data expansion (back to 2000) — actuarial use cases need this
- Snowflake/Databricks integration for teams that want raw data in their warehouse
- Regulatory reporting templates (pre-built for common filings)
- "Risk change alerts" through monitoring product — huge for proactive portfolio management

---

## Persona 3: "The City Planner" — Municipal Government Lead

**Who they are:**
City Resilience Officer, Director of Emergency Management, or City Planner. Often overworked, underfunded, and dealing with aging technology. Personally mission-driven. 35-55.

**Name we use internally:** "Maria in Miami Beach" (based on our biggest municipal account)

**Environment:**
- Lives in ArcGIS (if they're lucky), Excel, SharePoint, paper files
- Data is scattered across departments — GIS from 2009, paper flood records, engineering spreadsheets
- Budget comes from federal grants (FEMA BRIC, HUD CDBG-DR) or is scraped from the general fund
- Reports to a City Manager who reports to elected officials who want results yesterday

**Jobs to Be Done:**

| Job | Frequency | Current Solution | Our Fit |
|-----|-----------|-----------------|---------|
| Understand which neighborhoods are most at risk | Ongoing | Outdated FEMA maps + tribal knowledge | Strong — we update what FEMA hasn't in 15 years |
| Apply for federal resilience grants | Annual cycle | Consultants + manually compiled data | Strong — we've helped win $47M in BRIC grants |
| Respond to constituent questions after events | Post-disaster | Scramble. Press conferences with incomplete data | Moderate — dashboard helps but needs crisis UX |
| Plan long-term infrastructure investments | Multi-year | Consultant studies, academic partnerships | Moderate — our projections help but they need more guidance |
| Unify data across departments | Ongoing | They don't. Each department has its own system | Strong — ArcGIS integration bridges the gaps |

**Key insight from research:**
"I know more about the flood risk in this city than any model will tell me. What I need is a way to SHOW other people — the city council, FEMA, the public — in a way they can't argue with. Give me the map. Give me the numbers. Let me make the case." — Emergency Management Director, Gulf Coast county

**What they love about us:** Seeing their own data unified for the first time. Grant application support. Case studies from peer cities.

**What frustrates them:** We talk like a SaaS company and they need hand-holding. Implementation is too long (6 weeks avg for enterprise setup, but municipalities need 3-4 months with training). Scope creep is partly our fault — we promise flexibility and they take it. Payment terms (net-90) are standard for them but painful for us.

**Product opportunities:**
- Templatized municipal deployment (reduce bespoke implementation)
- Grant application toolkit (partially productize the consulting we're doing anyway)
- Public-facing risk portal (let citizens look up their address — municipalities love this for constituent engagement)
- Emergency response mode in dashboard (different UX for crisis situations vs. planning)

**Honest PM note:** Every municipal customer is a custom project right now. Until we productize this segment, we're doing $300/hr consulting disguised as SaaS. The monitoring product could help but needs different UX for emergency management vs. the planning use case.

---

## Persona 4: "The Site Scout" — Renewable Energy Developer

**Who they are:**
VP of Development or Site Selection Lead at a solar/wind developer. Technical but commercially oriented. Evaluating 50-200 potential sites, developing 5-15. Younger than other personas — 28-42.

**Name we use internally:** "Alex at [no dominant account yet]"

**Environment:**
- Lives in GIS tools, custom site selection databases, Excel
- Dealing with 3-5 year interconnection queues — every site decision has massive time cost
- Evaluates land availability, grid capacity, solar irradiance/wind resource, environmental risk, permitting feasibility
- Environmental risk was historically a checkbox, not a deep analysis

**Jobs to Be Done:**

| Job | Frequency | Current Solution | Our Fit |
|-----|-----------|-----------------|---------|
| Screen sites for environmental red flags early | Weekly | Basic FEMA flood check + Google Earth + gut | Strong — multi-hazard screening in one query |
| De-risk sites for project finance documentation | Per-project | Environmental consultants ($40-80K) | Strong — faster and cheaper |
| Monitor sites during 3-5 year development cycle | Ongoing | They don't | Monitoring product (when it ships) |
| Assess risk for operational assets (post-construction) | Ongoing | Insurance assessments, ad-hoc | Future opportunity — not built yet |

**Key insight from research:**
"We had a site in West Texas — spent two years in the interconnection queue, $4M in development costs. Then the soil assessment came back with subsidence risk that would've required $8M in additional foundation work. We killed the project. If we'd known in month one, we'd have picked a different site and saved two years." — VP Development, mid-size solar developer

**What they love about us:** Speed. Multi-hazard in one platform. Affordable for screening-stage work.

**What frustrates them:** We don't integrate with their specific tools (mostly custom/internal). No interconnection queue data integration. Subsidence model is our weakest (and it's the one they care most about for solar). No operational monitoring yet.

**Product opportunities:**
- Interconnection queue data integration (show risk alongside grid capacity data)
- Improved subsidence model (ML team has this on the roadmap)
- Operational monitoring for existing solar/wind assets (natural monitoring product extension)
- PPA risk analysis (how does site risk affect power purchase agreement terms?)

---

## Persona 5: "The Exec Sponsor" — cross-segment

**Not a buyer persona but critical to understand.**

These are the C-level or VP-level executives who approve the purchase. They don't use the product. They care about: ROI, risk reduction, competitive advantage, regulatory compliance, and how it makes them look to THEIR boss (board, investors, mayor).

**What they need from us that we don't always provide:**
- ROI calculator / business case template (we have a rough one, needs work)
- Executive dashboard / summary view (Terravue is built for analysts, not executives)
- Benchmark data ("how does our risk profile compare to peers?")
- Quarterly business review materials that show value delivered

**PM takeaway:** We sell to practitioners but budget comes from executives. We need better "executive surfaces" in the product — summary views, ROI tracking, benchmark comparisons. This is on the ideas backlog but hasn't been prioritized.

---

## Research Gaps (what we still don't know)

1. **Why do CRE customers actually churn?** We have hypotheses (transactional use, no ongoing value) but no systematic exit interview data. User research team is planning a churn study for Q2 2026.

2. **What does the renewable energy JTBD look like post-construction?** We're guessing about the operational monitoring use case. Need to interview 8-10 operators of existing solar/wind assets.

3. **How do insurance buyers actually evaluate us vs. the status quo?** We know win/loss at a high level but not the detailed decision criteria. Need ride-alongs on sales calls.

4. **What do municipal end users (not buyers) actually do in the product?** Usage data shows low DAU after initial setup. Are they using it differently than we expect? Need contextual inquiry.

5. **Do we have power users we don't know about?** Some API customers might be building things on top of us that we should learn from. No systematic tracking of API usage patterns beyond volume.
