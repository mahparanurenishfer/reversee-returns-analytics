# REVERSEE: Returns & Circular-Economy Analytics (Power BI)

![Overview dashboard](images/dashboard-overview.png)

**University group project (La Trobe, 2025), team of 5. My role: designed the Power BI data model, KPIs and dashboards.**

## The problem
Online returns are expensive and wasteful. Fashion returns cost about **$700M a year** in Australia (McKinsey, 2025), and returns overall add roughly 16 Mt of CO₂ and billions of pounds of landfill. Retailers have the data but rarely use it: about 55% of enterprise data is never applied ("dark data").

REVERSEE is a proposed platform that routes returned products to the best next step (resale, repair, recycling or donation) through partners such as Australia Post, ACE Recycling, Marks Electronics and The Salvation Army, and measures the result.

## My contribution: the Power BI layer
![Power BI approach](images/power-bi-approach.png)

**Data in:** orders, returns, logistics events, repair, recycling and material factors.

**Power Query:** cleaned data types, trimmed IDs, removed duplicate keys and joined only valid rows.

**Star schema**
| Dimensions | Facts |
|---|---|
| D_Date, D_Product, D_Location, D_Partner, D_Material | F_Returns, F_Resale, F_RecycleDonate, F_LogisticsEvents |

**DAX measures:** Return Rate %, Value Recovery %, Landfill Diversion %, Carbon Avoided, Lead Time, Partner SLA %.

**Report design:** three bookmarked views (Overview, Bottleneck, Partners), row-level security so each partner sees only its own data, and scheduled refresh.

## What the dashboards showed (sample pilot data)
![Bottleneck and partner views](images/dashboard-bottlenecks.png)
- **100% landfill diversion** across the pilot month and **67.8% value recovery**, trending up since May
- **Sizing and faulty items made up 80% of avoidable returns**, so those two reasons are where fixes pay off most
- Recommendation: **shift 20% of volume to the top-SLA partner**

## Business case
| | |
|---|---|
| Investment | A$55,000 (68% technology and partnerships) |
| 6-month benefit | A$17,000 (about A$34,000 a year) |
| ROI | about 62% a year |
| Payback | about 19 months |

The team also built a 6-month change plan using ADKAR, Kotter and the DICE framework, with Power BI "pulse" metrics tracking adoption, CO₂ reduction and ROI.

## Files
- Full slide deck available on request

## Skills shown
Power BI · Power Query · DAX · dimensional modelling · row-level security · KPI design · cost-benefit and ROI analysis · stakeholder communication
