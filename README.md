# E-commerce Customer Behavior & Promotion Analytics — Power BI

A 7-page Power BI dashboard that analyses two months of e-commerce customer events (Oct–Nov 2019) to answer questions on traffic, pricing, brands, browsing and special promotions. Built as a Power BI Project (.pbip), so every page, visual and DAX measure is stored as readable text.

![Executive Overview](Screenshots/1.Executive_Summary.png)

## Business problem

An e-commerce client asked for analytical dashboards on three themes: a **KPI overview**, **pricing & promotion**, and **search & recommendations**. The analysis had to clean the data, answer seven business questions, and document the derived variables, the users of the dashboard, the value it creates, and the extra data that would help.

| # | Business question | Answered on |
|---|---|---|
| Q1 | How does price vary by brand, category, time and channel? | 3 Pricing Analysis |
| Q2 | Does traffic vary by day, time and channel? | 2 Traffic & Behavior |
| Q3 | What are the high-level metrics by month, time, state and channel? | 1 Executive Overview |
| Q4 | What is the activity and preference by brand and category? | 4 Brand & Category |
| Q5 | What does search behaviour look like (brand × category)? | 5 Browsing & Recommendations |
| Q6 | What is the effect of special promotions? | 6 Promotion & Price Response |
| Q7 | How do price fluctuations affect sales? | 6 Promotion & Price Response |

## Key insights

- **$5.65M** purchase-event value from **14,647** purchases by **144,335** users; value grew **19.6%** in November vs October.
- **Electronics** brings **87%** of purchase value; **Apple** alone holds **54.6%** ($3.09M).
- **Friday to Sunday** are the busiest days (26.9K users on Friday vs 17.6K on Monday); peak hour is **15:00**.
- **Computers** average **$644** vs **$81** for Apparel, a **7.9×** price gap.
- **67 products** get 100+ views but below-average cart rates: a ready-made fix list for merchandising.
- Promoted products converted **26.9%** on their promotion day vs **20.4%** on other days (**+6.5 pp**, 61 product-days; an association, not proven causal lift).

## Dashboard pages

| Page | What it shows |
|---|---|
| 1 Executive Overview | 6 KPI cards with month-over-month change, daily trend, View → Cart → Purchase funnel, revenue by category, state and channel |
| 2 Traffic & Behavior | Users and sessions by weekday, daily users by channel, day × hour heatmap, sessions by daypart |
| 3 Pricing Analysis | Price chart with switchable axis (category / brand / hour / channel) and metric (avg / min / max), brand prices, price bands, price by hour |
| 4 Brand & Category | Top 10 brands by value and by views, daily brand share, view → purchase rate by category |
| 5 Browsing & Recommendations | Most-viewed vs purchased products, opportunity product shortlist, co-viewed category pairs, brand × category browsing matrix |
| 6 Promotion & Price Response | Promoted vs other days per SKU-day, ±7-day promotion window, promotion health table, daily purchases vs price |
| 7 Insights & Recommendations | Findings with evidence, prioritised action plan, limitations, users, additional data needed |

<details>
<summary>Screenshots of all pages</summary>

![Traffic & Behavior](Screenshots/2.Traffic.png)
![Pricing Analysis](Screenshots/3.Pricing.png)
![Brand & Category](Screenshots/4.Brand.png)
![Browsing & Recommendations](Screenshots/5.Search.png)
![Promotion & Price Response](Screenshots/6.Promotion.png)
![Insights & Recommendations](Screenshots/7.Insights.png)

</details>

A full PDF export of the report is in [`Outputs/Project.pdf`](Outputs/Project.pdf).

## Data model

- **Sales_Data_Ecommerce**: one row per user event (View, Cart, Purchase) with price, brand, category, channel, state, session and user score.
- **Promotion Dataset**: one row per special promotion (product, date, discount).
- **Date**: DAX calendar table (marked as date table) for month-over-month and weekday analysis.
- **CoViewedPairs**: DAX table of category pairs viewed by the same user.
- **X Axis / Price Metric**: field parameters that drive the switchable pricing chart.

Promotions are matched to events on **product and date**, isolating the 294 events on the 61 real promotion days.

## DAX highlights

98 measures in 11 display folders (Core KPIs, MoM labels, Traffic, Pricing, Brand & Category, Browsing, Promotion, Headlines, Insights, Card labels). Techniques used:

- `CALCULATE` filtered aggregations (revenue = sum of price on Purchase events)
- Month-over-month labels with `REMOVEFILTERS` and `EDATE`
- Dynamic top-N with `RANKX` + `ALLSELECTED`
- Text answers and headlines with `ADDCOLUMNS` + `TOPN` + `CONCATENATEX`
- Matched-baseline promotion analysis with `TREATAS`
- Median session duration with `MEDIANX`
- Field parameters and formatted card-label measures

```dax
Revenue =
CALCULATE(
    SUM(Sales_Data_Ecommerce[price]),
    Sales_Data_Ecommerce[event_type] = "Purchase"
)

Brand Rank by Revenue =
IF(
    ISINSCOPE(Sales_Data_Ecommerce[brand]),
    RANKX(
        ALLSELECTED(Sales_Data_Ecommerce[brand]),
        CALCULATE([Revenue], ALLSELECTED(Sales_Data_Ecommerce[category]), ALLSELECTED('Date')),
        , DESC, Dense
    )
)
```

All measures are in [`Project.SemanticModel/definition/tables/Measure.tmdl`](Project.SemanticModel/definition/tables/Measure.tmdl), each with a description. A full measure reference is in [`docs/`](docs/).

## Data cleaning and modelling fixes

- Typed columns, parsed dates with the en-US locale, removed blank rows, added day and week fields (Power Query).
- Rebuilt **Revenue**: the original formula (distinct products × average price) gave $844.5K; summing price on Purchase events gives $5.65M and adds up across categories.
- **Potential revenue** uses Cart events only (the original double-counted purchased items).
- About 98.5% of sessions hold one event, so conversion is event-based and session duration uses the median (3m 47s).

## Repository structure

```
├── Project.pbip                 # open this in Power BI Desktop
├── Project.Report/              # report pages, visuals, theme (PBIR)
├── Project.SemanticModel/       # tables, relationships, DAX measures (TMDL)
├── Screenshots/                 # one image per page
├── Outputs/Project.pdf          # PDF export of the report
├── docs/                        # DAX measures report, case study analysis report
└── README.md
```

## How to open

1. Install [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (a recent version with Power BI Project support).
2. Clone the repository and open `Project.pbip`.
3. The dataset is **not included** (see below). To refresh, place your copy of the data files in a `Datasets` folder and update the paths in **Transform data → Data source settings**.

## Data

The case study and dataset come from the AnalytixLabs Power BI training programme and are under their copyright, so they are not published here. The event data has 18 columns: user, session, date/time/hour, channel, event type, product, category, sub-categories, brand, price, state and user score. The promotion data lists product, date and discount.

## Tools

Power BI Desktop · Power Query · DAX · TMDL / PBIR (Power BI Project format) · Git

## Author

**Mohammed Ramees Ummer**, Data Analyst
[LinkedIn](https://www.linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)
