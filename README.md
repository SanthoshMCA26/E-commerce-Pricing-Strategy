# E-commerce Pricing Strategy: Amazon India Discount Analysis

## Client question
A category manager on an Indian marketplace must cut the discount budget
without losing sales. Do bigger discounts actually bring more buyers, how
deep should discounts go in each category, and where is discounting just
losing money?

## Dataset
Amazon Sales Dataset (Kaggle): Amazon India products, 16 columns.
Rows after cleaning: [X]

## Limit (important)
The dataset has no "units sold" column. I used `rating_count` (number of
people who rated) as a stand-in for demand. It is not real sales.

## Recommendation: discount ceiling per category
| Category | Discount ceiling | Why (number from analysis) |
|---|---|---|
| [Category 1] | [X]% | [Demand stops rising after this band: median rating_count [N]] |
| [Category 2] | [Y]% | [...] |
| [Category 3] | [Z]% | [...] |

Cut discounts first on the [N] over-discounted products
(discount above 60%, rating below 4.0, rating_count below category median):
see `data/over_discounted.csv`.

## Business questions answered
1. Which categories run the deepest discounts, and do they get more demand?
2. Is there a discount range where demand jumps, and a point where extra discount stops helping?
3. Do heavily discounted products get lower ratings?
4. Which products are over-discounted?

## Key findings
- [Category] has the deepest median discount ([X]%), with median rating_count [Y]
- Median demand rises until the [band] band, then [flattens / drops]
- Correlation between discount % and rating: [X]
- [N] products are over-discounted

## Dashboard
![Dashboard](dashboard.png)
KPI cards, category bar, discount-band line, discount vs rating scatter,
over-discounted table, and a category filter.

## Method
1. Cleaned prices, discount %, rating, rating_count (removed ₹ , % and bad values)
2. Removed [X] duplicate product_ids (one row per product)
3. Split category into main and sub category
4. Created discount bands (0-20, 20-40, 40-60, 60-80, 80%+) and price bands
5. Used median (not mean) because a few products have huge rating counts
6. Built the over-discounted list and a one-page Power BI dashboard

## Limitations
- rating_count is not sales. With real sales data I would re-test this.
- Deeper discount may not cause demand: sellers may discount products that
  already sell well. An A/B test of two discount levels on the same product
  would show the real effect.

## Tools
Python (pandas, NumPy, matplotlib, seaborn), Google Colab, Power BI
