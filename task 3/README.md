# Task 3: Customer Churn Classification

## Project Overview
This project builds machine learning models to predict whether a telecommunications customer is likely to leave the service (churn). The project compares Random Forest and XGBoost classifiers.

## Dataset
- **File:** `data/cleaned_customer_churn.xlsx`
- **Rows:** 7,043 records in the original Telco Customer Churn dataset
- **Target:** `Churn` (`No` = 0, `Yes` = 1)
- `customerID` was removed, `TotalCharges` was converted to numeric, and missing values were handled through preprocessing.

## Workflow
1. Load and inspect the customer churn dataset.
2. Perform exploratory data analysis (EDA).
3. Separate features and target; split the data into stratified training and test sets.
4. Impute missing values, scale numerical features, and one-hot encode categorical features.
5. Apply SMOTE to the training data to address class imbalance.
6. Train and evaluate Random Forest and XGBoost models.
7. Compare model metrics, ROC curves, confusion matrices, and feature importance.
8. Save trained models, predictions, comparison results, and figures.

## Model Performance

| Metric | Random Forest | XGBoost |
|---|---:|---:|
| Accuracy | 77.29% | 77.86% |
| Precision | 57.42% | 57.71% |
| Recall | 55.88% | 62.03% |
| F1 Score | 56.64% | 59.79% |
| Test ROC-AUC | 0.8171 | 0.8388 |
| 5-fold CV ROC-AUC (reported) | 0.9281 | 0.9365 |

**Best-performing model:** XGBoost, based on the reported test metrics.

*Note:* The reported cross-validation scores were calculated on the SMOTE-resampled training data. They are reported separately from the held-out test ROC-AUC and should be interpreted with that evaluation setup in mind.

## Key Findings
- XGBoost achieved higher accuracy, recall, F1 score, and ROC-AUC than Random Forest on the test set.
- The most influential features in the XGBoost model included month-to-month contract, lack of online security, fiber-optic internet service, electronic-check payment method, and lack of tech support.
- Recall is important in churn prediction because missing a customer who is likely to churn can reduce the opportunity for retention efforts.

## Project Structure

```text
Task_03_Customer_Churn_Classification/
├── data/
│   └── cleaned_customer_churn.xlsx
├── figures/
│   ├── random_forest_confusion_matrix.png
│   ├── random_forest_roc.png
│   ├── xgboost_confusion_matrix.png
│   ├── xgboost_roc.png
│   ├── roc_comparison.png
│   └── top_10_feature_importance.png
├── models/
│   ├── random_forest_model.pkl
│   ├── xgboost_model.pkl
│   └── preprocessor.pkl
├── results/
│   ├── final_model_comparison.csv
│   ├── prediction_results.csv
│   └── top_10_features.csv
├── Customer_Churn_Classification.ipynb
└── README.md
```

## How to Run
1. Open `Customer_Churn_Classification.ipynb` in Google Colab or Jupyter Notebook.
2. Install the required packages if they are not already installed:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost openpyxl
   ```
3. Ensure the dataset path in the notebook points to the correct file.
4. Run the notebook cells in order.

## Author
Shafiul Islam
