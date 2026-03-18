# Go-to-Market & Messaging — Product Team Reference

**Status:** Sam's working doc since November. Jess added product context. Not formally approved by leadership. Marcus gave a thumbs-up emoji on Slack, which we're treating as approval.

---

## How We Talk About Ourselves

### The 10-second version
"Terraverde turns climate risk data into actionable intelligence for the people who build, insure, and manage physical infrastructure."

### The 30-second version
"Every building, bridge, and solar farm faces growing climate risk — flooding, wildfire, extreme heat, subsidence. But the data to quantify that risk is scattered across dozens of sources and impossible to act on. Terraverde pulls it together into a single platform that plugs directly into the tools teams already use — from Procore to insurance underwriting systems."

### The positioning tension (unresolved)
Marcus says "AI-powered climate platform." Sam says "climate risk intelligence that plugs into your existing tools." Priya says "the environmental data layer." David says "whatever closes the deal."

Sam's best attempt at a unified version: *"We tell you whether your buildings, your insured properties, and your infrastructure projects are going to survive climate change — and we plug that answer directly into the software you already use."*

Product team likes this. Integration-forward, outcome-oriented, segment-spanning.

---

## Segment Messaging (PM-Annotated)

### CRE Developers
**Core message:** "Stop spending $80-150K and 3 months on environmental due diligence per site. Get institutional-grade climate risk assessments in 48 hours."

**What product needs to deliver on:**
- Speed: 48-hour turnaround is real for single sites. Portfolio assessments take longer and this isn't always clear to prospects
- Integration: Procore integration is the demo hero. Dealpath and Juniper Square need to ship to extend this story
- Monitoring: "We don't just give you a report, we watch the site" — can't say this at scale until monitoring GAs
- Reports: PDF exports are good but customers want more customization. Not on roadmap yet

**Messaging things that affect product:**
- "Climate change" is polarizing in TX/FL. We say "environmental risk." Product copy needs to follow this — no "climate change" in the UI, use "environmental risk" and "resilience" language
- "48 hours vs. 3 months" is our best hook but only true for single-site assessments. Need to be honest about portfolio timelines

### Insurance
**Core message:** "Real-time climate risk data that supplements your cat models and feeds directly into your underwriting workflow."

**What product needs to deliver on:**
- "Supplement, don't replace": Positioning AGAINST RMS/AIR backfires. Product must integrate with them, not compete
- Guidewire/Duck Creek integration is the closer. Deepening these integrations is strategically critical
- Model validation: insurance buyers scrutinize methodology. We need better documentation, backtesting tools, and regulatory reporting
- SOC 2 Type II: larger carriers won't engage without it. Audit Q2 2026

### Municipal
**Core message:** "Turn 40 years of siloed city data into one dashboard."

**What product needs to deliver on:**
- ArcGIS integration is the anchor. It's good but needs to be better (real-time sync, two-way data flow)
- Implementation is too bespoke. Need templatized municipal deployment to improve margins
- Grant application support: we're doing this as consulting. Could partially productize it
- Public-facing portal: municipalities want citizens to look up their address. Would need new product surface

### Renewables
**Core message:** "Don't wait 4 years in an interconnection queue to discover your site has risk."

**What product needs to deliver on:**
- Subsidence model is our weakest and it's what renewables cares most about
- No interconnection queue data integration yet (David's top ask for this segment)
- Operational monitoring for existing assets doesn't exist yet
- AEs selling here came from real estate and are adapting messaging on the fly

---

## Sales Motion (for product context)

```
Inbound (60%)              Outbound (40%)
    |                          |
    v                          v
 Website / Content /        AE outreach /
 Conference leads           Partner referrals
    |                          |
    +------ SDR qualifies -----+
                |
                v
         AE discovery call
                |
                v
         Technical demo (SE + AE)
         [show them their own data on a map — this is THE move]
                |
                v
         Pilot / POC (30-60 days)
         [free for enterprise, paid for mid-market]
                |
                v
         Procurement / Legal (avg 47 days)
                |
                v
         Closed Won
         [62 days mid-market, 187 days enterprise]
```

**Product involvement in sales cycle:**
- **Demo:** SEs use Terravue. The "show their own data on a map" moment is our highest-converting demo move. Product needs to keep the demo path frictionless — any UX friction in the first 10 minutes of Terravue kills deals
- **POC:** Free for enterprise, paid mid-market. Product team supports POC setup for large deals. This is manual and doesn't scale. Need a self-serve POC flow
- **Pilot → Production:** Implementation team (5 people) does onboarding. Average time-to-value is 6 weeks for enterprise. Too long. Goal: 3 weeks by end of 2026
- **Integration setup:** Often the longest part. Procore/Guidewire integrations need dedicated engineering support. The integrations team (8 people) is a bottleneck

---

## Pricing (the mess that product needs to weigh in on)

| Segment | Model | Typical Deal | Product Implications |
|---|---|---|---|
| CRE mid-market | Per-site ($8-15K) | $30-50K/yr | Transactional = low stickiness. Monitoring could fix this |
| CRE enterprise | Platform + per-site | $150-300K/yr | Need RBAC, better performance, enterprise admin |
| Insurance | Platform + API | $200-500K/yr | API quality is critical. Need Snowflake/data sharing |
| Municipal | Annual license | $50-150K/yr | Need templatized deployment, lower implementation cost |
| Renewables | Per-site + monitoring | $30-80K/yr | Need subsidence model improvements, monitoring |

**Open pricing debate:** Marcus wants usage-based API pricing. Jess thinks it'll cannibalize platform revenue and create unpredictable costs for customers. This has been unresolved since October.

**Product's pricing concern:** Our pricing model varies so much by segment that even AEs get confused. If we can't explain our own pricing, customers definitely can't. Need simplification, but nobody wants to touch it because every change affects existing customers.

---

## GTM Metrics (PM should know these)

| Metric | Value | Context |
|--------|-------|---------|
| Pipeline coverage | 3.2x (target: 4x) | Light |
| Win rate | 28% overall | Insurance 34%, CRE 24%, Muni 31%, Renewables 22% |
| Avg sales cycle | 94 days (target: 75) | Enterprise drags this up |
| CAC | $47K blended | Insurance $82K, CRE $31K |
| CAC payback | 14 months (target: <12) | Too long |

**Why PMs should care:** If CAC payback is 14 months and CRE NRR is 89%, we're losing money on many CRE customers. Product improvements to retention (monitoring, portfolio health, better engagement) directly affect unit economics. This isn't just a sales problem.

---

## What's Broken (Product Can Help Fix)

1. **Self-serve gap:** No way for a prospect to try the product without talking to sales. A free tier or trial could drive mid-market inbound and reduce CAC
2. **Demo dependency:** The "show their data on a map" demo is powerful but requires an SE. Could we build a self-serve "upload your portfolio and see risk" experience?
3. **Time to value:** 6 weeks for enterprise onboarding is too long. Integration setup is the bottleneck — could we make integrations self-service?
4. **Retention toolkit:** CS has no product tools to identify at-risk accounts. No usage-based health scores, no automated re-engagement, no in-app prompts
5. **Win/loss data:** We can't do win/loss analysis because CRM data is bad. Could product capture usage data that helps us understand WHY customers stay or leave?

---

*Sam's note: Please hire a VP Marketing. I'm holding this together with vibes and Google Docs. Everything above is directional, not data-backed, because nobody fills in the CRM fields correctly. If you want better GTM strategy, start with better data. And hire a VP Marketing. Please.*
