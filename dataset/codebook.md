# Codebook — ShopNest Customer Satisfaction Survey (Sample Data Project)

Post-purchase customer satisfaction survey for ShopNest, the fictional
international online store created for this sample project (same brand as
Piece 2, e-commerce orders and returns). Responses collected during 2025.
One row per respondent, 1,200 responses. Sample data generated for
demonstration; ShopNest is not a real company or client.

Brand note: ShopNest logo, Power BI theme, and colours for the report and
charts are in `brand/` (indigo #2B3A8F, coral #FF6B4A, violet #7C5CBF,
deep sky #1B8FC7, light tint #F1F3FC, ink #1E2440; see `brand/brand.md`).
The final logo is the monoline stacked lockup (bag-handle arch over nest
arcs with a coral egg dot, above spaced "SHOPNEST" capitals) with no
tagline inside it, so it suits the survey piece unchanged. Use the full
`brand/logo.png` on the cover/title area (about 260 to 340 px wide), and
on survey pages with narrow headers use `brand/logo-icon.png` at about
44 to 56 px tall with a typed title, since the stacked lockup is tall.
Keep the fictional brand and "(Sample Data Project)" label visible
wherever the piece is shown.

| Variable | Type | Coding / scale | Notes |
|---|---|---|---|
| respondent_id | ID | R-0001 … R-1200 | unique per respondent |
| response_date | Date | YYYY-MM-DD, in 2025 | date the survey was completed |
| age_group | Category | 18-24, 25-34, 35-44, 45-54, 55+ | respondent age band |
| gender | Category | Female, Male, Prefer not to say | |
| region | Category | North, South, East, West, Central | customer region |
| purchase_channel | Category | Online, In-store, Phone | how the purchase was made |
| overall_satisfaction | Rating | 1 = very dissatisfied … 5 = very satisfied | headline score |
| product_quality | Rating | 1 = very poor … 5 = excellent | |
| delivery_speed | Rating | 1 = very slow … 5 = very fast | |
| support_rating | Rating | 1 = very poor … 5 = excellent | customer support experience |
| price_value | Rating | 1 = very poor value … 5 = excellent value | value for money |
| would_recommend | Yes/No | Yes, No | would recommend to others |
| open_comment | Text | free text, blank if none | present for about 40% of rows |

## Missing data

About 2% of rows have exactly one rating left blank (respondent skipped
that question). Blank means missing, not zero; exclude blanks from
means rather than treating them as 0.

## Derived measures suggested

- **Satisfied %**: share with overall_satisfaction 4 or 5.
- **NPS-style split**: promoters = overall 5 and would_recommend Yes;
  detractors = overall 1–3 or would_recommend No; report the balance.
- **Channel delivery gap**: mean delivery_speed for Online minus
  In-store, with a t-test for significance.
