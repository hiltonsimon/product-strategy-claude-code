# Product Metrics & Health Dashboard

**Owner:** Jess Morales + Product Analytics (team of 2)
**Period:** Q4 2025 actuals + January 2026
**Note:** Our analytics infrastructure is immature. Some of these numbers are from Mixpanel, some from backend logs, some from manual counting. Take precision with a grain of salt — trends are directional.

---

## Product-Level Health

### Risk Score API
| Metric | Value | Trend | Target | Notes |
|--------|-------|-------|--------|-------|
| Monthly API calls | 4.2M | ↑ 12% QoQ | — | Healthy growth, insurance driving most volume |
| P95 latency | 187ms | ↔ Stable | <200ms | Good. One of our best product metrics |
| Error rate | 0.3% | ↑ from 0.2% | <0.5% | Slight increase from microservices migration edge cases |
| Active API customers | 89 | ↑ from 78 | — | |
| % on v1 (deprecated) | 15% | ↓ from 22% | 0% by Q4 2026 | Slow migration but trending right |
| Developer satisfaction (survey) | 4.2/5 | ↔ | >4.0 | Annual dev survey, n=42. Docs rated highest |
| Top feature request | International coverage | — | — | By a mile. Then historical data expansion |

### Terravue Dashboard
| Metric | Value | Trend | Target | Notes |
|--------|-------|-------|--------|-------|
| MAU | 1,847 | ↑ 8% QoQ | — | |
| DAU | 312 | ↔ Flat | — | Flat is a problem. Means people check in then leave |
| DAU/MAU ratio | 16.9% | ↓ from 18.2% | >25% | Bad. Not a daily-use tool for most users |
| Avg session length | 7.2 min | ↔ | — | Short. Most usage is "look up, download report, leave" |
| Portfolio uploads/month | 340 | ↑ 15% QoQ | — | Healthy — this is the core workflow |
| Report exports/month | 890 | ↑ 22% QoQ | — | Good signal — people share our reports with stakeholders |
| Support tickets (dashboard) | ~100/mo | ↑ 18% MoM | <80 | Performance complaints dominate |
| Top complaint | "Slow with large portfolios" | — | — | >500 properties = painful. Known, on roadmap |
| RBAC requests | 14 enterprise customers | — | — | Blocking deals, on Q2 roadmap |

**PM analysis:** Dashboard is a "check-in" tool, not a workflow tool. The low DAU/MAU suggests people aren't living in it — they come when they need a specific answer and leave. The report export growth is actually our best engagement signal. We should lean into the "deliverable" use case (generate materials for stakeholders) rather than trying to be a daily dashboard.

### Monitoring & Alerts (Beta)
| Metric | Value | Trend | Target | Notes |
|--------|-------|-------|--------|-------|
| Beta customers | 6 | — | 15 by GA | Need to recruit more beta users |
| Alerts configured | 47 | — | — | Across 6 customers, avg ~8 per customer |
| Alerts triggered/week | ~35 | — | — | Some customers getting too many → alert fatigue |
| False positive rate | ~18% | — | <10% | Too high. Threshold tuning needed |
| Avg time to acknowledge alert | 4.2 hrs | — | <1 hr | Are they useful if people take 4 hours to look? |
| Feature: alert-event correlation | Not built | — | — | Top beta request. "Why did my risk go up?" |
| Feature: dashboard integration | Incomplete | — | Must-have for GA | Alerts in email but not Terravue. Embarrassing |

**PM analysis:** The monitoring product has a concept-value gap. Users say they want it, beta engagement metrics say they're not using it urgently. Either (a) the alerts aren't actionable enough, (b) the alert quality (false positives) is eroding trust, or (c) continuous monitoring isn't as urgent as users thought it would be. We need honest beta user interviews before GA, not just ship and hope.

---

## Business Metrics (PM-relevant subset)

### Retention & Engagement by Segment

| Segment | NRR | GRR | NPS | DAU/MAU | Avg ticket/customer/mo |
|---------|-----|-----|-----|---------|----------------------|
| Insurance | 134% | 96% | 52 | 24% | 0.8 |
| CRE | 89% | 82% | 28 | 14% | 2.1 |
| Municipal | 108% | 92% | 35 | 11% | 1.4 |
| Renewables | N/A | N/A | N/A | 18% | 0.6 |
| **Blended** | **112%** | **88%** | **38** | **16.9%** | **1.3** |

**The story these numbers tell:**
- **Insurance is our best product-market fit.** High retention, high NPS, decent engagement, low support burden. They use the API, it works, they expand.
- **CRE is our worst product-market fit despite being our largest segment.** NRR below 100% = shrinking per customer. NPS 28 = they'd leave if switching costs were lower. High support tickets = the product doesn't serve them well enough.
- **Municipal is engaged but low-frequency.** DAU/MAU of 11% means they check in monthly, not daily. Grant cycles drive usage spikes.
- **Renewables is too new to read** but early signals (low tickets, decent DAU/MAU) are ok.

### Usage Patterns (from Mixpanel, Jan 2026)

**Top 5 features by usage:**
1. Single-address risk lookup (API) — 78% of all API calls
2. Portfolio upload + batch assessment — 14% of API calls
3. Map visualization (Terravue) — 92% of dashboard sessions include this
4. PDF report export — 48% of dashboard sessions
5. Site comparison — 23% of dashboard sessions

**Features nobody uses:**
- The "trends over time" chart in Terravue — 3% of sessions. Either it's undiscoverable or not useful
- Custom alert thresholds in monitoring beta — most users left defaults. Suggests the defaults need to be smarter
- The Salesforce integration — only 4 customers active. Should we keep maintaining it?

**Power user patterns:**
- Insurance API users tend to be high-volume, automated (100K+ calls/month)
- CRE users tend to be bursty — heavy usage during deal evaluation, silence between deals
- Municipal users tend to be seasonal — spikes around grant deadlines and post-disaster

---

## Platform Health

| Metric | Value | Target | Status |
|--------|-------|--------|--------|
| Platform uptime | 99.91% | 99.95% | ❌ Miss — Jan outage (47 min, auth cert expiry) |
| Deployment frequency | 3.2/week | 5/week | Below target |
| Mean time to recovery | 38 min | <30 min | ❌ Miss — Jan outage skewed this |
| Test coverage (API) | 78% | 85% | Acceptable but not great |
| Test coverage (Dashboard) | 35% | 70% | ❌ Bad |
| Test coverage (Monitoring) | 50% | 80% | ❌ Not GA-ready |
| Open bugs (P0/P1) | 23 | <15 | ❌ Growing |
| Eng velocity (story points/sprint) | Declining ~8% over 3 sprints | — | Concerning |

**PM analysis on declining velocity:**
The dual auth system, microservices migration, and increasing bug count are dragging down velocity. Engineers are spending more time on workarounds and incident response than feature delivery. The tech debt paydown work isn't glamorous but it's load-bearing — if we cut it to ship more features, velocity will drop further.

---

## Customer Health Signals (Product-relevant)

### Accounts to Watch
| Account | ARR | Signal | Product Action Needed |
|---------|-----|--------|----------------------|
| Lendlease | $3.2M | Champion moved divisions. Low usage Q4 | Exec sponsor strategy + APAC data (their #1 ask) |
| Tishman Speyer | $980K | Usage down 40% over 2 quarters | CS flagged. Need discovery call to understand why |
| Hines | $1.8M | Expanding BUT asking for APAC | If we can't deliver APAC by renewal, risk of Jupiter taking them |
| Pinellas County | $290K | Champion left county government | New director is skeptical. Need to re-sell value |
| Lisa Chen's pipeline | ~$2M | Top CRE AE being courted by Jupiter | If she leaves, these deals go with her |

### Top Feature Requests (consolidated from CS, sales, support)

| Request | # of Customers Asking | Segment | Revenue at Risk | Status |
|---------|-----------------------|---------|----------------|--------|
| International coverage (APAC) | 8 | CRE, Insurance | $6.4M | H2 2026 (maybe) |
| RBAC / enterprise permissions | 14 | All enterprise | $4.8M (blocked deals) | Q2 2026 roadmap |
| Tableau/PowerBI connectors | 11 | Insurance, CRE | $2.1M | Q2 2026 roadmap |
| Large portfolio performance | 9 | CRE | $3.2M | Q1-Q2 2026 roadmap |
| Historical data (pre-2018) | 6 | Insurance | $2.8M | H2 2026 (maybe) |
| White-label reports | 7 | CRE | $1.9M | Not on roadmap |
| Mobile dashboard | 5 | CRE, Municipal | $0.8M | Deprioritized |
| Snowflake/Databricks integration | 4 | Insurance | $1.6M | H2 2026 |

---

## January 2026 Monthly Review (the rough one)

| Metric | Actual | Target | Delta |
|--------|--------|--------|-------|
| New ARR Booked | $412K | $600K | -31% |
| Churned ARR | $(187K) | <$(150K) | -25% |
| Net New ARR | $225K | $450K | -50% |
| NPS | 38 | 40 | Close |
| Support tickets | 342 | <280 | +22% |
| Platform uptime | 99.91% | 99.95% | Miss |
| Monitoring beta users | 6 | 10 | -40% |

**Why January was rough:** Sales team disruption (Rachel departure), monitoring beta generating support tickets, auth system outage, seasonal slowdown. February preliminary data looks better — two insurance deals in late-stage pipeline.

---

*Product analytics note: We really need to invest in our data infrastructure. Half of these metrics require manual queries. We don't have a proper product analytics dashboard. We're running Mixpanel on the dashboard, raw log analysis on the API, and basically nothing on the monitoring product. Requested budget for a proper analytics stack in Q2 — waiting for Angela's approval.*
