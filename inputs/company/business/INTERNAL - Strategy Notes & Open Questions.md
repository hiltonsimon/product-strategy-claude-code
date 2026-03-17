# Internal Strategy Notes — MESSY, DO NOT SHARE

**This is Jess's working scratchpad. Pulled from Slack DMs, 1:1 notes, whiteboard photos, and post-meeting brain dumps. Not organized. Not endorsed by anyone. Just trying to make sense of things.**

---

## From Marcus's fireside chat at the Jan all-hands (paraphrased)

"We're at an inflection point. The market is moving in our direction — every regulatory signal, every insurance crisis, every billion-dollar weather event validates what we've been building. But we have to be honest: we're not executing as well as the market deserves. We need to ship faster, sell smarter, and decide what we're NOT going to do."

(This was the most honest thing Marcus has said internally in months. People noticed. Slack lit up.)

---

## The Big Strategic Questions (my attempt to frame them)

### Question 1: Are we a platform or a product company?

Right now we have three products that share some infrastructure but don't really compose into a "platform." A real platform would mean:
- Customers build on top of us (custom dashboards, custom models, embedded analytics)
- Third parties build integrations FOR us, not just ones we build
- The data layer is the product, and the applications on top are expressions of it

We're not there. We're a multi-product company with shared data infrastructure. Is that ok? Or do we need to become a real platform to win long-term?

**Marcus's view:** "We're a platform." (He says this in every investor meeting.)
**Priya's view:** "We could be a platform but we need to invest in developer experience — open APIs, sandboxes, documentation, a partner ecosystem. That's a multi-year, multi-million dollar bet."
**David's view:** "I don't care what we call it. I need products that solve specific customer problems. 'Platform' is a fundraising word."
**My view:** We should act like a product company for the next 18 months (ship monitoring, fix CRE retention, grow insurance) and build platform foundations quietly (better APIs, better docs, better extensibility). Don't promise "platform" externally until we can deliver it.

### Question 2: Grow segments or grow TAM?

Option A: Go deeper in our existing 4 segments. More features, more integrations, more logos. This is the "boring but effective" path.

Option B: Expand into adjacent TAMs — corporate real estate (occupiers), banks/mortgage, federal government, international. Each is a big market but requires significant investment.

**David's argument for B:** "We're leaving money on the table. I have inbound from Fortune 500 corporate real estate teams, and I have to tell them 'not yet.' That kills me."

**Angela's argument for A:** "Our unit economics are mediocre in the segments we're already in. Adding more segments spreads us thinner and makes everything worse. Fix what we have first."

**Board's view (reading between the lines from Dec meeting):** They want Option A for the next 12 months, with a structured evaluation of one new segment (probably federal government or corporate RE) in Q4 2026.

I think the board is right.

### Question 3: Build vs. buy for international expansion?

Both Hines and Everest Re have asked for APAC data. Lendlease (our largest customer, Australian company) definitely wants it. The EU market is arguably ahead of the US on climate regulation.

Options:
- **Build:** Hire a data science team to build international risk models from scratch. 12-18 months, $3-5M investment. We control quality but it's slow and expensive.
- **Buy/partner:** License international climate data from existing providers (e.g., Carto, MapTiler, or a European climate analytics company). Faster to market but we don't control the science and margins take a hit.
- **Acquire:** Buy a small European or APAC climate data company. Most expensive option but gives us team + data + customers. This is what Moody's and Verisk do.
- **Don't do it yet:** Focus on the US market, which is huge and not fully penetrated. International is a 2027+ problem.

I genuinely don't know the right answer. Priya wants to build (she doesn't trust anyone else's science). David wants to partner (speed to market). Marcus wants to acquire (it makes a good story for the D round). Angela wants to wait (cash preservation).

### Question 4: What's the monitoring product actually FOR?

This sounds dumb since we've been building it for a year but hear me out.

Is it:
a) A CRE retention tool? ("Don't churn after your project assessment — keep monitoring your portfolio.") → Pricing should be low/bundled, optimized for stickiness.
b) A standalone product for asset managers? ("Monitor your entire portfolio continuously.") → Pricing should be higher, needs its own sales motion.
c) An insurance product? ("Get alerted when risk changes on your insured properties.") → Needs different features (regulatory reporting, actuarial integration).
d) A municipal emergency management tool? ("Real-time hazard monitoring for your city.") → Totally different UX, needs to work in crisis situations.

We're trying to make it all four things and it's not great at any of them yet. I think we need to pick ONE primary use case for GA and nail it. My vote is (a) — CRE retention. It's our most urgent business problem and the use case is clearest.

---

## From my 1:1 with David (Feb 12)

He's frustrated. Direct quotes (paraphrased from memory):

"I can't be CRO and VP Sales. I'm doing both badly instead of one well. The insurance pipeline is fine because those reps are senior and self-sufficient, but CRE is suffering. Lisa [top CRE AE] told me she's had two conversations with Jupiter's recruiter. If we lose her we lose $2M+ in pipeline."

"The renewables segment could be huge but I need Jess to build the product. I can't sell vaporware. Or I mean I can — I've been doing it my whole career — but I don't want to here."

"Marcus keeps saying 'we'll hire a VP Sales after the board meeting.' The board meeting is in April. That's 2 more months of me drowning. The Palantir candidate is good but wants $400K base. The Guidewire candidate is more affordable but I'm not sure she can build a team fast enough."

### My takeaway:
David is the most important exec at the company right now (after Marcus). If he burns out or leaves, we're in serious trouble. The VP Sales hire is more urgent than anyone on the exec team except David realizes.

---

## From a Slack convo with Sam (acting VP Marketing), Feb 8

Sam: "Can I be real with you?"
Me: "Always"
Sam: "Our positioning is incoherent. We say different things to different segments, which is fine in theory — segment-specific messaging is smart. But we don't even have a coherent UMBRELLA story. When a journalist asks 'what does Terraverde do?' I get a different answer from Marcus, David, and Priya."
Me: "What answer do you give?"
Sam: "Depends who I talked to last. Usually something like 'climate risk analytics for infrastructure and real estate.' But that doesn't capture insurance. And Marcus wants me to say 'AI-powered climate platform' which means nothing."
Me: "What would you say if you could say anything?"
Sam: "'We tell you whether your buildings, your insured properties, and your infrastructure projects are going to survive climate change — and we plug that answer directly into the software you already use.' Something like that. Integration-forward."
Me: "I like that."
Sam: "Cool. Now convince Marcus to stop saying 'AI-powered platform' in every interview."

### My takeaway:
Sam is good and we should promote her. The positioning problem is real and connected to the "are we a platform or a product company" question. We need a messaging offsite.

---

## Random observations / things keeping me up at night

- **The Lendlease renewal.** $3.2M ACV. Champion moved to a different division. New contact is lukewarm. If this churns it's catastrophic for our numbers. David says he's "on it" but he's stretched thin. We need an exec sponsor strategy for top accounts.

- **Dr. Wei Zhang (Senior Scientist).** She's been here since 2020 and is the backbone of our ML models. She's published 4 papers in the last 2 years using our data (with Priya's blessing). An MIT professor reached out to her about a research position. If we lose Wei, our science team is gutted. She makes $230K. She should make $300K. I've told Priya but comp decisions go through Angela and Angela is in "cost discipline" mode.

- **The support ticket spike.** 342 tickets in January, up 18% MoM. Half of them are monitoring beta issues. But ~60 are complaints about dashboard performance with large portfolios. And ~40 are about confusing error messages from the dual auth system. These are solvable problems but nobody is prioritizing them.

- **Our NPS is 38.** Industry benchmark for B2B SaaS is ~40. We were at 42 in Q2 2025. Trending wrong direction. Insurance customers love us (NPS 52). CRE is dragging us down (NPS 28). Municipal is 35.

- **The Lisbon team timezone problem.** We have 12 engineers in Lisbon. Austin standup is at 10am CT = 5pm Lisbon. They attend but they're checking out. Async communication is good for code reviews but bad for brainstorming and incident response. The January outage happened at 2pm CT = 9pm Lisbon — only 2 of the 12 were reachable.

- **We've never done a real competitive win/loss analysis.** We have anecdotal data from AEs but nothing systematic. We don't know WHY we win or lose deals at a data level. I've asked marketing to set this up. Sam said she'll do it "when she has headcount." Chicken and egg.

---

## What I'd propose if I had a magic wand (Jess's fantasy roadmap)

**Next 6 months:**
1. Ship monitoring product GA (CRE retention use case, bundled with Enterprise)
2. Kill the old auth system for real
3. Hire VP Sales
4. Promote Sam to VP Marketing
5. Run a real product-market fit study on each segment
6. Build Tableau/PowerBI connectors (quick win, high demand)

**6-18 months:**
1. RBAC + enterprise features in Terravue
2. International data — partner model for speed, with a build plan for proprietary data in key markets
3. Federal government pilot (pick one agency, learn the procurement game)
4. Complete microservices migration
5. Developer platform foundations (sandbox environment, better docs, partner API program)

**18-36 months:**
1. Real platform play — third-party integrations, marketplace, embedded analytics
2. "Climate Action Recommendations" product — the next product line beyond risk scoring
3. Second product line for operational monitoring (beyond just risk alerts — actual asset management)
4. International expansion with local teams

This is a $100M+ ARR plan. We're at $30M. It's ambitious. But the market is giving us a window and I don't want to waste it.

---

*Last updated: Feb 14, 2026. Jess. Don't share this doc. Seriously.*
