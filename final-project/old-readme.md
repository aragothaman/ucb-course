# Telco Customer Churn: Exploratory Analysis and Baseline Model

**Author:** Arun Ragothaman

## Executive summary

Using the IBM Telco Customer Churn dataset (7,043 customers), the data was cleaned, the differences between customers who leave and those who stay were explored, additional features were engineered and a baseline logistic regression model was trained. About 26.5% of customers churn. Churn is concentrated among **month-to-month contract holders, new customers (first year), fiber optic internet users and electronic-check payers**, while customers with longer contracts, dependents, online security or tech support rarely leave. The baseline model reaches a **ROC-AUC of 0.85 and recall of 0.79** on a held-out test set, versus 0.50 and 0.00 for a majority-class dummy.

## Rationale

Acquiring a new telecom customer costs roughly 5–25x more than retaining one. If the customers likely to churn, and the reasons, can be identified, the company can target retention offers at the right customers at the right time rather than discounting across the board.

## Research question

Can telecom customers likely to churn be predicted from their demographics, account details and subscribed services, and which factors drive churn most?

## Data sources

[IBM Telco Customer Churn dataset](https://www.kaggle.com/datasets/yeanzc/telco-customer-churn-ibm-dataset) (Kaggle), stored at `data/Telco_customer_churn.xlsx`: 7,043 customers and 33 columns covering demographics, account details, services, billing and the churn outcome.

## Methodology

1. **Cleaning:** converted `Total Charges` to numeric (11 blanks are new customers with zero tenure, so imputed as 0); checked duplicates (none); removed constant and identifier columns.
2. **Leakage control:** `Churn Score`, `Churn Reason`, `Churn Label` and `CLTV` are excluded from the model (`Churn Reason` is used only for exploration).
3. **Outlier analysis:** IQR (Tukey fence) checks and box plots on tenure, monthly charges and total charges found no outliers.
4. **EDA:** churn rate by every categorical feature, distributions of continuous features by churn status, correlation heatmap and stated churn reasons.
5. **Feature engineering:** tenure groups, number of add-on services, internet / month-to-month / autopay flags, and average monthly spend.
6. **Baseline model:** class-weighted logistic regression (stratified 80/20 split). Because only ~27% of customers churn, accuracy is misleading, so the primary metric is **ROC-AUC**, supported by **recall** (missing a churner costs more than a wasted offer), precision and F1.

## Results

| Model | Accuracy | ROC-AUC | Precision | Recall | F1 |
|---|---|---|---|---|---|
| Majority-class dummy | 0.735 | 0.500 | 0.000 | 0.000 | 0.000 |
| Logistic regression (balanced) | 0.749 | 0.849 | 0.518 | 0.791 | 0.626 |

- **Contract type** is the strongest driver: 43% of month-to-month customers churn vs. 11% (one year) and 3% (two year).
- **Fiber optic** customers churn at 42% vs. 19% for DSL; **electronic check** payers churn at 45% vs. 15–19% for other methods.
- **Tenure** matters: churners are concentrated in the first year.
- Customers **with dependents** (6.5%), **online security** (15%) or **tech support** (15%) rarely churn.
- Gender and phone service have almost no effect.
- The baseline catches 79% of churners; about half of the customers it flags actually churn, the expected trade-off of favouring recall.
- Top stated reasons for leaving: support-staff attitude and competitor offers (speed, data, price).

## Next steps

- Cross-validate the baseline and compare against random forest / gradient boosting and a neural network.
- Tune the decision threshold using the business cost of missed churners vs. unnecessary offers.
- Use regularisation or tree-based importances to handle collinear features and rank churn drivers.
- Investigate fiber optic pricing/quality and first-year onboarding as retention levers.

## Outline of project

- [churn_eda.ipynb](churn_eda.ipynb): data cleaning, EDA, feature engineering and baseline model
- [churn_modeling.ipynb](churn_modeling.ipynb): six tuned models compared (logistic regression, KNN, SVM, random forest, gradient boosting, sklearn MLP), SMOTENC vs class weights, threshold tuning and a precision/recall comparison table
- [churn_neural_networks.ipynb](churn_neural_networks.ipynb): scikit-learn MLP vs Keras / TensorFlow network, tuned and compared on precision and recall
- [Capstone 11.1 - Problem Statement.md](Capstone%2011.1%20-%20Problem%20Statement.md): original problem statement
- `data/`: raw dataset

## Contact and further information

Arun Ragothaman, aragothaman@gmail.com
