# What Causes Late Deliveries and Bad Reviews? (Olist E-Commerce Analysis)

## Business problem
Olist is a Brazilian online marketplace that connects small sellers with customers. Late deliveries tend to produce bad reviews, and bad reviews hurt sales. This project answers three questions:

1. Where do delivery delays happen?
2. How strongly do they affect review scores?
3. What should the marketplace fix first?

## Data
**Brazilian E-Commerce Public Dataset by Olist** (Kaggle): real orders from 2016 to 2018 across several linked tables. After cleaning, the analysis covers **95,824 delivered orders** that have a review and item details.

The data is not included in this repository. To reproduce the results, download it from Kaggle and place these files in a `data/` folder:
`olist_orders_dataset.csv`, `olist_order_reviews_dataset.csv`, `olist_customers_dataset.csv`, `olist_order_items_dataset.csv`, `olist_sellers_dataset.csv`, `olist_products_dataset.csv`, `product_category_name_translation.csv`

## Tools
Python, pandas, matplotlib, VS Code (Jupyter notebook)

## Method
1. Loaded seven linked tables and converted the date columns to real dates.
2. Kept one review per order (the latest) to avoid duplicate rows after joining.
3. Summarised the items table to one row per order (price, freight, first seller, seller state, category).
4. Merged everything into a single table of delivered orders with a review.
5. Created features: delivery time, delay versus the promised date, late flag, bad review flag (1 or 2 stars), days with the seller, days with the carrier, same-state flag and delay buckets.
6. Compared review scores for late and on-time orders, and by delay size.
7. Compared late rates by customer state, by seller and by product category.
8. Estimated the possible benefit of fixing delivery.

## Key results

| Measure | Late orders | On-time orders |
|---|---|---|
| Orders | 6,381 (6.7%) | 89,443 (93.3%) |
| Average review score | 2.27 | 4.29 |
| Share with a bad review (1-2 stars) | 62.4% | 9.3% |
| Days from purchase to delivery | 33.8 | 11.0 |
| Days with the seller | 6.0 | 3.0 |
| Days with the carrier | 27.8 | 8.0 |

Overall average review: 4.16. Bad reviews: 12.8% of orders.

![Average review score by delivery delay](outputs/avg_review_by_delay.png)

![Late delivery rate by state](outputs/late_pct_by_state.png)

## Conclusions
1. **Late delivery is strongly linked to bad reviews.** Late orders are 6.7% of orders but 32.4% of all bad reviews (3,982 of 12,272).
2. **The penalty starts immediately.** Being 1 to 3 days late cuts the average score from 4.29 to 3.29. It falls to 2.10 at 4 to 7 days and flattens at about 1.7 after 8 days.
3. **Delays are mainly a transit problem.** Late orders spent 27.8 days with the carrier against 8.0 for on-time orders, which explains about 87% of the extra time.
4. **Delays are concentrated by region.** Late rates are highest in the north-east (AL 20.8%, MA 17.1%, SE 15.0%, PI 13.8%, CE 13.7%) against 4.4% in SP. Rio de Janeiro and Bahia hold 16% of orders but 29% of late orders (1,840 of 6,381). Cross-state orders are late 7.9% of the time against 4.5% within the same state.
5. **A few bad sellers are not the main cause.** The ten sellers with the highest late rates account for only 2.0% of late orders (126 of 6,381). The top 10% of sellers by late orders produce 49.8% of late orders but also handle 41.5% of all orders, so lateness is not heavily concentrated.
6. **Delivery is not the whole story.** 67.6% of bad reviews (8,290) come from on-time orders. Office furniture has the lowest average review (3.65) with an average late rate (8.0%).

## Recommendations (in priority order)

| # | Action | Main evidence | Effort |
|---|---|---|---|
| 1 | Improve carrier reliability in Rio de Janeiro and Bahia | 28.8% of late orders; transit is about 87% of extra time | High |
| 2 | Recalibrate delivery estimates in AL, MA, SE, PI and CE | Late rates of 13.7% to 20.8%; less buffer before the promised date | Low |
| 3 | Contact customers early when an order is at risk (test with a pilot) | Score stays near 1.7 after 8 days late | Low to medium |
| 4 | Set a handling-time standard for the slowest sellers | Late orders: 6.0 vs 3.0 seller days | Low |
| 5 | Analyse review comments for on-time bad reviews | 67.6% of bad reviews are on-time orders | Medium |
| 6 | Encourage regional fulfilment | Cross-state 7.9% vs 4.5% late | High |

**Expected impact:** removing all late deliveries would raise the average review from 4.16 to at most 4.29 (+0.13) and lower the bad review rate from 12.8% to about 9.3%. This is an upper limit, so delivery should be paired with a product-quality investigation (recommendation 5).

## Limitations
- The analysis shows association, not proof of cause.
- Only delivered orders with a review are included, and reviewers may differ from other customers.
- For orders with several sellers or categories, only the first is used.
- The data covers 2016 to 2018 and one Brazilian marketplace, so it shows a method and not current performance.
- Small states such as AM (144 orders) and RO (242 orders) have unstable percentages.
- The explanation for Rio de Janeiro (inconsistent carrier service) and the effect of proactive contact are hypotheses that need further data or a test.

## Next steps
Analyse the review comment text for on-time bad reviews, and test proactive delay messages with an A/B pilot.

## How to run
```bash
python -m venv .venv
# Windows: .venv\Scripts\Activate.ps1      Mac/Linux: source .venv/bin/activate
pip install pandas matplotlib jupyter
```
Open `olist.ipynb` in VS Code and choose **Run All**. Results are saved in the `outputs/` folder.

## Project structure
```
olist-project/
├── data/          (not tracked)
├── outputs/       (charts and summary CSV files)
├── olist.ipynb
├── README.md
└── .gitignore
```
