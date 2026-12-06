# Insurance Renewal Response Classifier

> **Imbalanced, cost-sensitive classification on the IBM Watson auto-insurance customer dataset**

## Overview

This project predicts whether a car-insurance customer will **respond to a renewal offer**, using the *IBM Watson Marketing Customer Value* dataset.

When a policy comes up for renewal, the company sends the customer one of four offers through an agent, a branch, a call center or the web. 14.3% of the records respond. Predicting who will respond lets the company spend its contacts where they work. The challenges are **class imbalance**, a mix of numeric and categorical features, and a hidden property of the file: **every responding customer is written 6 times**.

## Dataset

| | |
|---|---|
| **Source** | IBM Watson Analytics sample data, shared on Kaggle |
| **Download** | https://www.kaggle.com/datasets/pankajjsh06/ibm-watson-marketing-customer-value-data |
| **File** | `data/WA_Fn-UseC_-Marketing-Customer-Value-Analysis.csv` |
| **Rows** | 9,134 records of 8,044 different customers |
| **Features** | 22: 9 numeric, 12 categorical, 1 binary |
| **Target** | `Response`: 1,308 Yes (**14.3%**), 7,826 No |
| **Nature** | Simulated by IBM to resemble real company data |

A plain-English description of every column is in [`COLUMN_GUIDE.md`](COLUMN_GUIDE.md).

### The copies, and how they are handled

Every "No" customer appears once; every "Yes" customer appears **exactly 6 times**, with only `State`, `Policy` and `Policy Type` drawn at random for each copy (218 customers × 6 = 1,308 rows). The notebook:
- **keeps all rows** (the dataset as published and approved, 14.3% responders), and
- **splits by customer** everywhere (train/test and every cross-validation fold, with `StratifiedGroupKFold`), so no customer is ever on both sides of a split. Without this, a model could recognise copied customers and its scores would be inflated.

The shuffled columns have the same distribution in both classes (chi-square p = 0.43–0.91), so the copies create no false signal.

### Missing values

The original file has no missing values. The notebook adds them **openly in one documented step** (Section 1.6): 2–6% of the values in six columns, chosen completely at random with a fixed seed. A missing income of an unemployed customer is filled with 0, because every unemployed customer with a known income has an income of 0.

## Results

Cross-validation by customer on the training set; the test set (1,829 records of 1,609 unseen customers) is used once at the end. PR-AUC of guessing = 0.143.

| Model | Validation PR-AUC | Test PR-AUC | Test ROC-AUC |
|---|---|---|---|
| **Logistic Regression (final)** | 0.413 | 0.509 | 0.794 |
| Decision Tree | 0.355 | 0.448 | 0.772 |
| SVM | 0.371 | 0.367 | 0.645 |
| Bagging | 0.405 | 0.502 | 0.781 |
| Random Forest | 0.413 | 0.510 | 0.782 |
| AdaBoost | 0.404 | 0.512 | 0.789 |
| Stacking | 0.414 | 0.512 | 0.798 |

**Final model:** logistic regression (`C = 0.1`, L1) on 6 features with a **cost-based threshold of 0.155** (a missed responder costs 5 contacts). On the test set it finds **77% of the responders** (203 of 264), 1 in 3 contacts responds (twice the base rate), and the cost is 25% lower than at the default threshold.

## Project structure

```
Insurance-Renewal-Response-Classifier/
├── data/
│   └── WA_Fn-UseC_-Marketing-Customer-Value-Analysis.csv
├── Insurance_Renewal_Response_Classification.ipynb   # the whole project, one notebook
├── COLUMN_GUIDE.md                                   # meaning of every column
├── previous_version/                                 # the notebook and README before the rebuild
├── mlruns/                                           # MLflow record of every model run (created by the notebook)
└── README.md
```

## Notebook sections

| Section | Content | Assignment task |
|---|---|---|
| 1 | Dataset description, the copies, exploration (training set only) | 1 |
| 2 | Preprocessing and KMeans clustering | 2 |
| 3 | Logistic regression, decision tree, SVM; SFS/SBS per model; bagging, random forest, AdaBoost, stacking | 3 |
| 4 | Grid search for all 7 models, parameter curves, learning curves | 4 |
| 5 | Bias-variance decomposition | 5 |
| 6 | Class weights, undersampling, SMOTE-NC, cost-based threshold; confusion matrices, ROC curves, costs | 6 |
| 7 | Final test, classification reports, is accuracy reliable? | 7 |

## Requirements

Python 3 with `numpy`, `pandas`, `matplotlib`, `seaborn`, `scipy`, `scikit-learn` (1.8 or newer), `imbalanced-learn`, `mlxtend` (0.23 or newer) and `mlflow`:

```
pip install numpy pandas matplotlib seaborn scipy scikit-learn imbalanced-learn mlxtend mlflow
```

A full run takes about 10–30 minutes, depending on the number of CPU cores (the SVM feature selection is the slowest step).

## Viewing the MLflow runs

Running the notebook saves every model run in the `mlruns` folder. In a terminal in the project folder (PowerShell), then open http://127.0.0.1:5000:

```
$env:MLFLOW_ALLOW_FILE_STORE="true"
mlflow ui --backend-store-uri ./mlruns
```
