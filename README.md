<p align="left">
  <img src="assets/logo.png" alt="ShopNest logo (fictional brand)" width="170" />
</p>

# ShopNest Customer Satisfaction Survey & NPS Analytics

## Business Problem

Order counts and return rates tell ShopNest what happened after checkout, not how customers experienced delivery, support, product quality, or value for money. During 2025, ShopNest collected 1,200 post-purchase survey responses across three sales channels: Online, In-store, and Phone.

Leadership needed statistical clarity on four questions before picking customer experience priorities for 2026:

* Why does an apparently decent average satisfaction score still coexist with complaints about customer advocacy?
* Which specific service factor (product quality, delivery speed, support, or price value) correlates most strongly with overall satisfaction?
* How far behind does Online delivery lag compared to In-store fulfillment, and is that gap statistically significant?
* How do shopping channel habits shift across age cohorts?

I built a 3-page Power BI Desktop survey analytics report on `survey_responses.csv` and a 2025 `dim_date` calendar, treating missing responses strictly as blanks and calculating Pearson correlation (`r`) and NPS-style splits directly in DAX.

---

## Key Analytical Findings

### 1. A 3.95 mean hides a -12.0 Net Score under strict advocacy rules
Overall satisfaction averages 3.95 out of 5.00 across 1,200 respondents, with 70.4% scoring 4 (482 buyers) or 5 (358 buyers) and 69.8% saying they would recommend ShopNest. Under strict NPS-style classification (Promoters = overall score 5 and `would_recommend` = Yes; Detractors = overall score 1–3 or `would_recommend` = No), the balance flips negative:
* Promoters: 342 respondents (28.6%)
* Passives: 369 respondents (30.8%)
* Detractors: 486 respondents (40.6%)
* Net Score: -12.0

Look at Page 1 to see why score 4 buyers sit at the tipping point: *Would Recommend %* jumps from 9.1% (score 2) and 40.5% (score 3) to 76.6% (score 4) and 95.5% (score 5). Nearly one in four customers rating ShopNest 4/5 still refuses to recommend the store.

### 2. Delivery speed is the primary driver of satisfaction (`r = 0.56`)
Across the five rating dimensions (`overall_satisfaction`, `product_quality`, `delivery_speed`, `support_rating`, `price_value`), delivery speed shows a clear linear relationship with overall satisfaction (`r = 0.56` computed pairwise across valid responses). Mean overall satisfaction steps up smoothly with every single point gained on delivery speed:
* Delivery Speed 1/5: 2.36 mean overall satisfaction
* Delivery Speed 2/5: 3.13 mean
* Delivery Speed 3/5: 3.68 mean
* Delivery Speed 4/5: 4.13 mean
* Delivery Speed 5/5: 4.62 mean

### 3. Online delivery trails In-store by +0.45 points (`p < 0.001`)
While Product Quality, Support Rating, and Price Value hold fairly steady across channels, Delivery Speed diverges sharply. Online respondents rate delivery at 3.46 compared to 3.91 for In-store buyers, a statistically significant `+0.45` point gap (`Welch t-test p < 0.001`).

### 4. Missing-value discipline keeps denominators honest
About 2% of respondents left one question blank; specifically, 6 of 1,200 respondents skipped `overall_satisfaction`. Dividing satisfied counts by non-blank scores (`COUNT = 1,194`) prevents skipped items from distorting percentages as false zeros, documented explicitly beneath the Page 2 `Purchase Channel x Overall Satisfaction` cross-tab (`387 In-store + 665 Online + 142 Phone = 1,194`).

### 5. Younger shoppers skew Online while December sentiment drops
Respondents aged 25–34 and 18–24 purchase overwhelmingly Online, while 45–54 and 55+ split closely between In-store and Online. Mean satisfaction sits at 4.03 for both 18–24 and 55+, dipping slightly to 3.90 in the 25–34 online-heavy cohort. Across 2025 months, satisfaction stays between 3.84 and 4.08 until December, where holiday delivery congestion pulls the monthly mean sharply down to 3.74.

---

## Business Recommendations

1. Fix Online delivery speed first to flip Passives into Promoters. Online orders account for 55.7% of scored surveys (665 of 1,194) and score 0.45 points worse on delivery than In-store (`3.46` vs `3.91`). Raising Online delivery speed from 3 toward 4 pushes mean satisfaction toward 4.13–4.62, turning hesitant score-4 Passives into 95.5%-advocacy Promoters.
2. Add seasonal courier capacity before December shipping cutoffs. Satisfaction hits a sharp year-end low in December (3.74) when holiday order volume strains carriers. Pre-booking overflow logistics slots in late November protects brand recommendation during peak traffic.
3. Follow up directly with score-4 Passives who answered `would_recommend = No`. Verbatim comments show buyers praise consistent product quality and neat packaging while criticizing slow delivery and limited payment options, giving operations specific product and courier fixes to act on.

---

## Statistical & DAX Implementation

I implemented Pearson's `r` dynamically in DAX over pairwise complete observations, so slicers for `Region`, `Age Group`, and `Purchase Channel` recalculate `r` live inside the report:

```dax
Satisfied % (Score 4-5) =
DIVIDE (
    CALCULATE ( COUNTROWS ( survey_responses ), survey_responses[overall_satisfaction] >= 4 ),
    COUNT ( survey_responses[overall_satisfaction] )
)

Delivery-Satisfaction r =
VAR Pairs =
    FILTER (
        survey_responses,
        NOT ISBLANK ( survey_responses[delivery_speed] )
            && NOT ISBLANK ( survey_responses[overall_satisfaction] )
    )
VAR N = COUNTROWS ( Pairs )
VAR MeanX = AVERAGEX ( Pairs, survey_responses[delivery_speed] )
VAR MeanY = AVERAGEX ( Pairs, survey_responses[overall_satisfaction] )
VAR Cov = SUMX ( Pairs, ( survey_responses[delivery_speed] - MeanX ) * ( survey_responses[overall_satisfaction] - MeanY ) )
VAR SdX = SQRT ( SUMX ( Pairs, ( survey_responses[delivery_speed] - MeanX ) ^ 2 ) )
VAR SdY = SQRT ( SUMX ( Pairs, ( survey_responses[overall_satisfaction] - MeanY ) ^ 2 ) )
RETURN
IF ( N > 1 && SdX > 0 && SdY > 0, DIVIDE ( Cov, SdX * SdY ), BLANK () )
```

Styling uses `assets/shopnest-powerbi-theme.json` (indigo `#2B3A8F`, dark indigo `#1B2560`, coral `#FF6B4A` highlighted on Detractors and negative metrics, violet `#7C5CBF`).

---

## Report Pages & Power BI Desktop Captures

### 1. Satisfaction and NPS
Total responses (1,200), mean overall satisfaction (3.95), satisfied % (70.4%), recommend % (69.8%), Net Score (-12.0), score distribution (1–5), NPS-style donut split, 2025 monthly satisfaction trend, and recommend % by overall score.

![Satisfaction and NPS](screenshots/01-satisfaction-and-nps.png)

### 2. Channel and Delivery
Online vs In-store delivery means (3.46 vs 3.91, +0.45 gap), live Pearson `r` (0.56), 5-dimension channel ratings, mean satisfaction by delivery score tier, regional comparison, and the `n = 1,194` cross-tab with explicit missing-value footnote.

![Channel and Delivery](screenshots/02-channel-and-delivery.png)

### 3. Segments and Feedback
Purchase channel mix by age group, mean overall satisfaction by age group, and a searchable customer verbatim feedback table.

![Segments and Feedback](screenshots/03-segments-and-feedback.png)

---

## How to Open & Files Included

1. Download `pbix/ShopNestSurvey.pbix` and open it in Power BI Desktop.
2. Inspect `dataset/survey_responses.csv` and `dataset/codebook.md` for variable coding and missing-data rules, or open `pdf/ShopNestSurvey.pdf` for a static 3-page export.

```text
shopnest-survey-satisfaction-powerbi/
├── assets/          # Brand logos (PNG/SVG) and Power BI theme JSON
├── dataset/         # survey_responses.csv, codebook.md
├── pbix/            # ShopNestSurvey.pbix
├── pdf/             # ShopNestSurvey.pdf (3-page export)
├── screenshots/     # Power BI Desktop window captures (3 pages)
└── README.md
```

---

> **Sample Data Notice:** This is a Sample Data Project. ShopNest is a fictional international online store created for portfolio demonstration. Survey responses and customer comments are synthetic sample data. No real customer or survey data is used.
