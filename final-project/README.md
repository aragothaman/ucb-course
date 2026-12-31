# Telco Customer Churn: Prediction and Retention Drivers

**Author:** Arun Ragothaman

## Executive summary

Using the IBM Telco Customer Churn dataset (7,043 customers, 26.5% churned), this project builds and compares models that predict which customers will leave, and identifies what drives churn. Churn is concentrated among **month-to-month contract holders, first-year customers, fiber optic users and electronic-check payers**. Six model families were tuned with cross-validated search and compared on precision and recall. All of them rank customers about equally well (**test ROC-AUC 0.84-0.85**), so a customer's churn risk is largely explained by a few simple features. **Gradient boosting with class weights** is recommended as the production model, with **logistic regression** as the explainable companion. At a threshold that catches about 80% of churners, roughly **52% of the customers flagged actually churn**. Two follow-up explorations found no benefit from SMOTE oversampling over class weights, and none from a Keras / TensorFlow neural network over scikit-learn's MLP.

## Contents

1. [Problem statement](#1-problem-statement)
2. [Project flow](#2-project-flow)
3. [Exploratory data analysis and baseline](#3-exploratory-data-analysis-and-baseline)
4. [Model comparison and results](#4-model-comparison-and-results)
5. [Key churn factors and their significance](#5-key-churn-factors-and-their-significance)
6. [Experiment: SMOTE vs class weights](#6-experiment-smote-vs-class-weights)
7. [Exploration: neural networks (scikit-learn MLP vs Keras / TensorFlow)](#7-exploration-neural-networks-scikit-learn-mlp-vs-keras--tensorflow)
8. [Recommendations and next steps](#8-recommendations-and-next-steps)
9. [Repository guide](#9-repository-guide)

## 1. Problem statement

**Business rationale.** Acquiring a new telecom customer costs roughly 5-25x more than retaining one. If the customers likely to churn, and the reasons, can be identified, the company can target retention offers at the right customers at the right time rather than discounting across the board.

**Research question.** Can telecom customers likely to churn be predicted from their demographics, account details and subscribed services, and which factors drive churn most?

**Data.** [IBM Telco Customer Churn dataset](https://www.kaggle.com/datasets/yeanzc/telco-customer-churn-ibm-dataset) (Kaggle), stored at `data/Telco_customer_churn.xlsx`: 7,043 customers and 33 columns covering demographics, account details, services, billing and the churn outcome.

**Evaluation approach.** Only about 27% of customers churn, so accuracy is misleading (a model that predicts "no churn" for everyone is about 73% accurate). Models are compared on **ROC-AUC** (ranking quality, threshold-independent), plus **precision and recall**, since missing a churner is costlier than sending an unneeded offer. The full problem statement is in [Capstone 11.1 - Problem Statement.md](Capstone%2011.1%20-%20Problem%20Statement.md).

## 2. Project flow

```
Problem statement
      |
      v
EDA + baseline            churn_eda.ipynb
 clean, explore, engineer features, baseline logistic regression
      |
      v
Model comparison          churn_modeling.ipynb
 6 model families, hyperparameter tuning, threshold tuning,
 precision / recall comparison table
      |
      +----> Business recommendations (v1, assumption-based)   churn_business_recommendations.ipynb
      |
      +----> Business recommendations (v2, data-only)          churn_business_recommendations_v2.ipynb
      |
      +----> Feature analysis: random forest permutation importance
      |        churn_rf_permutation_importance.ipynb
      |
      +----> Experiment: SMOTE vs class weights     churn_smote_experiment.ipynb
      |
      +----> Exploration: sklearn MLP vs Keras      churn_neural_networks.ipynb
      |
      v
Recommendations
```

All notebooks share one cleaning and feature-engineering recipe and one stratified 80/20 train/test split (`random_state=42`), so their results are directly comparable. The test set is used once for final reporting; all tuning and threshold selection use the training set only.

## 3. Exploratory data analysis and baseline

Notebook: [churn_eda.ipynb](churn_eda.ipynb)

**Cleaning and leakage control**
- `Total Charges` was converted to numeric. Its 11 blanks are new customers with zero tenure, so they were imputed as 0.
- No duplicate rows or customer IDs. Constant and identifier columns were removed.
- `Churn Score`, `Churn Reason`, `Churn Label` and `CLTV` leak the outcome and are excluded from every model (`Churn Reason` is used for exploration only).
- IQR (Tukey fence) checks and box plots on tenure, monthly charges and total charges found no outliers.

**What the EDA found**
- **Contract type** is the strongest driver: 43% of month-to-month customers churn vs 11% (one year) and 3% (two year).
- **Fiber optic** customers churn at 42% vs 19% for DSL. **Electronic check** payers churn at 45% vs 15-19% for other methods.
- **Tenure** matters: churners are concentrated in the first year.
- Customers **with dependents** (6.5%), **online security** (15%) or **tech support** (15%) rarely churn.
- Gender and phone service have almost no effect.
- Top stated reasons for leaving: support-staff attitude and competitor offers (speed, data, price).

**Feature engineering.** Tenure groups, number of add-on services, internet / month-to-month / autopay flags and average monthly spend.

**Baseline.** A class-weighted logistic regression reached ROC-AUC 0.849, recall 0.791 and precision 0.518 on the test set, against 0.500 and 0.000 for a majority-class dummy.

## 4. Model comparison and results

Notebook: [churn_modeling.ipynb](churn_modeling.ipynb)

Six model families (logistic regression, K-nearest neighbours, SVM, random forest, histogram gradient boosting and a scikit-learn neural network) were each tuned with `RandomizedSearchCV` (stratified 5-fold CV, optimising ROC-AUC) on the training set. Imbalance is handled with class weights where supported. Decision thresholds were then chosen from out-of-fold training predictions at two operating points: the **F1-optimal** threshold and a threshold targeting **80% recall**. All figures below are on the held-out test set (1,409 customers).

| Model | CV AUC | Test AUC | Precision @0.5 | Recall @0.5 | Precision @F1 | Recall @F1 | F1 @F1 | Precision @80%R | Recall @80%R |
|---|---|---|---|---|---|---|---|---|---|
| Gradient boosting (HGB) | 0.863 | **0.854** | 0.514 | 0.799 | **0.573** | 0.725 | **0.640** | 0.532 | 0.783 |
| Random forest | 0.861 | 0.853 | 0.533 | 0.794 | 0.558 | 0.733 | 0.634 | **0.535** | 0.789 |
| Neural network (sklearn MLP) | 0.860 | 0.851 | 0.643 | 0.529 | 0.523 | 0.781 | 0.627 | 0.507 | **0.826** |
| Logistic regression | 0.859 | 0.849 | **0.652** | 0.551 | 0.534 | 0.743 | 0.621 | 0.522 | 0.783 |
| SVM (RBF) | 0.857 | 0.849 | 0.591 | 0.666 | 0.542 | 0.727 | 0.621 | 0.510 | 0.751 |
| K-nearest neighbours | 0.847 | 0.840 | 0.604 | 0.588 | 0.564 | 0.693 | 0.622 | 0.520 | 0.805 |

`@0.5` = default threshold. `@F1` = threshold maximising F1. `@80%R` = threshold targeting 80% recall. The notebook also reports PR-AUC and the best hyperparameters for each model.

**Takeaways**
- **The models are nearly tied.** The best and worst differ by about 0.015 AUC, which is within sampling noise on 1,409 test customers. Untuned logistic regression already scored 0.859 in CV, so the signal is mostly linear and driven by contract, tenure, internet service and payment method.
- **Tuning helped most where defaults were poor:** KNN gained +0.052 CV AUC and the SVM +0.029. Logistic regression and the MLP were already near their ceiling.
- **Precision and recall depend on the threshold, not the model.** At 0.5, class-weighted tree models catch about 80% of churners at about 51-53% precision, while logistic regression and the MLP (no class weighting) are more conservative. Once thresholds are tuned, every model lands in the same band: about 52-57% precision at 69-78% recall (F1 point) and about 51-54% precision at 75-83% recall (80%-recall point).
- **Threshold transfer is imperfect.** The 80%-recall target gave 75-83% recall on the test set.
- **Business reading.** At about 80% recall and 52% precision, roughly half of the customers who receive an offer would have churned anyway. That is worthwhile only if the offer is cheap relative to a customer's value.

## 5. Key churn factors and their significance

Notebook: [churn_rf_permutation_importance.ipynb](churn_rf_permutation_importance.ipynb)

Permutation importance on the tuned random forest (test set, 30 shuffles) was combined with churn-rate evidence and chi-square tests (Cramér's V as effect size) to rank what drives churn. Correlated columns (for example `contract` and `is_month_to_month`) were also shuffled together, because single-feature importance understates their shared signal. Overall churn is 26.5%.

| Tier | Factor | Model reliance (drop in test AUC when shuffled) | Highest-risk level | Lowest-risk level | Effect size (Cramér's V) |
|---|---|---|---|---|---|
| **High** | **Contract** | **0.131** | Month-to-month: 42.7% churn | Two-year: 2.8% | 0.41 (large) |
| **High** | **Internet service** | 0.041 | Fiber optic: 41.9% | No internet: 7.4% | 0.32 (medium) |
| **High** | **Dependents** | 0.037 | No dependents: 32.6% | Dependents: 6.5% | 0.25 (small-medium) |
| **High** | **Tenure** | 0.028 | First 9 months: 49.8% | 55+ months: 7.8% | 0.35 (medium) |
| **High** | **Spend / total charges** | 0.016 | Lowest-charges quartile: 43.3% | Highest quartile: 14.5% | 0.24 (small-medium) |
| Low | Payment method | 0.002 | Electronic check: 45.3% | Credit card (auto): 15.2% | 0.30 (medium) |
| Low | Add-on services | 0.002 | 1 add-on: 45.8% | 6 add-ons: 5.3% | 0.24 |
| Low | Paperless billing | 0.000 | Paperless: 33.6% | Not paperless: 16.3% | 0.19 |
| None | Gender | 0.000 | Female: 26.9% | Male: 26.2% | 0.009, not significant (p = 0.47) |

The full model scores 0.853 test AUC, so shuffling contract alone brings it to about 0.72. Tiers: High = AUC drop of 0.010 or more; Low = under 0.003 but above noise; None = indistinguishable from zero. The notebook has the exact figures for all 25 inputs.

**Takeaways**
- **Contract type dominates.** Month-to-month customers churn at about 15 times the rate of two-year customers, and the model leans on contract far more than on anything else.
- **Five factors carry the signal:** contract, internet service (fiber), dependents, tenure and accumulated spend. The top five single features account for 86% of the model's total reliance. Total charges largely proxies for tenure, so it is not an independent effect.
- **Strong raw associations are not unique influence.** Payment method, paperless billing, online security and tech support show large churn gaps but near-zero model importance, because their effect overlaps with contract, tenure and internet service (78% of electronic-check payers are on month-to-month contracts, against 55% overall). They are useful flags for finding at-risk customers, but unlikely to be standalone retention levers.
- **Gender and phone service have no significant effect** (p = 0.47 and 0.32).
- **Reliability.** Rankings are stable across repeats and across metrics (ROC-AUC and PR-AUC), and agree with the forest's built-in importance (rank correlation 0.93), which overstates redundant and continuous features. These are model dependencies, not causal effects.

## 6. Experiment: SMOTE vs class weights

Notebook: [churn_smote_experiment.ipynb](churn_smote_experiment.ipynb)

**Hypothesis.** Oversampling churners with SMOTE might beat class weighting, especially for models with no `class_weight` option.

**Design.** Same six models, same tuning protocol and same split. Arm A uses class weights (searched as a hyperparameter). Arm B uses **SMOTENC** (SMOTE for mixed numeric and categorical data) inside each CV training fold, with `class_weight` removed and the oversampling ratio and neighbour count tuned. Thresholds are chosen the same way in both arms.

**Result: not supported. SMOTENC gave no benefit.**
- CV AUC was lower for 5 of 6 models (by 0.001-0.004; KNN flat). Test AUC was 0.000-0.007 lower.
- At 0.5 SMOTE only moved models along their precision-recall curves. After threshold tuning, precision at 80% recall differed by 0.015 or less for every model, and best F1 was 0.613-0.634 with SMOTE vs 0.621-0.640 with class weights.
- Every search picked the mildest oversampling offered (ratio 0.6), and tuning took 1.2-4.9x longer.

**Decision.** Class weights plus threshold tuning is simpler and at least as good, so the main comparison uses it.

## 7. Exploration: neural networks (scikit-learn MLP vs Keras / TensorFlow)

Notebook: [churn_neural_networks.ipynb](churn_neural_networks.ipynb)

The problem statement lists neural networks as a technique, so two implementations were tuned and compared: scikit-learn's `MLPClassifier` and a Keras / TensorFlow network (with dropout, L2, class weights and early stopping, wrapped to work with scikit-learn's CV tools).

| | CV AUC | Test AUC | Test PR-AUC | Tuning time |
|---|---|---|---|---|
| scikit-learn MLP | 0.860 | 0.851 | 0.648 | about 3 s |
| Keras / TensorFlow | 0.860 | 0.852 | 0.643 | about 138 s |
| Logistic regression (reference) | 0.859 | 0.849 | 0.646 | under 1 s |
| Gradient boosting (reference) | 0.863 | 0.854 | 0.673 | about 5 s |

**Findings**
- The two networks are indistinguishable. All 12 Keras candidates scored 0.857-0.860 CV AUC, and the smallest networks won. This is a small tabular dataset with a mostly linear signal, so extra capacity has little to learn.
- Differences at the 0.5 threshold come only from class weights (Keras used them, the sklearn MLP cannot). After threshold tuning both sit in the same precision / recall band.
- Neither network beats logistic regression or gradient boosting, and Keras costs about 45x more to tune. Keras / TensorFlow would be worth the overhead for much larger data, non-tabular inputs or custom losses.

## 8. Recommendations and next steps

**Recommendations**
- **Production model:** gradient boosting with class weights (random forest is equivalent), with the threshold set from the retention campaign's economics: cost of an offer vs the value of a saved customer.
- **Explaining drivers to the business:** logistic regression, as the interpretable companion.
- **Retention levers suggested by the data:** steer month-to-month customers toward longer contracts, improve first-year onboarding, investigate fiber optic pricing and quality, promote tech support and online security, and encourage autopay over electronic check.

**Limitations**
- Results come from a single 80/20 split, and model differences are within sampling noise.
- The dataset is a single snapshot. Churn dynamics over time are not captured.
- Hyperparameter searches are random and shallow (12-30 draws per model).

**Next steps**
- Replace the F1-optimal threshold with a cost-based one once offer cost and customer lifetime value are known.
- Add SHAP for per-customer explanations, and check logistic regression coefficient stability under collinearity (monthly vs total charges, tenure). Permutation importance is already done (section 5).
- Repeated cross-validation or bootstrap intervals on the test metrics.
- Test other resamplers (ADASYN, under-sampling) and lower SMOTE ratios if resampling is revisited.

## 9. Repository guide

| File | Purpose |
|---|---|
| [churn_eda.ipynb](churn_eda.ipynb) | Data cleaning, EDA, feature engineering, baseline model |
| [churn_modeling.ipynb](churn_modeling.ipynb) | Six tuned models, threshold tuning, precision / recall comparison table |
| [churn_business_recommendations.ipynb](churn_business_recommendations.ipynb) | Churn cost by segment, risk scoring, campaign economics, what-if levers and prioritised recommendations. Version 1: uses an assumed offer cost and success rate |
| [churn_business_recommendations_v2.ipynb](churn_business_recommendations_v2.ipynb) | Version 2: churn reasons, high-risk segments and their cost, risk-model flags, and a draft action list using only measured evidence (no assumed costs or effects) |
| [churn_rf_permutation_importance.ipynb](churn_rf_permutation_importance.ipynb) | Random forest permutation importance, grouped importance and the churn-factor summary |
| [churn_smote_experiment.ipynb](churn_smote_experiment.ipynb) | Experiment: SMOTENC vs class weights |
| [churn_neural_networks.ipynb](churn_neural_networks.ipynb) | Exploration: scikit-learn MLP vs Keras / TensorFlow |
| [Capstone 11.1 - Problem Statement.md](Capstone%2011.1%20-%20Problem%20Statement.md) | Original problem statement |
| `data/` | Raw dataset |

**Running the notebooks.** The environment is managed with `uv`. From the repository root, run `uv sync`, then `uv run jupyter lab`, and run notebooks from the `final-project` folder so the relative `data/` path resolves. Dependencies include scikit-learn, imbalanced-learn, TensorFlow and Keras. The modeling and experiment notebooks take roughly 1-2 minutes to run end to end, and the neural network notebook about 3 minutes.

## Contact and further information

Arun Ragothaman, aragothaman@gmail.com
