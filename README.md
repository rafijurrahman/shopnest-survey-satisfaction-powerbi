<p align="left">
  <img src="assets/logo.png" alt="ShopNest logo (fictional brand)" width="160" />
</p>

# ShopNest Customer Satisfaction Survey & NPS Analytics (Sample Data Project)

> **Sample Data Notice:** This is a **Sample Data Project**. ShopNest is a fictional e-commerce brand created for portfolio demonstration. No real customer or survey data is used.

## Business Context

Order volume alone does not explain why customers stop buying or stop recommending a store. Post-purchase surveys connect operational performance (delivery speed, support, product quality, price value) to customer loyalty.

This 3-page Power BI report analyzes 1,200 post-purchase survey responses collected in 2025 across three purchase channels: Online, In-store, and Phone.

## Headline Numbers (2025 Survey, n = 1,200)

| Metric | Value | Notes |
|---|---|---|
| Total Responses | 1,200 | 6 responses left overall score blank (scored cross-tabs total 1,194) |
| Mean Overall Satisfaction | 3.95 / 5.00 | 70.4% satisfied (scores 4 or 5) |
| Would Recommend % | 69.8% | Ranges from 9.1% (score 2) to 95.5% (score 5) |
| Net Score (NPS-Style) | -12.0 | 28.6% Promoters (342), 30.8% Passives (369), 40.6% Detractors (486) |
| Delivery Speed Gap | +0.45 pts | In-store delivery mean (3.91) vs Online delivery mean (3.46) |
| Delivery-Satisfaction Correlation | `r = 0.56` | Mean satisfaction rises from 2.36 (delivery 1) to 4.62 (delivery 5) |

## Data Modeling & Statistical Notes

* **Missing-Value Handling:** Blank ratings in `survey_responses.csv` are treated as missing (`BLANK`), not zero. An explicit footnote on Page 2 documents why the `Channel x Overall Satisfaction` cross-tab totals 1,194 out of 1,200 rows.
* **Multi-Dimension Channel Comparison:** Compares Overall Satisfaction, Product Quality, Delivery Speed, Support, and Price Value across In-store, Phone, and Online channels.
* **Custom Brand Theme:** Styled with `assets/shopnest-powerbi-theme.json` (indigo `#2B3A8F`, coral `#FF6B4A`, violet `#7C5CBF`).

## Key Findings

1. **Delivery Speed Drives Overall Satisfaction (`r = 0.56`):** Customers who rate delivery speed 1/5 average 2.36 overall satisfaction, while those rating delivery 5/5 average 4.62.
2. **Online Delivery Trails In-Store:** Online respondents rate delivery speed 3.46 vs 3.91 for In-store (`+0.45 pts` gap, `p < 0.001`).
3. **Age Group Channel Preference:** Younger shoppers (18–24 and 25–34) heavily prefer Online shopping, while older groups (45–54 and 55+) split more evenly between In-store and Online.

## Report Pages

### 1. Satisfaction and NPS
Shows the 1–5 overall score distribution, NPS-style Promoter/Passive/Detractor split, monthly mean satisfaction trend across 2025, and recommend % by overall score.

![Satisfaction and NPS](screenshots/01-satisfaction-and-nps.png)

### 2. Channel and Delivery
Compares mean ratings across all 5 survey dimensions by channel, plots overall satisfaction by delivery speed score (`r = 0.56`), compares regional satisfaction vs delivery, and presents the channel x satisfaction cross-tab.

![Channel and Delivery](screenshots/02-channel-and-delivery.png)

### 3. Segments and Feedback
Breaks down purchase channel mix and mean satisfaction by age group, paired with a verbatim customer feedback explorer table.

![Segments and Feedback](screenshots/03-segments-and-feedback.png)

## How to Open & Explore

1. Download `pbix/ShopNestSurvey.pbix` and open it in **Power BI Desktop**.
2. Inspect `dataset/survey_responses.csv` and `dataset/codebook.md` for variable definitions.
3. Open `pdf/ShopNestSurvey.pdf` for a static 3-page export.

## Repository Structure

```text
shopnest-survey-satisfaction-powerbi/
├── assets/          # Brand logos (PNG/SVG) and Power BI theme JSON
├── dataset/         # survey_responses.csv, codebook.md
├── pbix/            # ShopNestSurvey.pbix
├── pdf/             # ShopNestSurvey.pdf (3-page export)
├── screenshots/     # Power BI Desktop window captures (3 pages)
└── README.md
```
