# What Drives the Price of a Used Car?

Analysis of ~426K Kaggle used-car listings to tell a used-car dealership which attributes drive price. Follows CRISP-DM.

**Notebook:** [prompt_ii.ipynb](prompt_ii.ipynb)

## Data
Download `vehicles.csv` (Kaggle used-cars dataset provided with the assignment) into `data/`. It is git-ignored because of its size.

## Approach
- Cleaned listings (price $1K–$100K, year ≥ 1990, odometer < 300K, dropped ID/text/sparse columns, engineered `age`).
- Modeled `log(price)` with Linear Regression, Ridge, Lasso and Random Forest, using 5-fold (3-fold for RF) cross-validated grid search.
- Metric: RMSE on log price (primary), R², and MAE in dollars.

## Summary of findings
_Fill in after running the notebook (see section 6 of the notebook):_
## 6. Findings and Recommendations (for the dealership)

> **TODO after running the notebook:** replace the bracketed items below with the numbers from the tables/plots above, then copy the same summary into `README.md`.

### What drives price
The following are the top drivers of price (parameter and the corresponding drop after permutation importance test)

age             0.379
odometer        0.196
cylinders       0.102
drive           0.089
fuel            0.087
type            0.047
manufacturer    0.046

Therefore the most critical drivers of price are 

1. **Age and mileage** — Biggest drivers of price. Explains 35% of variance. 
2. **Manufacturer and body type** 
3. **Drivetrain, fuel, cylinders** 
4. **Condition and title status** 

### How good is the model
The best model (RandomForest) explains about 82% of price variation, with a typical error of about $3377 per car on unseen listings. It is a guide for pricing and sourcing, not a replacement for a vehicle inspection.

### Next steps
- Add `model` (and trim) information, and regional effects (`state`), to reduce error.
- Obtain dealer acquisition cost and days-on-lot so inventory can be optimised for **profit and turnover**, not just price.
- Try gradient boosting and compare; monitor model drift as the market changes.
- Listing prices are asking prices, not sale prices; validate against actual sold data.
