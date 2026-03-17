# Terraverde — Financial Summary & Key Metrics

**Source:** Finance team (CFO: Angela Park)
**Period:** FY2025 actuals + Q1 2026 preliminary
**Confidentiality:** Internal only — do NOT share outside company without Angela's approval

---

## Revenue

### ARR Progression
| Period | ARR | QoQ Growth | YoY Growth |
|--------|-----|------------|------------|
| Q1 2024 | $16.2M | — | — |
| Q2 2024 | $17.1M | 5.6% | — |
| Q3 2024 | $17.8M | 4.1% | — |
| Q4 2024 | $18.9M | 6.2% | — |
| Q1 2025 | $20.4M | 7.9% | 25.9% |
| Q2 2025 | $23.1M | 13.2% | 35.1% |
| Q3 2025 | $26.3M | 13.9% | 47.8% |
| Q4 2025 | $29.5M | 12.2% | 56.1% |
| Q1 2026 (prelim) | $30.8M | 4.4% | 51.0% |

**Note on Q4 2025 spike:** $3.2M of the Q4 jump was the Lendlease enterprise deal closing. Without that, QoQ growth would have been ~5.8%. The Q1 2026 slowdown is partly seasonal (insurance renewals cluster in Q2/Q3) and partly the sales team disruption from Rachel's departure.

### Revenue by Segment (Q4 2025)
| Segment | ARR | % of Total | YoY Growth |
|---------|-----|-----------|------------|
| Commercial Real Estate | $14.2M | 48% | 42% |
| P&C Insurance | $9.1M | 31% | 68% |
| Municipal Government | $3.5M | 12% | 35% |
| Renewable Energy | $2.7M | 9% | 140% |

### Revenue Mix Concerns:
- Top 10 customers = 44% of ARR. Too concentrated. If Lendlease doesn't renew that's an 11% hit.
- CRE is our largest segment but has the worst retention. Insurance is our best segment but grows slowly.
- Municipal revenue is lumpy due to grant funding cycles.
- Renewables is growing fast but from a tiny base — it'll take 2+ years to be material.

---

## Unit Economics

### Blended Metrics
| Metric | Value | Benchmark (B2B SaaS) | Status |
|--------|-------|-----------------------|--------|
| Gross Margin | 71% | 75-85% | Below target — data costs are high |
| Net Revenue Retention (NRR) | 112% | 110-130% | OK but segment variance is huge |
| Gross Revenue Retention (GRR) | 88% | 85-95% | Acceptable |
| CAC Payback | 19 months | 12-18 months | Too long |
| LTV/CAC | 3.8x | >3x | Passing but not great |
| Magic Number | 0.72 | >0.75 | Below efficient threshold |

### NRR by Segment (this is the real story):
| Segment | NRR | GRR |
|---------|-----|-----|
| Insurance | 134% | 96% |
| CRE | 89% | 82% |
| Municipal | 108% | 92% |
| Renewables | N/A (too new) | N/A |

CRE NRR below 100% means we're shrinking in our largest segment on a per-customer basis. This is the single biggest financial risk in the business.

### Gross Margin Detail:
71% is below where we want to be. The drag is:
- Satellite imagery licensing: ~$2.1M/year (Planet Labs, Maxar contracts)
- Third-party data feeds: ~$1.4M/year (FEMA, USGS, state-level data, some of which is theoretically free but requires expensive ETL)
- Cloud infrastructure (AWS): ~$3.8M/year (this seems high — Priya's team is investigating)
- Data labeling contractors: ~$800K/year

Angela's target is 76% gross margin by end of 2026. The plan is to reduce satellite imagery costs (renegotiating Planet Labs contract in Q2) and optimize cloud spend.

---

## Expenses & Burn

### Monthly Burn Rate: ~$2.8M
### Cash on Hand: ~$39M (as of Jan 2026)
### Implied Runway: ~14 months (if nothing changes)

### Expense Breakdown (FY2025 annualized):
| Category | Annual Spend | % of Total |
|----------|-------------|------------|
| People (salary + benefits) | $28.4M | 60% |
| Cloud / Infrastructure | $3.8M | 8% |
| Data licensing | $3.5M | 7% |
| Sales & Marketing | $4.2M | 9% |
| Office / Facilities | $2.1M | 4% |
| Contractors | $2.8M | 6% |
| Legal / Professional | $1.1M | 2% |
| Other (travel, events, misc) | $1.6M | 3% |
| **Total** | **$47.5M** | **100%** |

### Revenue vs. Expenses (FY2025):
- Recognized Revenue: ~$24.8M (note: recognized ≠ ARR — timing of bookings vs. recognition)
- Total Expenses: ~$47.5M
- Net Loss: ~$(22.7)M
- That's worse than FY2024 net loss of $(18.2)M. We're spending faster than we're growing. Board is aware.

### Path to Profitability Scenarios (Angela's model):

**Scenario A: "Growth Mode"**
- Raise Series D ($40-50M) in Q3 2026
- Continue investing in sales + product
- Hit $55M ARR by end of 2027
- Breakeven by mid-2028
- Risk: What if the round doesn't come together? What if macro deteriorates?

**Scenario B: "Discipline Mode"**
- No new fundraise
- Cut burn to $2.2M/month (requires ~40 person RIF, mainly in engineering and G&A)
- Hit $38M ARR by end of 2027 (slower growth)
- Breakeven by Q1 2028
- Risk: Losing key talent, falling behind competitors, demoralizing the company

**Scenario C: "Strategic Exit"**
- Engage a banker in H2 2026
- Position for acquisition by Verisk, Moody's, or MSCI
- Likely valuation: 8-12x ARR = $235-355M
- Risk: Might be "too small to acquire" for the big players. Might get a lowball offer.

Board hasn't formally decided but the vibe is "try for Scenario A, have Scenario B as backup, keep Scenario C in back pocket."

---

## Key Metrics Dashboard (monthly tracking)

### January 2026:
| Metric | Actual | Target | Status |
|--------|--------|--------|--------|
| New ARR Booked | $412K | $600K | Miss |
| Churned ARR | $(187K) | <$(150K) | Miss |
| Net New ARR | $225K | $450K | Miss |
| Pipeline Created | $3.8M | $4.5M | Miss |
| Win Rate (all segments) | 32% | 38% | Miss |
| Avg Sales Cycle (days) | 94 | 75 | Miss |
| Gross Margin | 70.2% | 72% | Miss |
| NPS | 38 | 40 | Close |
| Support Ticket Volume | 342 | — | Up 18% MoM |
| Platform Uptime | 99.91% | 99.95% | Miss |

**January was rough.** The sales team disruption from Rachel's departure is showing up in the numbers. Pipeline creation and win rate are both down. Support tickets are up because of the monitoring beta issues. Uptime miss was a 47-minute outage on Jan 19 (the old auth system had a certificate expiry that nobody caught — classic).

### February 2026 (preliminary, partial month):
Signs of recovery — two insurance deals in late-stage pipeline, one large CRE expansion. David thinks February will hit $550K+ new ARR but I'll believe it when it closes.

---

## Cap Table (simplified)

| Holder | Ownership % | Notes |
|--------|-------------|-------|
| Founders (Marcus + Priya) | 22.3% | Priya has slightly more than Marcus (she pushed for this in the seed round) |
| Employee Option Pool | 12.8% | ~8% allocated, ~4.8% unallocated. Getting thin. |
| Convective Ventures (Seed) | 6.2% | Mostly passive now |
| Buoyant Capital (A lead) | 15.1% | Linda Zhao on board. Helpful on insurance intros |
| Meridian Growth (B lead) | 18.4% | James Okonkwo on board. Pushing for profitability |
| TerraFirma Ventures (C lead) | 16.7% | Sarah Lindström on board. Wants to lead the D round if it happens |
| Munich Re Ventures (C strategic) | 4.9% | Strategic value — helps with insurance sales. Mostly quiet on governance |
| Other angels / minor investors | 3.6% | |

Last 409A valuation (Sept 2025): $12.40/share → ~$310M post-money implied
Current "street" estimate: probably $280-340M depending on who you ask. The Q4 revenue jump helps but January numbers don't.
