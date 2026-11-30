# Real Estate Housing Price Prediction (Ridge & Lasso Regression)

## Project Overview
This project focuses on predicting real estate housing prices using Machine Learning regression techniques. It compares Ordinary Least Squares (OLS), Ridge Regression, and Lasso Regression.

## Dataset
- **File:** `housing_data.xlsx`
- **Target Variable:** `median_house_value`
- **Categorical Feature:** `ocean_proximity`

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Google Colab

## Project Workflow
1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Missing Value Handling
4. Feature Engineering
5. Categorical Feature Encoding
6. Train-Test Split
7. Feature Scaling and Preprocessing
8. OLS Regression
9. Ridge Regression
10. Lasso Regression
11. Hyperparameter Tuning using GridSearchCV
12. Model Evaluation
13. Residual Analysis
14. Model and Results Saving

## Models Evaluated
- Ordinary Least Squares (OLS)
- Ridge Regression
- Lasso Regression
- Tuned Ridge Regression
- Tuned Lasso Regression

## Model Performance

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| OLS | 50888.66 | 72668.54 | 0.5970 |
| Lasso | 50888.80 | 72668.62 | 0.5970 |
| Tuned Lasso | 50889.73 | 72668.97 | 0.5970 |
| Ridge | 50897.58 | 72677.92 | 0.5969 |
| Tuned Ridge | 50897.58 | 72677.92 | 0.5969 |

**Best Performing Model:** OLS Regression

## Project Structure
```text
Task_02_Housing_Price_Prediction/
├── data/
│   └── housing_data.xlsx
├── figures/
│   ├── actual_vs_predicted.png
│   ├── residual_distribution.png
│   └── residuals_vs_predicted.png
├── models/
│   ├── ols_model.pkl
│   └── preprocessor.pkl
├── results/
│   ├── model_comparison.csv
│   └── prediction_results.csv
├── Housing_Price_Prediction.ipynb
└── README.md
```

## How to Run
1. Clone or download this repository.
2. Open `Housing_Price_Prediction.ipynb` using Google Colab or Jupyter Notebook.
3. Upload the dataset from the `data` folder.
4. Run the notebook cells sequentially.

## Conclusion
OLS Regression achieved the lowest RMSE among the evaluated models, making it the best-performing model in this experiment.

## Author
**Shafiul Islam**
