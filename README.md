# ShopNest Customer Satisfaction Survey Dashboard (Sample Data Project)

**Note:** This is a **Sample Data Project**. ShopNest is a fictional e-commerce brand created for portfolio demonstration. No real customer or survey data is used.

## Overview

This Power BI report analyzes 1,200 post-purchase customer satisfaction survey responses from 2025 across three purchase channels (Online, In-store, Phone). It examines overall satisfaction, NPS-style promoter/detractor splits, delivery speed correlation, and verbatim customer comments.

## Key Metrics (From Sample Dataset)

* **Total Responses:** 1,200 (6 respondents left overall score blank, so scored cross-tabs total 1,194)
* **Mean Overall Satisfaction:** 3.95 / 5.00 (70.4% satisfied with 4 or 5)
* **Recommend Rate:** 69.8% | **Net Score (NPS-style):** -12.0 (28.6% Promoters, 30.8% Passives, 40.6% Detractors)
* **Delivery Gap:** In-store delivery mean is 3.91 vs 3.46 for Online (+0.45 pts gap)
* **Delivery-Satisfaction Correlation:** `r = 0.56`

## What Was Built

* **Missing-Value Handling:** Treated blank ratings as missing rather than zero in DAX averages and cross-tab totals, with an explicit note explaining why scored totals equal 1,194 out of 1,200 responses.
* **Statistical & Channel Analysis:** Compared 5 rating dimensions across channels, mapped overall satisfaction against delivery speed scores (rising from 2.36 at delivery score 1 to 4.62 at delivery score 5), and segmented channel mix by age group.
* **3-Page Report:**
  1. `Satisfaction and NPS`: Score distribution (1-5), NPS-style donut split, monthly mean satisfaction trend, and recommend % by overall score.
  2. `Channel and Delivery`: Channel dimension comparison, delivery speed correlation chart, regional delivery vs satisfaction bars, and channel x satisfaction cross-tab.
  3. `Segments and Feedback`: Purchase channel mix by age group (younger customers skew online), mean satisfaction by age group, and a verbatim customer feedback explorer.

## Dashboard Screenshots

### 1. Satisfaction and NPS
![Satisfaction and NPS](screenshots/01-satisfaction-and-nps.png)

### 2. Channel and Delivery
![Channel and Delivery](screenshots/02-channel-and-delivery.png)

### 3. Segments and Feedback
![Segments and Feedback](screenshots/03-segments-and-feedback.png)

## Repository Contents

* `pbix/ShopNestSurvey.pbix`: Full Power BI Desktop file
* `pdf/ShopNestSurvey.pdf`: Exported 3-page PDF report
* `screenshots/`: Power BI Desktop window captures for all 3 pages
* `dataset/`: Survey CSV data (`survey_responses.csv`) and variable definitions (`codebook.md`)
