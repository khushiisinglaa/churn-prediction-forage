# Customer Churn Prediction (Forage Simulation)

## Problem
An energy company (PowerCo) is losing customers. The goal is to predict which customers will leave (churn), so the company can contact them early.

## Data
- **Client data:** 14,606 customers (consumption, contract dates, margins, sales channel, churn)
- **Price data:** 193,002 rows, one per customer per month (energy and power prices for off-peak, peak and mid-peak)

About **9.7%** of customers churn (1,419 of 14,606).

Data source: Forage job simulation. [data files are not included in this repo]

## What I did
1. **Explored the data:** checked the churn rate and churn by sales channel
2. **Made new features**
   - Average price gaps between off-peak, peak and mid-peak (energy and power): 6 features
   - Maximum monthly price gap per customer: 6 features
   - Contract length in years
   - Months since contract start, last product change and last renewal, and months to contract end
3. **Prepared the data**
   - Converted `has_gas` to 0/1
   - Converted `channel_sales` and `origin_up` to 0/1 columns (categories with fewer than 100 customers removed)
   - Applied a log transform to skewed columns
   - Removed `num_years_antig`, which was too similar to other columns (checked with a correlation heatmap)
4. **Trained a Random Forest model** (1,000 trees, 75% train / 25% test split, 41 features)
5. **Lowered the prediction threshold** from 0.5 to 0.15 to catch more customers who leave

## Findings from the data
- Customers with shorter contracts churn more: about 13% to 18% for 2 to 4 years, compared with about 1% to 6% for 9 to 11 years
- Customers who also buy gas churn a little less (8.2% vs 10.1%)

## Results (test set: 3,652 customers)

| Metric | Value |
|---|---|
| Recall | 48.4% |
| Precision | 20.9% |
| Accuracy | 76.5% |

Confusion matrix: 177 churners caught, 189 missed, 671 false alarms, 2,615 correct "stays".

Only about 10% of customers churn, so a model that says "nobody leaves" is already about 90% accurate. Because of this, I focused on **recall** (how many leavers the model catches) and not on accuracy. With the default threshold of 0.5, the model caught only about 5% of churners. Lowering the threshold to 0.15 raised recall to 48%, and the cost is more false alarms (lower precision).

## Most important features
1. `cons_12m` (electricity use in the last 12 months)
2. `net_margin`
3. `forecast_meter_rent_12m`
4. `forecast_cons_12m`

## Files
- `main.ipynb`: data exploration, feature engineering, model training and evaluation

## Tools
Python, pandas, numpy, seaborn, matplotlib, scikit-learn

## Author
Khushi Singla | https://www.linkedin.com/in/khushiisinglaa/

## Certificate
[View my certificate](churn_certificate.pdf)
