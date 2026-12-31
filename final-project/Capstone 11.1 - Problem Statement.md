# Capstone 11.1: Problem Statement

## Question

Can we predict which telecom customers are likely to churn from their demographics, account details, and subscribed services? And which factors drive churn most, so the company can target retention efforts? 

This is an important question for the business as acquiring customers costs 5–25x retaining them; Understanding key drivers of churn can enable timely and accurate intervention to retain them. 

## Data

I plan to use the [IBM Telco Customer Churn dataset](https://www.kaggle.com/datasets/yeanzc/telco-customer-churn-ibm-dataset) from Kaggle (about 7,000 customers). It would likely include:

- **Demographics:** gender, senior citizen status, partner, dependents
- **Account information:** tenure, contract type, paperless billing, payment method
- **Services:** phone, internet type, online security, tech support, streaming
- **Billing:** monthly charges and total charges
- **Target:** whether the customer churned (yes/no)

Note: this version also contains `Churn Reason`, `Churn Score`, and `CLTV`. `Churn Reason` and `Churn Score` leak the outcome, so they will be excluded from the predictive model and used only for exploratory analysis.

## Techniques

1. **Logistic regression:** an interpretable baseline that shows which features push churn up or down.
2. **Tree-based ensembles (random forest or gradient boosting):** capture non-linear relationships and feature interactions, and rank feature importance.
3. **Neural Networks** : capture complex features and compare with simpler models to evaluate.  
4. **Class-imbalance handling and threshold tuning:** class weights or SMOTE, evaluated with precision/recall/F1 and ROC-AUC, since only about 27% of customers churn and accuracy alone would be misleading.
