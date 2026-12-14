<p align="left">
  <img src="assets/logo.png" alt="ShopNest logo (fictional brand)" width="170" />
</p>

# ShopNest Customer Satisfaction Survey & NPS Analytics: Case Study (Sample Data Project)

> **Sample Data Notice:** This is a **Sample Data Project**. ShopNest is a fictional e-commerce brand created for portfolio demonstration. Survey responses and verbatim comments are synthetic sample data. No real customer or survey data is used.

## 1. Business Problem

Transaction data shows what customers bought and returned, but not how they felt about the experience. ShopNest collected 1,200 post-purchase survey responses during 2025 across three purchase channels (Online, In-store, Phone) to answer four questions:
* How satisfied are customers overall, and what is the Promoter vs Detractor balance?
* Does delivery speed directly drive overall satisfaction and recommendation rates?
* Is there a measurable service gap between Online, In-store, and Phone channels?
* How do channel preferences differ across customer age groups?

## 2. Dataset & Variable Structure

* **Source Table (`dataset/survey_responses.csv`):** 1,200 respondent rows, documented in `dataset/codebook.md`.
* **Rating Dimensions (1–5 Likert Scale):** `overall_satisfaction`, `product_quality`, `delivery_speed`, `support_quality`, and `price_value`, plus `would_recommend` (Yes/No), `purchase_channel`, `region`, `age_group`, `response_date`, and optional `customer_comment` (~40% response rate).
* **Missing-Data Discipline:** Roughly 2% of rows contain an intentionally blank rating (6 of 1,200 respondents left `overall_satisfaction` blank). Blank ratings are treated as `BLANK` in DAX rather than zero so means and cross-tabs remain accurate, with an explicit footnote on Page 2 explaining why the cross-tab totals 1,194.

## 3. Statistical & Power BI Methodology

* **NPS-Style Segmentation:** Mapped 1–5 overall satisfaction scores into Promoters (5), Passives (4), and Detractors (1–3) to compute a Net Score (`-12.0`).
* **Channel Comparison & Delivery Gap:** Compared mean delivery speed across channels and confirmed a statistically significant gap between In-store (`3.91`) and Online (`3.46`), a `+0.45 pts` difference (Welch t-test `p < 0.001`).
* **Correlation Analysis:** Measured the relationship between delivery speed and overall satisfaction (`r = 0.56`) and plotted mean satisfaction across each delivery score tier (1 through 5).
* **Custom Brand Theme:** Styled with `assets/shopnest-powerbi-theme.json` (indigo `#2B3A8F`, dark indigo `#1B2560`, coral `#FF6B4A` for detractors/low scores, violet `#7C5CBF`).

## 4. Key Analytical Findings

1. **Positive Mean, Negative Net Score:** Mean overall satisfaction is **3.95 / 5.00** (70.4% satisfied with scores 4 or 5) and **69.8%** would recommend ShopNest. Under strict NPS-style grouping, however, **40.6% Detractors (486)** outweigh **28.6% Promoters (342)** alongside **30.8% Passives (369)**, yielding a **-12.0 Net Score**.
2. **Satisfaction Strongly Predicts Advocacy:** *Would Recommend %* climbs steeply with overall score: **9.1%** at score 2, **40.5%** at score 3, **76.6%** at score 4, and **95.5%** at score 5.
3. **Delivery Speed Is the Primary Bottleneck (`r = 0.56`):** Mean overall satisfaction rises step by step from **2.36** when delivery is rated 1/5 up to **4.62** when delivery is rated 5/5.
4. **Online Trails In-Store Delivery (`3.46` vs `3.91`):** Online buyers rate delivery **0.45 points lower** than in-store buyers (`p < 0.001`), while Product Quality, Support, and Price Value stay relatively consistent across channels.
5. **Younger Shoppers Skew Online:** Respondents aged **18–24** and **25–34** purchase predominantly Online, whereas **45–54** and **55+** split more evenly between In-store and Online.

## 5. Business Recommendations

* **Target Online Delivery Speed First:** Because Online customers represent the largest volume (665 of 1,194 scored responses) and rate delivery 0.45 points lower than In-store, improving last-mile delivery speed offers the fastest path to lifting scores from 4 to 5 and turning Passives into Promoters.
* **Prioritize Younger Online Cohorts:** Focus post-delivery tracking updates and packaging improvements on the 25–34 online segment, where slow delivery most directly hurts recommendation rates.

## 6. Report Pages & Power BI Desktop Captures

### Page 1: Satisfaction and NPS
Score distribution (1–5), NPS-style Promoter/Passive/Detractor donut, 2025 monthly mean satisfaction trend, and recommend % by overall score.

![Satisfaction and NPS](screenshots/01-satisfaction-and-nps.png)

### Page 2: Channel and Delivery
5-dimension channel rating comparison, overall satisfaction by delivery speed (`r = 0.56`), regional satisfaction vs delivery bars, and the channel x overall satisfaction cross-tab (`n = 1,194`).

![Channel and Delivery](screenshots/02-channel-and-delivery.png)

### Page 3: Segments and Feedback
Purchase channel mix by age group, mean overall satisfaction by age group, and a verbatim customer feedback explorer.

![Segments and Feedback](screenshots/03-segments-and-feedback.png)

## 7. How to Open & Explore

1. Download `pbix/ShopNestSurvey.pbix` and open it in **Power BI Desktop**.
2. Inspect `dataset/survey_responses.csv` and `dataset/codebook.md` for variable definitions and scales.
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
