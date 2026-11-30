# Iris Classification Project

## Project Overview
This project builds and evaluates machine learning classification models on the Iris dataset. The goal is to classify iris flowers into their species using four input features.

## Dataset
- **File:** `iris_data.xlsx`
- **Dataset size:** 150 rows and 5 columns
- **Input features:** 4
- **Target:** Iris species

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## Project Workflow
1. Load the Iris dataset from the Excel file using Pandas.
2. Perform exploratory data analysis using a Seaborn pairplot.
3. Split the data into training and testing sets using an 80/20 stratified split (`random_state=42`).
4. Standardize the features using `StandardScaler`.
5. Train a Logistic Regression classifier.
6. Train a Decision Tree classifier.
7. Evaluate both models using accuracy, precision, recall, and F1-score.
8. Generate confusion matrices.
9. Visualize 2D decision boundaries using `petal_length` and `petal_width`.
10. Save the figures, trained models, and evaluation results.

## Models Evaluated
- Logistic Regression
- Decision Tree Classifier

## Model Performance

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 93.33% | 93.33% | 93.33% | 93.33% |
| Decision Tree | 96.67% | 96.97% | 96.67% | 96.66% |

**Best Performing Model:** Decision Tree Classifier

## Project Structure
```text
Task_01_Iris_Classification/
├── data/
│   └── iris_data.xlsx
├── figures/
│   ├── logistic_confusion_matrix.png
│   ├── decision_tree_confusion_matrix.png
│   ├── logistic_decision_boundary.png
│   └── decision_tree_decision_boundary.png
├── models/
│   ├── logistic_regression.pkl
│   └── decision_tree.pkl
├── results/
│   ├── model_comparison.csv
│   ├── logistic_confusion_matrix.csv
│   └── decision_tree_confusion_matrix.csv
├── Iris_Classification_Project.ipynb
└── README.md
```

## How to Run
1. Download or clone the project.
2. Open `Iris_Classification_Project.ipynb` in Google Colab or Jupyter Notebook.
3. Make sure `iris_data.xlsx` is available in the `data` folder (upload it if using Google Colab).
4. Run the notebook cells in order.

## Conclusion
The Decision Tree classifier achieved the highest accuracy (96.67%) among the two evaluated models. Logistic Regression achieved 93.33% accuracy.

## Author
**Shafiul Islam**
