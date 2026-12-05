# Insurance Renewal Response Classifier

> **Imbalanced classification on the IBM Watson auto-insurance customer dataset**

> 🚧 **Draft README.** Results and setup steps will be added as the project is built.

## Overview

This project predicts whether a car-insurance customer will **respond to a renewal offer**, using the *IBM Watson Marketing Customer Value* dataset.

When a policy comes up for renewal, the company sends the customer one of four offers through an agent, a branch, a call center or the web. Only about **1 in 37** customers responds (2.7%). Predicting who will respond helps the company spend its marketing effort where it works. The main challenge is **class imbalance**, together with a mix of numeric and categorical features.

## Dataset

| | |
|---|---|
| **Source** | IBM Watson Analytics sample data, shared on Kaggle |
| **Download** | https://www.kaggle.com/datasets/pankajjsh06/ibm-watson-marketing-customer-value-data |
| **File** | `data/WA_Fn-UseC_-Marketing-Customer-Value-Analysis.csv` |
| **Rows** | 9,134 rows; 8,044 different customers after removing copies (Section 1.4) |
| **Columns** | 24 raw: 1 ID, 1 target, 22 features after two format changes |
| **Nature** | Simulated by IBM to resemble real company data |

A plain-English description of every column, with example values, is in [`COLUMN_GUIDE.md`](COLUMN_GUIDE.md).

### Target variable: `Response`

| Value | Meaning | Count (after removing copies) | Share |
|---|---|---|---|
| `1` (Yes) | Responded to the renewal offer (**minority / positive class**) | 218 | **2.71%** |
| `0` (No) | Did not respond | 7,826 | 97.29% |

### Feature types

| Type | Count | Examples |
|---|---|---|
| Numeric | 9 | `Customer Lifetime Value`, `Income`, `Monthly Premium Auto`, `Total Claim Amount` |
| Categorical | 12 | `Renew Offer Type`, `Sales Channel`, `EmploymentStatus`, `Coverage`, `Vehicle Class` |
| Binary | 1 | `Gender` |

### Missing values

The original file has no missing values. As the assignment requires missing values, the notebook adds them **openly in one documented step** (Section 1.6): 2–6% of the values in six columns (three numeric, three categorical), chosen completely at random with a fixed seed.

## Changes made to the raw data (all shown in the notebook)

| Change | Reason |
|---|---|
| `Customer` removed | Customer ID with no predictive meaning |
| 163 rows removed | Exact copies of other rows (all of them "Yes") |
| 927 rows removed | Near-copies: the same customer written again with only `State`, `Policy` and `Policy Type` changed (all "Yes"; 218 customers written 3–6 times each). Keeping them would inflate the minority class from 2.7% to 14.3% and leak copies of the same customer into the test set and the cross-validation folds |
| `Policy` → `Policy Level` | `Policy` repeats `Policy Type`; only the level (L1–L3) is new information |
| `Effective To Date` → `Effective Day` | A text date converted to a number (days since 1 January 2011) |

## Project structure

```
Insurance-Renewal-Response-Classifier/
├── data/
│   └── WA_Fn-UseC_-Marketing-Customer-Value-Analysis.csv
├── Insurance_Renewal_Response_Classification.ipynb   # the whole project, one notebook
├── COLUMN_GUIDE.md                                   # meaning of every column
└── README.md
```

## Notebook sections

| Section | Content | Status |
|---|---|---|
| 1 | Dataset description and exploration (training set only) | ✅ |
| 2 | Preprocessing and clustering | ✅ |
| 3 | Handling class imbalance | ⏳ |
| 4 | Individual models and ensembles | ⏳ |
| 5 | Hyperparameter optimisation and learning curves | ⏳ |
| 6 | Bias / variance and final evaluation | ⏳ |

## Requirements

Python 3 with `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn` and `imbalanced-learn`.
