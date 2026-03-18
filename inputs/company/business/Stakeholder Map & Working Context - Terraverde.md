# Stakeholder Map — Who You Need to Know (Product Org)

**This is the "who's who" doc Jess gives to new PMs. Updated Feb 2026.**

---

## Executive Team — How They Relate to Product

### Marcus Chen — CEO & Co-Founder
**Relationship to product:** Supportive but not deeply engaged in product details. Trusts Jess, mostly. Will occasionally drop in with a feature request from a board member or investor meeting that derails the roadmap.
**What he wants:** Big narrative wins ("we launched international," "we shipped the monitoring product"). Cares about things he can talk about in board meetings and fundraising.
**How to work with him:** Give him clear wins to announce. Shield the team from his "what if we also built X" impulses. He responds to data — if you can show him a number, he'll usually agree with the prioritization.
**Current concern:** Series D timing. Everything is viewed through "does this help the raise" lens right now.

### Priya Ramanathan — CTO & Co-Founder
**Relationship to product:** Deep, sometimes too deep. The ML pipeline is her domain and she has strong opinions about how data products should work. Will push back on product decisions that she thinks compromise scientific rigor.
**What she wants:** Technical excellence. She'd spend 100% of the roadmap on model improvements and infrastructure if she could. Allergic to "shipping something 80% done."
**How to work with her:** Respect the science. Frame product requests in terms of user outcomes, not just business metrics. When she pushes back, she's often right about technical complexity — but she under-weights urgency. You'll need to negotiate scope, not skip conversations.
**Current tensions:** Disagrees with Raj (VP Eng) on some architecture decisions. The Lisbon team (led by her friend João) reports through her, which creates organizational ambiguity.

### David Okafor — CRO
**Relationship to product:** Biggest product stakeholder outside the product org. Has a running list of features his deals need. Respectful of Jess but will escalate to Marcus if he feels product isn't moving fast enough.
**What he wants:** Features that close deals. International coverage, RBAC, deeper integrations, better performance. Will trade long-term strategy for a quarterly number if forced to choose.
**How to work with him:** He's data-driven and fair if you explain the tradeoffs. The insurance pipeline is his pride — any product improvements there earn goodwill. The CRE retention problem is something he acknowledges but feels is a product problem, not a sales problem.
**Current state:** Stretched thin covering VP Sales + CRO. Frustrated. Don't add unnecessary friction.

### Angela Park — CFO
**Relationship to product:** Indirect but she controls the budget. Will push back on headcount requests and vendor contracts.
**What she wants:** Gross margin improvement (71% → 76%), CAC reduction, burn management. She views product through the financial lens: does this feature improve unit economics?
**How to work with her:** Come with numbers. "This feature will reduce churn by X%" works. "This is the right thing for users" doesn't. She'll approve investments that have clear ROI — she's conservative, not obstructive.
**Current concern:** 14 months runway. Every spend is scrutinized.

### Raj Krishnamurthy — VP Engineering
**Relationship to product:** Jess's primary engineering partner. Good relationship, building. He joined 8 months ago from Stripe and is still establishing authority.
**What he wants:** Engineering stability, clear priorities, less context-switching. He's fighting the dual auth system, microservices migration, and incident load simultaneously.
**How to work with him:** Be clear about priorities. Don't change the sprint scope mid-sprint. He appreciates product partners who understand technical constraints and help protect engineering time from ad-hoc requests.
**Current tension:** Priya sometimes overrides his decisions. The Lisbon team reports to Priya not Raj, which means he doesn't have full control of the engineering org.

### Maria Santos — VP Customer Success
**Relationship to product:** Product's best source of customer signal. Her team is closest to the daily pain.
**What she wants:** Fewer support tickets, faster onboarding, better self-service so her team isn't hand-holding. The monitoring beta is generating support load she didn't budget for.
**How to work with her:** She's an ally. Weekly sync with her is high-ROI. Her team captures feature requests and pain points that sales misses because they happen post-sale.

---

## Key ICs You Should Know

### Dr. Wei Zhang — Senior Scientist, ML Team
Most important IC in the company. Built the core risk models. Published researcher. MIT is trying to recruit her. She makes $230K and should make $300K (Jess has flagged, Angela is in cost-discipline mode). If Wei leaves, our science team is gutted. Be nice to her. Include her in product decisions that affect model behavior.

### João Ferreira — Tech Lead, Data Engineering (Lisbon)
Priya's college friend. Leads the 12-person Lisbon team. Owns the data ingestion pipeline (2TB/day). His team's work is critical but opaque to Austin. Good engineer, independent operator. Timezone creates friction (Austin standup = 5pm Lisbon). Bus factor risk: he and one senior engineer are the only ones who fully understand the pipeline.

### Lisa Chen — Senior AE, CRE Sales
Top-performing CRE sales rep. ~$2M pipeline. Being courted by Jupiter. If she leaves, those deals go with her. Product should know about her deals — when she says "customers need X," she's usually right and the revenue impact is real.

### Sam Torres — Acting Director of Marketing
Running marketing with no VP above her since November. Won't commit to the role without VP title + comp. Marcus keeps delaying. Sam is good — her messaging instincts are sharp. Product marketing is understaffed (2 people) so product needs to help with positioning and competitive intel more than you'd normally expect.

---

## The Org Through Product's Eyes

### Engineering Teams (who does what)
| Team | Size | Lead | Product Partner | What They Do |
|------|------|------|----------------|--------------|
| Platform | 18 | Reports to Raj | PM: Chen Wei | Core API, auth, billing, microservices migration |
| Data Engineering | 16 (12 Lisbon) | João → Priya | PM: Shared | Ingestion pipelines, ETL, data processing |
| ML / Data Science | 22 | Dr. Wei → Priya | PM: Sarah K. | Risk models, satellite analysis, predictions |
| Product Engineering | 24 (3 squads) | Reports to Raj | PM: Various | Terravue, monitoring, customer features |
| Integrations | 8 | Reports to Raj | PM: Michael T. | Procore, Guidewire, ArcGIS, etc. |
| DevOps / SRE | 6 + ~8 contractors | Reports to Raj | — | Infrastructure, CI/CD, incident response |

### Known Org Tensions
1. **Platform vs. Data Engineering turf war** over who owns the ingestion pipeline. Running since 2024. Raj is trying to resolve but João reports to Priya, not Raj.
2. **Product vs. Sales on roadmap.** David wants deal-driven features. Jess wants retention-driven work. Classic startup tension. Usually resolved in weekly product-sales sync but escalates quarterly.
3. **Priya vs. Raj on authority.** Raj was hired as VP Eng but Priya still has dotted-line (or solid-line, depending who you ask) over ML and Data Engineering. Ambiguous reporting structure creates confusion.
4. **Austin vs. Lisbon.** Cultural separation. Some Austin engineers resent Lisbon's "European hours." Async communication works for code, not for brainstorming or incidents.

---

## How Decisions Get Made (the real org chart)

**Product roadmap:** Jess proposes → Jess + Raj align on capacity → David lobbies for sales needs → Priya weighs in on technical feasibility and model work → Marcus approves (or more often, doesn't object). Board sees a quarterly update.

**Feature prioritization:** Jess runs a RICE-ish framework. In practice, the top 3 priorities are usually determined by: (1) what's on fire, (2) what David's biggest deal needs, (3) what Jess thinks drives retention.

**Pricing/packaging:** Joint decision between David (sales input), Jess (product input), Angela (financial input), Marcus (final call). Marcus has been deferring pricing decisions for months. The usage-based pricing debate has been in limbo since October.

**Hiring/budget:** Angela approves headcount. Marcus has final say on senior hires. Engineering hiring goes through Raj (except ML/Data Eng which goes through Priya). Product hiring goes through Jess.

**Architecture/tech decisions:** Raj proposes, Priya has veto power (unofficial but real). This works when they agree. When they don't, it goes to Marcus who punts.

---

## Working Rhythms

| Cadence | What | Who | PM Role |
|---------|------|-----|---------|
| Daily standup | Engineering status | Eng team leads | PM attends, unblocks |
| Weekly product-sales sync | Pipeline needs vs. roadmap | Jess + David + AEs | Jess runs, PMs present |
| Weekly CS sync | Customer health + feature requests | Jess + Maria | PM attends, triages asks |
| Bi-weekly sprint planning | Sprint scope | PM + Eng leads | PM drives |
| Monthly product review | Metrics + roadmap update | Exec team | Jess presents |
| Quarterly roadmap planning | Next quarter priorities | Jess + Raj + David + Priya | Major planning exercise |
| Quarterly board update | Business + product summary | Board + execs | Jess provides product section |
