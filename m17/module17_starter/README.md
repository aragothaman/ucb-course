# Comparing Classifiers: Bank Marketing (Practical Application III)

Notebook: [`prompt_III.ipynb`](prompt_III.ipynb) · Data: `data/bank-additional-full.csv` · Reference paper: [`CRISP-DM-BANK.pdf`](CRISP-DM-BANK.pdf) (Moro et al., 2011)

This project compares K-Nearest Neighbors, Logistic Regression, Decision Trees and Support Vector Machines. The task is to predict whether a client of a Portuguese bank will subscribe to a term deposit after a telephone marketing call. The write-up follows the CRISP-DM phases.

---

## 1. Business Understanding

- **Context:** The data comes from 17 direct-marketing campaigns, May 2008 to November 2010, run by a Portuguese bank by phone.
- **Objective:** Predict whether a client subscribes to a term deposit (`y`). The bank can then call the clients most likely to subscribe, which lowers cost per sale and makes campaigns more efficient.
- **Success criteria:** The model must beat the naive baseline. Because the classes are imbalanced, ROC-AUC and F1 matter more than raw accuracy.

## 2. Data Understanding

- 41,188 rows, 20 input features and the target `y`. There are no null values, but six categorical columns use `"unknown"` as a missing-value marker (`default` has 8,597). There are 12 duplicate rows.
- **Class imbalance:** About 88.7% of clients said "no" and 11.3% said "yes".
- **`duration` (call length) is a leakage risk.** It is only known after the call, so it is excluded from every realistic model.
- **Exploratory findings** (visualizations in the notebook):
  - Subscription rates vary a lot by contact month, from 6% in May to about 50% in March, September, October and December.
  - A previously successful contact leads to 65% subscription, against 9% for clients with no previous contact.
  - Subscription is far higher when the 3-month euribor rate is low.

## 3. Data Preparation

- **Experiment A (bank-client features only, as the assignment specifies):** `age`, `job`, `marital`, `education`, `default`, `housing`, `loan`.
- **Experiment B (extension):** All features except `duration`, 52 columns after encoding.
- **Encoding:** Categorical features are one-hot encoded with the first level dropped. `"unknown"` is kept as its own category. The target is mapped to 0/1.
- **Split and scaling:** A stratified 70/30 train/test split with a fixed random seed. Features are standardized with a scaler fit on the training data only, which matters for KNN and SVM.

## 4. Modeling

- **Baseline:** A classifier that always predicts "no".
- **Default-setting comparison:** Logistic Regression, KNN, Decision Tree and SVM, with fit time recorded.
- **Tuning:** `GridSearchCV` scored on ROC-AUC.

  | Model | Grid |
  |---|---|
  | Logistic Regression | `C` |
  | KNN | `n_neighbors`, `weights` |
  | Decision Tree | `max_depth`, `min_samples_leaf` |
  | SVM | `C`, kernel |

  The SVM was tuned on an 8,000-row subsample for speed, then refit on the full training set. This may leave it under-tuned.
- **Feature importance:** Permutation importance on a gradient-boosting model, using the all-features set.

## 5. Evaluation

**Baseline accuracy: 88.7%.**

### Experiment A: bank-client features only

| Model | Train time (s) | Train acc. | Test acc. | Tuned test acc. | Tuned F1 | Tuned ROC-AUC |
|---|---|---|---|---|---|---|
| Logistic Regression | 0.006 | 0.887 | 0.887 | 0.887 | 0.00 | 0.654 |
| KNN | 0.001 | 0.891 | 0.877 | 0.887 | 0.01 | 0.639 |
| Decision Tree | 0.037 | 0.919 | 0.864 | 0.887 | 0.08 | 0.662 |
| SVM | 5.2 | 0.887 | 0.887 | 0.887 | 0.00 | 0.558 |

### Experiment B: all features except `duration`

| Model | Train time (s) | Default test acc. | Tuned test acc. | Tuned F1 | Tuned ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.019 | 0.901 | 0.901 | 0.34 | 0.803 |
| KNN | 0.001 | 0.894 | 0.900 | 0.30 | 0.783 |
| Decision Tree | 0.089 | 0.838 | 0.900 | 0.37 | 0.804 |
| SVM | 10.9 | 0.901 | 0.901 | 0.33 | 0.720 |

### Most predictive features (all features, no `duration`)

1. `nr.employed`, the quarterly number of employees. This is the largest by a wide margin.
2. `emp.var.rate`
3. `month`
4. `cons.conf.idx`
5. `euribor3m`
6. `contact` (cellular vs. telephone)

`campaign`, `pdays`, `cons.price.idx` and `poutcome` follow. Client demographics (age, job, marital status, education, loans) are the weakest group.

## 6. Conclusions

1. **Bank-client features alone are almost useless.** Every model matches the 88.7% baseline, and F1 is near zero. These models effectively predict "no" for everyone, and ROC-AUC of 0.56–0.66 shows little real signal.
2. **Adding the contact, previous-campaign and economic features helps.** ROC-AUC rises to about 0.80 and F1 to about 0.30–0.37. Accuracy reaches only about 90% (+1.3 points). Accuracy is a poor measure here because the baseline is already so high.
3. **Logistic Regression and the tuned Decision Tree are the best models.** Both reach an AUC of about 0.80, and Logistic Regression is the simplest, fastest and most interpretable. The SVM is the slowest and weakest, though it may be under-tuned. KNN is in between. An untuned Decision Tree overfits badly (99.6% train vs. 83.8% test).
4. **Timing and macro-economic conditions drive subscription more than who the client is.** This suggests campaigns should be timed to favorable conditions. It also means the models may not carry over to a different economic period.
5. **The gap to the paper is mainly `duration`.** Moro et al. report an SVM ROC-AUC of 0.938, but they used call `duration`, which they found to be the most relevant input. Without it, about 0.80 is the realistic level for these models. The paper reports AUC and lift, not accuracy.

## 7. Deployment: Recommendations and Next Steps

- Use the model to rank clients by predicted probability and call the top of the list first, instead of making a hard yes/no prediction. Evaluate with the lift curve, precision and recall.
- Tune the decision threshold to match the cost of a call against the value of a sale.
- Try class weighting or resampling. In a quick check, balanced class weights on logistic regression raised F1 to about 0.46 at the cost of accuracy.
- Try gradient boosting. In a quick check it reached an AUC of about 0.81 without tuning.
- Engineer features such as a "previously contacted" flag from `pdays == 999`, and treat `"unknown"` values more carefully.
- Tune the SVM on the full training set.
- Validate on a later time period before relying on the model.

## Reproducing

From the repository root, with the project's `uv` environment:

```
uv run jupyter nbconvert --to notebook --execute --inplace m17/module17_starter/prompt_III.ipynb
```
