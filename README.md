# B2B Lead Funnel: Which Lead Sources Turn Into Closed Deals?
Contact: [LinkedIn](https://pl.linkedin.com/in/sylwiavogel)

## Business question
Which lead sources convert marketing-qualified leads (MQLs) into closed deals best and fastest — and where should marketing budget and sales reps' time go?

**KPI:** MQL → closed deal conversion by lead source. **Supporting KPI:** median days from first contact to a won deal.

## Data
- Source: [Marketing Funnel by Olist — Kaggle](https://www.kaggle.com/datasets/olistbr/marketing-funnel-olist) — a Brazilian marketplace acquiring sellers (B2B)
- `olist_marketing_qualified_leads_dataset.csv` — **8,000 MQLs** (first contact date, landing page, lead source)
- `olist_closed_deals_dataset.csv` — **842 closed deals** (won date, business segment, lead type)
- Period of first contact: [YYYY-MM – YYYY-MM]
- **Data quality checks:**
  - Closed deals without a matching lead: **0** ✅
  - Leads with no known source ("unknown" + empty): **14.5%** — kept as separate rows, not dropped
  - Days to close range from 1 to 250+ → **median**, not mean

## Tools
Power BI Desktop — Power Query (types with locale, empty source → "(brak)"), 1:1 relationship between leads and deals, calculated column (`DATEDIFF` + `RELATED`), DAX measures (`COUNTROWS`, `DIVIDE`, `MEDIAN`, `CALCULATE` + `KEEPFILTERS`, `FILTER` + `ISBLANK`).

## Results
| Lead source | Leads | Deals | MQL → deal | Median days to close |
|---|---:|---:|---:|---:|
| organic_search | 2,296 | 271 | 11.8% | 14 |
| paid_search | 1,586 | 195 | 12.3% | 15 |
| social | 1,350 | 75 | **5.6%** | **30** |
| unknown | 1,099 | 179 | **16.3%** | 11 |
| direct_traffic | 499 | 56 | 11.2% | 10 |
| email | 493 | 15 | 3.0% | 21 |
| referral | 284 | 24 | 8.5% | 19 |
| other | 150 | 4 | 2.7% | 9 |
| display | 118 | 6 | 5.1% | 9 |
| other_publicities | 65 | 3 | 4.6% | 35 |
| (empty) | 60 | 14 | 23.3% | 8 |
| **Total** | **8,000** | **842** | **10.5%** | **14** |

![Funnel by lead source](images/01_funnel_by_origin.png)

## Key insights
1. **Search is the core of the funnel.** Organic and paid search bring 48.5% of leads but **55% of closed deals** (466), converting at ~12% and closing in about two weeks.
2. **A tracking gap hides the best-converting source.** Leads with no known source are 14.5% of all leads but **23% of deals** (193), with the highest conversion (16–23%). The company cannot see where its best leads come from.
3. **Social brings volume, not quality.** 17% of leads, but conversion of **5.6%** (half the average) and a **30-day** median to close — twice as long as the total. If social converted at the average rate (10.5%), that would mean **~67 more deals (+8%)** from the same leads.

## Recommendation
- **Fix source tracking first:** consistent UTM tagging and a mandatory lead-source field in the CRM. Without it, budget decisions ignore almost a quarter of deals.
- **Then audit social:** tighten MQL qualification criteria for social leads, or shift sales reps' time towards search leads, which close faster and more often.

## Limitations
- No channel costs → no CAC or ROI; a cheap channel with low conversion may still pay off.
- Small groups (display, other, other_publicities, empty source: < 150 leads, < 15 deals) — their rates and medians are unstable.
- Conversion by source is a correlation, not the causal effect of a channel; lead quality may differ by segment.
- Only won deals are available — no data on lost opportunities or deal value.

## What I'd do next
- Conversion by **business segment** and **lead type** — is social weak overall, or only in some segments?
- Monthly MQL cohorts — did conversion change over time?
- Join with the Olist orders dataset to compare sellers' revenue by original lead source (lead value, not just count)

## Files
- `03_b2b_funnel_by_source.pbix` — Power BI report (Power Query steps + DAX measures)
- `images/` — screenshots
