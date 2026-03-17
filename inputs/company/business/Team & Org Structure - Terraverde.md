# Team & Organizational Structure

**~280 employees + ~40 contractors**
**Last reorg:** September 2024 (when Jess joined and product/design was restructured)
**Next reorg:** probably soon if we do the RIF in Scenario B (please god no)

---

## Executive Team

### Marcus Chen — CEO & Co-Founder
- Background: McKinsey (2 years) → Atmos Advisory (small climate consultancy, 4 years, became partner) → Founded Terraverde in 2019
- Strengths: Incredible fundraiser. Can walk into any room and sell the vision. Good relationships with board and investors. Genuinely passionate about climate.
- Weaknesses: Tends to say yes to everything (new segments, new features, new hires) and leave the prioritization to others. Not a natural operator — the company has outgrown his management style and he knows it. Decision-making can be slow on anything that doesn't involve external storytelling.
- Comp: $285K base + standard founder equity
- Board wants him to hire a COO. He's "open to it" but hasn't started a search.

### Priya Ramanathan — CTO & Co-Founder
- Background: PhD in Geospatial ML, UT Austin (2019) → Co-founded Terraverde
- Strengths: Brilliant engineer. Built the original platform from scratch. Deep expertise in satellite imagery analysis and climate modeling. The ML pipeline is her baby and it's genuinely best-in-class.
- Weaknesses: Hates managing people and doesn't hide it well. The microservices migration was her call and it's 60% done after 2+ years. Delegates infrastructure decisions to VP Eng (Raj) but then second-guesses him. Spends too much time in the code for a CTO of a 280-person company.
- Comp: $275K base + slightly more equity than Marcus (she negotiated this in the seed round)
- Should probably transition to Chief Scientist and let a hired CTO run engineering. Everyone thinks this except Priya.

### David Okafor — CRO
- Background: Verisk (8 years, rose to SVP of Insurance Analytics) → Joined Terraverde 2023
- Strengths: Built the entire insurance sales channel from zero to $9.1M ARR. Deep Rolodex in insurance. Good strategic thinker. The insurance team loves him.
- Weaknesses: Stretched way too thin since Rachel left. Covering CRO + interim VP Sales + some VP BD functions. Quality of management is suffering — the CRE and renewables reps feel neglected.
- Comp: $310K base + 0.8% equity + commission plan
- Keeps telling Marcus to hire a VP Sales but wants veto on the candidate. This has been going on for 2 months.

### Angela Park — CFO
- Background: PwC (6 years) → FP&A at Datadog (3 years) → VP Finance at a climate tech startup that got acquired → Joined Terraverde 2024
- Strengths: Rigorous. Built real financial infrastructure (the FP&A function didn't exist before her). Good with the board. Thinks clearly about scenarios.
- Weaknesses: Can be overly conservative — sometimes her risk analysis paralyzes decision-making. Doesn't fully understand the product (her words, not mine).
- Comp: $295K base + 0.6% equity

### Jess Morales — Head of Product
- Background: Google (PM, 4 years, Maps team) → Convoy (Head of Product, freight logistics) → Brief stint at a climate startup that pivoted → Joined Terraverde Q2 2024
- Strengths: Actually good at product management. Trying to introduce real prioritization frameworks. Understands the integration story better than anyone on the exec team. Third Head of Product in two years and the first one who might stick.
- Weaknesses: Inherited a roadmap that's 60% tech debt and 40% feature requests from top accounts. Hasn't been able to fully assert product's independence from sales-driven development. Still learning climate domain expertise.
- Comp: $280K base + 0.5% equity
- Has been pushing for a product offsite to align on strategy. Marcus keeps postponing it.

### Raj Krishnamurthy — VP Engineering
- Background: Stripe (Staff Engineer → Engineering Manager, 5 years) → Joined Terraverde Aug 2025
- Strengths: Knows how to run engineering at scale. Bringing structure to what was a pretty chaotic org. Good at hiring.
- Weaknesses: Only been here 8 months — still building credibility. Priya sometimes overrides his decisions on architecture. Hasn't fully earned trust of the Lisbon team who were used to reporting directly to Priya.
- Comp: $305K base + 0.4% equity

---

## Department Breakdown

### Engineering (94 people)

**Reporting to Raj Krishnamurthy (VP Eng), with Priya having dotted-line oversight on ML/data science**

Teams:
- **Platform Team** (18 people) — Core API, auth, billing, infrastructure. Raj's priority. Owns the microservices migration.
- **Data Engineering** (16 people, 12 in Lisbon) — Ingestion pipelines, data processing, ETL. João Ferreira (Priya's friend from college) is the tech lead. This team is good but operates somewhat independently due to timezone + the Priya relationship.
- **ML / Data Science** (22 people) — Risk models, satellite imagery analysis, prediction algorithms. Priya's domain. Senior Scientist is Dr. Wei Zhang (ex-NOAA), who is probably the most important IC in the company.
- **Product Engineering** (24 people) — Terravue dashboard, monitoring product, customer-facing features. Split into 3 squads. Quality varies.
- **Integrations** (8 people) — Build and maintain integrations with Procore, Autodesk, Guidewire, Esri, etc. Understaffed for how important this work is.
- **DevOps / SRE** (6 people + ~8 contractors) — Infrastructure, CI/CD, monitoring, incident response. Running two auth systems in parallel is giving them grief.

**Known issues:**
- Platform and Data Engineering have a turf war over who owns the ingestion pipeline. It's been going on since 2024. Raj is trying to resolve it but João reports to Priya not Raj, which complicates things.
- The microservices migration is 60% done. Some API calls hit the old Django monolith, some hit new Go services. The two auth systems (old session-based, new OAuth2) running in parallel caused the January outage.
- Tech debt is significant. Jess estimates 60% of the current roadmap is tech debt paydown vs. 40% new features. The product engineering teams spend a lot of time working around legacy code.

### Sales & Business Development (34 people)

**Reporting to David Okafor (CRO) — VP Sales position is OPEN**

Teams:
- **Insurance Sales** (8 AEs + 2 SDRs) — David's original team. Lost 2 AEs when Rachel left. Performing well despite the disruption. Best win rates.
- **CRE Sales** (7 AEs + 3 SDRs) — Was Rachel's team, now reporting to David directly. Morale is mixed. The top performer (Lisa Chen, no relation to Marcus) is being courted by Jupiter.
- **Renewables Sales** (3 AEs + 1 SDR) — Small but scrappy. David wants to hire 2 more AEs here. Jess wants to build the product first.
- **BD / Partnerships** (4 people) — Partner relationships (Procore, Esri, etc.), channel sales exploration. Doing good work but under-resourced.
- **Sales Ops** (3 people) — Salesforce admin, reporting, deal desk. Understaffed.
- **Solutions Engineering** (3 people) — Technical pre-sales. Critically understaffed — they're in every enterprise deal and burning out.

**Known issues:**
- Only 8 of 22 AEs are hitting quota. This is partly market conditions, partly the Rachel departure, and partly that quota was set too aggressively for 2025.
- The VP Sales search is urgent. David can't cover both roles. He's interviewing two candidates — one from Palantir (strong but expensive) and one from Guidewire (insurance domain but less startup experience).
- Lisa Chen (top CRE AE) needs to be retained. She's underpaid relative to market and knows it. David has put in a retention package request but HR is slow-walking it.

### Customer Success & Support (28 people)

**Reporting to VP Customer Success: Maria Santos (joined 2023)**

Teams:
- **Enterprise CS** (8 CSMs) — Named accounts, QBRs, expansion
- **Mid-Market CS** (6 CSMs) — Pooled model, digital-touch
- **Implementation** (5 people) — Onboarding new customers, integration setup
- **Support** (9 people, including 3 contractors) — Tier 1/2 support, mostly via Zendesk

Maria is solid but overwhelmed. Support ticket volume is up 18% MoM due to monitoring beta issues. The implementation team is a bottleneck — average time to go-live is 6 weeks for enterprise, which is too long.

### Product & Design (18 people)

**Reporting to Jess Morales (Head of Product)**

- 5 Product Managers
- 7 Designers (UX + Visual)
- 3 User Researchers
- 2 Product Analysts
- 1 Technical Writer (just hired, first one ever — our documentation is terrible)

Jess reorganized this team when she arrived. It was previously PMs embedded in engineering teams with no central product function. The reorg was needed but created some friction with engineering leads who were used to running their own roadmaps.

### Marketing (11 people)

**No VP Marketing since November 2025. Sam Torres (Director) is acting.**

- Content (3 people) — Blog, whitepapers, case studies
- Demand Gen (3 people) — Paid, events, webinars
- Product Marketing (2 people) — Positioning, competitive intel, sales enablement
- Brand / Comms (2 people) — PR, social, brand
- Marketing Ops (1 person) — HubSpot, attribution, reporting

Sam is doing a decent job but won't commit to the acting role permanently without the VP title and comp. Marcus won't approve until after the April board meeting because he wants to "assess the broader leadership team needs." This is frustrating everyone.

### G&A (31 people)

- Finance (Angela + 8) — FP&A, accounting, billing
- Legal (2 in-house + outside counsel) — Contracts, IP, compliance
- HR / People (6) — Recruiting, people ops, L&D (L&D is one person who's been here 3 months)
- IT (4) — Internal systems, security
- Office / Facilities (3) — Austin HQ, Lisbon coordination

---

## Org Debt & Open Questions

1. **The CTO question.** Priya is a brilliant scientist-engineer but the CTO role at a 280-person company is a management job. She should probably be Chief Scientist with a hired CTO. Nobody will say this to her directly. Raj was hired partly to absorb some CTO functions but the reporting structure is ambiguous.

2. **The Lisbon team.** 12 engineers in a different timezone, reporting through João who reports to Priya (not Raj). They're productive but culturally separate. Some Austin engineers resent that the Lisbon team "gets to work European hours and doesn't attend all-hands." This is a management failure, not a Lisbon failure.

3. **The VP Sales gap.** This is the most urgent hire. Every week without a VP Sales costs us pipeline. David is a great CRO but cannot also be VP Sales.

4. **The VP Marketing gap.** Less urgent but the Sam situation needs resolution. Either promote Sam or hire externally. The limbo is bad for the team.

5. **The COO question.** Marcus needs operational support. The company is too big for him to be CEO + de facto COO. Board has been pushing this for 6 months. No search has started.

6. **Engineering management layer.** We have 94 engineers but only 8 engineering managers. The spans of control are too wide. Raj wants to promote 3-4 senior engineers to management but Priya is resistant ("we can't afford to lose ICs to management").
