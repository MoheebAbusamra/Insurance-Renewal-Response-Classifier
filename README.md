# Mortgage Preapproval Prediction
 
> **Imbalanced Classification on HMDA 2023 Vermont Data**
 
> 🚧 **Draft README.** Project structure, setup steps, and results will be added as the project is built.
 
## Overview
 
This project predicts whether a mortgage application came with a **preapproval request**, using public loan-level data published under the U.S. Home Mortgage Disclosure Act (HMDA).
 
A preapproval request means the buyer asked the lender to confirm how much it would lend them before they chose a property. Only about **1 in 54** applications in this dataset made that request. The main challenge of the project is therefore **severe class imbalance**, together with mixed feature types and real missing values.
 
## Dataset
 
| | |
|---|---|
| **Source** | Consumer Financial Protection Bureau (CFPB), HMDA Data Browser |
| **Download** | https://ffiec.cfpb.gov/data-browser/ (Year: 2023, State: Vermont) |
| **Data dictionary** | https://ffiec.cfpb.gov/documentation/publications/loan-level-datasets/lar-data-fields |
| **File** | `state_VT.csv` |
| **Rows** | 18,900 mortgage applications |
| **Columns** | 99 raw, about 67 usable after cleaning |
 
### Target variable: `preapproval`
 
| Code | Meaning | Count | Share |
|---|---|---|---|
| `1` | Preapproval requested (**minority / positive class**) | 350 | **1.85%** |
| `2` | Preapproval not requested (majority class) | 18,550 | 98.15% |
 
The target will be recoded to `1` = requested and `0` = not requested.
 
### Feature types (after cleaning)
 
| Type | Count | Examples |
|---|---|---|
| Numeric | 19 | `loan_amount`, `interest_rate`, `loan_to_value_ratio`, `property_value`, `income`, `loan_term`, `tract_population` |
| Categorical | ~41 | `loan_type`, `loan_purpose`, `derived_dwelling_category`, `debt_to_income_ratio`, `applicant_age`, `derived_race`, `county_code` |
| Binary | 7 | `lien_status`, `conforming_loan_limit`, `construction_method`, `applicant_age_above_62` |
 
Many categorical columns are stored as **integer codes**, such as `loan_type` 1–4. Their meanings are in the data dictionary, and they must be treated as categories, not numbers.
 
### Missing values
 
The data contains real missing values, recorded in several ways:
 
- `NA`: not applicable or not reported
- `Exempt`: the lender is exempt from reporting that field
- `1111`: the exemption code used inside coded fields
At least 21 columns have missing values. For example, `interest_rate` is about 36% missing and `rate_spread` about 48%. Pricing fields are mostly filled only for loans that were actually originated.
 
## Columns excluded
 
| Column(s) | Reason |
|---|---|
| `action_taken` | **Target leakage**: codes 7 and 8 occur only for preapproval requests |
| `denial_reason-1` … `denial_reason-4` | Outcome information recorded after the decision |
| `activity_year`, `state_code` | Constant (2023, VT) |
| `lei` | Lender identifier with no predictive meaning |
| `lender_credits`, `discount_points` | More than 85% missing |
| Repeated race, ethnicity and co-applicant detail columns | Redundant with the `derived_*` summary columns |
 
## Planned workflow
 
1. **Data cleaning**: recode missing-value markers to `NaN`, fix data types, recode the target
2. **Exploratory data analysis**: class distribution, missingness patterns, feature distributions, correlations
3. **Preprocessing**: imputation, encoding categorical features, scaling numeric features
4. **Feature selection**: reduce the feature set while keeping a mix of types
5. **Handling class imbalance**: for example class weights, undersampling, and SMOTE / SMOTE-NC
6. **Modelling**: baseline and stronger classifiers
7. **Evaluation**: metrics suited to imbalance, such as PR-AUC, recall, precision, F1 and ROC-AUC. Accuracy is misleading here, because predicting "no" for every row already scores 98%.
Train and test splits will be **stratified** to keep the 1.85% positive rate in both sets.
 
## Project structure
 
> _To be added._
 
## Setup and usage
 
> _To be added._
 
## Results
 
> _To be added._
 
## Team
 
> _To be added._
 
## Acknowledgements
 
Data: Home Mortgage Disclosure Act (HMDA) loan-level data, published by the Consumer Financial Protection Bureau and the Federal Financial Institutions Examination Council (FFIEC).
 
