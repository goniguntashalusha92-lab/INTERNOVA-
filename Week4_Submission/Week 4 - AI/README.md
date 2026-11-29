# Week 4 - Machine Learning Algorithms & Model Evaluation

6-Week AI Internship | Domain: Artificial Intelligence

**Name:** ____________________  **College:** Sri Venkateswara College of Engineering (SVCE), B.Tech CSM (CSE - AI & ML)

## Project structure
```
Week 4 - AI
|-- Project_Report.pdf               Full report (Tasks 1-5)
|-- Task1_ML_Algorithms_Report.pdf   Task 1 as a separate 2-page report
|-- Week4_ML_Project.ipynb           Notebook with Tasks 2, 3, 4 and 5 (all outputs included)
|-- Dataset.csv                      Mini project dataset (Breast Cancer Wisconsin - Diagnostic)
|-- Datasets/                        iris.csv, diabetes.csv, breast_cancer.csv
|-- Screenshots/                     Code + output image of every notebook cell
`-- README.md
```

## Tasks and datasets
| Task | What was built | Dataset (source) |
|---|---|---|
| 1 | Report on Logistic Regression, Decision Tree, KNN, Linear Regression | - |
| 2 | Classification: Logistic Regression, Decision Tree, KNN | Iris - R. A. Fisher (1936), UCI ML Repository |
| 3 | Regression: Linear Regression with actual-vs-predicted and residual plots | Diabetes - Efron, Hastie, Johnstone & Tibshirani (2004) |
| 4 | Evaluation: accuracy, precision, recall, confusion matrix, MAE, MSE, RMSE, R2 + comparison table | Results of Tasks 2 and 3 |
| 5 | Mini project: Breast Cancer Classification - Logistic Regression vs Decision Tree vs Random Forest | Breast Cancer Wisconsin (Diagnostic) - UCI ML Repository (`Dataset.csv`) |

All datasets are real, public datasets bundled with scikit-learn and exported to CSV.

## Key results (test sets)
| Model | Dataset | Result |
|---|---|---|
| Logistic Regression | Iris | Accuracy 93.33% |
| Decision Tree | Iris | Accuracy 96.67% |
| KNN (k=5) | Iris | Accuracy 93.33% |
| Linear Regression | Diabetes | MAE 42.8, RMSE 53.9, R2 0.453 |
| Logistic Regression | Breast Cancer | Accuracy 97.37%, Precision 100%, Recall 92.86% (best) |
| Random Forest | Breast Cancer | Accuracy 94.74%, Precision 97.37%, Recall 88.10% |
| Decision Tree | Breast Cancer | Accuracy 90.35%, Precision 94.29%, Recall 78.57% |

## How to run
```
pip install pandas numpy matplotlib scikit-learn notebook
jupyter notebook Week4_ML_Project.ipynb
```
Run the notebook from inside this folder so the relative paths `Datasets/...` and `Dataset.csv` work. A fixed `random_state=42` makes the results reproducible.
