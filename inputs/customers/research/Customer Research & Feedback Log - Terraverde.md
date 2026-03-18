# Customer Research & Feedback Log

**Owner:** User Research team (3 people, reporting to Jess)
**This doc:** Running log of research findings, customer quotes, and feedback themes. Updated as research happens. Not comprehensive — we're a 3-person team covering 4 segments.

---

## Formal Research Studies (2025)

### Study 1: CRE Due Diligence Workflow (Q2 2025)
**Method:** Contextual inquiry with 8 CRE development teams
**Key findings:**
- Risk assessment is one step in a 12-15 step due diligence process. We're optimizing for one step but not connecting to the others
- Teams maintain their own risk tracking spreadsheets OUTSIDE of Terravue because Terravue doesn't support their custom criteria
- The "show me the map" moment is real — 7 of 8 participants had a strong positive reaction to seeing their portfolio visualized. But 5 of 8 said they'd screenshot the map and paste it into PowerPoint rather than share a Terravue link. We're a screenshot tool.
- "I don't need a dashboard I log into. I need the risk data to show up where I already work — Dealpath, Excel, the investment memo." — VP Acquisitions, mid-size developer

**Impact on product:** This directly informed the Dealpath integration priority and the push to improve PDF exports. Also raised the question: should we be a "destination" product (come to Terravue) or an "embedded" product (risk data shows up everywhere)?

### Study 2: Insurance Integration Experience (Q3 2025)
**Method:** Post-implementation interviews with 6 insurance customers
**Key findings:**
- Implementation satisfaction: 4.1/5 average
- Time to value was the main complaint — average 8 weeks from contract to first production API call
- Guidewire integration was praised by all 4 customers using it. "The fact that risk scores just appear in our rating engine without our underwriters changing anything — that's the magic."
- 3 of 6 customers said they wanted raw data in their own data warehouse (Snowflake/Databricks), not just API access. "We need to run our own models on your data. The API is great for production but my actuarial team wants to play with the raw data."
- Model validation process was painful for 4 of 6. "Your methodology docs are OK but we needed 3 meetings with your data science team to satisfy our model governance committee."

**Impact on product:** Informed the Snowflake integration priority. Also raised urgency on better model documentation / validation toolkit for insurance buyers.

### Study 3: Municipal User Experience (Q4 2025)
**Method:** Ride-alongs with 4 municipal deployments (Miami Beach, Harris County, Oakland, Pinellas County)
**Key findings:**
- Usage patterns are spiky, not daily. Heavy around grant application deadlines and post-disaster, low otherwise
- End users (city planners, emergency managers) love the map visualization but struggle with everything else
- Most users discovered features by accident or via CS, not through the UI. Onboarding and discoverability are poor
- "Every time I want to show this to the city council, I have to export a PDF, then edit it in Word to add our logo and context. Can't you just let me customize the report?" — Emergency Management Director
- ArcGIS integration works but data sync is one-directional (us → ArcGIS). City GIS teams want to push THEIR data into Terravue. We can't do this.
- Post-disaster use case is compelling but the UX isn't designed for urgency. "When there's a flood, I need to see what's happening NOW, not wait for a page to load. And I need it on my phone in the field."

**Impact on product:** Informed the "emergency response mode" concept (on ideas backlog). Also exposed the bi-directional data gap with ArcGIS.

---

## Ongoing Feedback Themes (from CS tickets, sales calls, NPS surveys)

### Theme 1: "Just show me my data where I already work"
**Frequency:** High across all segments
**Evidence:**
- CRE users want data in Dealpath/Excel/PowerPoint
- Insurance users want data in Guidewire/Duck Creek/their data warehouse
- Municipal users want data in ArcGIS (and vice versa)
- Renewables users want data in their custom site selection tools

**PM interpretation:** Our integration layer is our moat AND our biggest growth lever. Every integration we build makes the product stickier and more valuable. But integration work is expensive and each one serves a narrow audience. Need to think about this as a platform investment, not feature work.

### Theme 2: "I can't customize anything"
**Frequency:** Medium-high, especially CRE and Municipal
**Evidence:**
- Report customization requests: white-label, custom sections, logo, custom risk criteria
- Dashboard customization: custom views, saved filters, team-specific configurations
- Alert customization (monitoring): custom thresholds by property type, custom notification rules
- "Your tool is beautiful but my CEO needs a specific format for board reports and I end up rebuilding everything in PowerPoint" — Portfolio Manager

**PM interpretation:** We built a beautiful but rigid product. The next phase of product maturity is customization and flexibility. This is a platform evolution signal — users want to shape the product to their workflow, not adapt their workflow to our product.

### Theme 3: "What should I DO about this risk?"
**Frequency:** Growing, especially CRE and Municipal
**Evidence:**
- "Great, my flood risk is 78. What does that mean and what should I do?" — Developer, Houston
- "Can you tell me what mitigation options exist for this level of risk?" — City Planner
- "I need to quantify the cost of NOT acting. What's the expected loss?" — Insurance Underwriter
- "If I invest in flood mitigation, will my risk score go down? Can you model that?" — Property Manager

**PM interpretation:** This is Jess's "Climate Action Recommendations" pet project. We score risk but don't help people act on it. The natural next product line is going from "here's your risk" to "here's what to do about it." This is H2 2026 at earliest, but the demand signal is real and growing.

### Theme 4: "Why did my risk score change?"
**Frequency:** Medium, growing with monitoring beta
**Evidence:**
- Monitoring alerts say "risk increased" but not why
- Users want to correlate risk changes with external events (storms, regulatory changes, construction)
- Insurance users need change attribution for regulatory reporting
- "I got an alert that risk went from 62 to 74. I need to know: was that a model update on your end or a real change in conditions? Those have very different implications." — Actuary

**PM interpretation:** Explainability is becoming table stakes. As we move from static assessments to continuous monitoring, users need to understand not just WHAT the risk is but WHY it changed. This has implications for the ML pipeline (attribution), the monitoring product (event correlation), and the dashboard (change history).

### Theme 5: "Your product is hard to share with my colleagues"
**Frequency:** Medium
**Evidence:**
- No RBAC means one login shared across teams (security issue for enterprise)
- Can't share a specific view or analysis with a colleague
- Can't embed Terravue visualizations in other tools
- "I'm the only person who logs into Terravue. Everyone else just waits for me to screenshot things and email them." — Sustainability Director

**PM interpretation:** We built a single-user tool that enterprise teams are trying to use collaboratively. RBAC (Q2 roadmap) is the minimum. Beyond that, we need sharing, embedding, and collaboration features to become a tool teams use together.

---

## NPS Verbatims (selected, Jan 2026 survey)

**Promoters (score 9-10):**
- "The Guidewire integration alone is worth the price of admission. My underwriters don't even know Terraverde exists — they just see better risk data in their workflow." — VP Analytics, Insurance
- "We've screened 80+ sites in the last year using Terraverde. Probably saved $300K in unnecessary consultant fees." — Head of Acquisitions, CRE
- "The risk map view is the best thing I've ever shown a city council. They immediately understood where the problems are." — City Planner, Municipal

**Passives (score 7-8):**
- "API is solid. Dashboard is fine. Nothing blows me away but it works." — Data Engineer, Insurance
- "I wish it were faster with large portfolios. I dread uploading our full portfolio." — Analyst, CRE
- "Good tool but the implementation took forever and we still can't get our GIS data in." — GIS Manager, Municipal

**Detractors (score 0-6):**
- "We signed up for portfolio monitoring 3 months ago and it's still in beta. Starting to feel like vaporware." — Risk Manager, CRE
- "I've submitted the same RBAC request four times. We can't roll this out to our full team without proper access controls." — CTO, Insurance
- "The subsidence model flagged our best site as high-risk. Our geotechnical survey says the site is fine. I've lost trust in that specific model." — VP Development, Renewables
- "We paid for a year of monitoring and I've gotten 47 alerts, most of which were false alarms. I've started ignoring them." — Portfolio Manager, CRE

---

## Research Backlog (what we still need to study)

| Research Question | Priority | Target | Status |
|---|---|---|---|
| Why do CRE customers actually churn? (exit interviews) | P0 | Q2 2026 | Planning |
| What does the renewables JTBD look like post-construction? | P1 | Q2 2026 | Need to recruit participants |
| How do insurance buyers evaluate us vs. status quo? (sales ride-alongs) | P1 | Q2 2026 | David is coordinating access |
| What do municipal end users actually do in the product? (usage analytics + contextual inquiry) | P2 | Q3 2026 | Depends on better analytics |
| Do we have API power users building things we should learn from? | P2 | Q3 2026 | Need API usage pattern analysis first |
| What would a "self-serve trial" experience need to include? | P1 | Q2 2026 | Jess wants this for GTM improvement |
| Alert threshold optimization research (monitoring beta) | P0 | NOW | In progress with beta users |

---

*Research team note: We're 3 researchers covering 4 segments and 3 products. The backlog is 3x what we can do. If anyone has budget for a contractor researcher, we could burn through the P1 items in one quarter. — Kaya (Lead Researcher)*
