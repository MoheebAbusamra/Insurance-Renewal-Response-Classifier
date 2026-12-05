# Column Guide

This guide explains every column of `data/WA_Fn-UseC_-Marketing-Customer-Value-Analysis.csv`, in plain English, with example values. The numbers in "In the data" are for the full file (9,134 customers).

IBM did not publish an official data dictionary for this dataset. The meanings below come from the column names and their values.

## Words used in this guide

| Word | Meaning |
|---|---|
| **Policy** | The car-insurance contract between the customer and the company. |
| **Premium** | The price the customer pays for the policy, here per month. |
| **Claim** | A request by the customer for the company to pay for damage or loss. |
| **Renewal** | Extending the policy when it ends. The company sends the customer an offer to renew. |
| **Customer Lifetime Value (CLV)** | An estimate of how much money a customer brings the company over the whole relationship. |

## Target

### `Response`
- **Meaning:** did the customer respond to the renewal offer?
- **Values:** `Yes` or `No`. In the notebook: 1 = Yes, 0 = No.
- **Example:** `No`
- **In the data:** 1,308 Yes (14.3%), but these are only 218 different customers: 163 rows are exact copies and 927 are near-copies (same customer, different `State` / `Policy` / `Policy Type`). Section 1.4 keeps one row per customer, which leaves **218 Yes out of 8,044 (2.71%)**.

## Identifier (removed)

### `Customer`
- **Meaning:** a customer ID.
- **Example:** `BU79786`
- **In the data:** every value is different, so it carries no information and is removed (Section 1.4).

## Customer (6 columns)

### `State`
- **Meaning:** the US state where the customer lives.
- **Values:** Arizona, California, Nevada, Oregon, Washington.
- **Example:** `California`
- **In the data:** California is the largest group (3,150 customers).

### `Education`
- **Meaning:** the customer's highest level of education.
- **Values (in order):** High School or Below, College, Bachelor, Master, Doctor.
- **Example:** `Bachelor`
- **Note:** 5% of values are made missing on purpose in Section 1.6.

### `EmploymentStatus`
- **Meaning:** the customer's work situation.
- **Values:** Employed, Unemployed, Medical Leave, Disabled, Retired.
- **Example:** `Employed`
- **In the data:** retired customers respond far more often: 30% of them, against 2.7% overall (after removing copies, Section 1.4).

### `Gender`
- **Meaning:** the customer's gender.
- **Values:** `F` (female) or `M` (male).
- **Example:** `F`

### `Income`
- **Meaning:** the customer's yearly income, in US dollars.
- **Values:** 0 to 99,981.
- **Example:** `56274`
- **In the data:** income is 0 for exactly the unemployed customers, so 0 is a real value ("no income"), not a missing value. 6% of values are made missing on purpose in Section 1.6.

### `Marital Status`
- **Meaning:** the customer's marital status.
- **Values:** Married, Single, Divorced.
- **Example:** `Married`
- **Note:** 3% of values are made missing on purpose in Section 1.6.

### `Location Code`
- **Meaning:** the type of area where the customer lives.
- **Values:** Urban, Suburban, Rural.
- **Example:** `Suburban`

## Policy (7 columns)

### `Coverage`
- **Meaning:** how much the policy covers.
- **Values (in order):** Basic, Extended, Premium.
- **Example:** `Basic`

### `Policy Type`
- **Meaning:** who or what the policy is for.
- **Values:** Personal Auto, Corporate Auto, Special Auto.
- **Example:** `Personal Auto`

### `Policy` → replaced by `Policy Level`
- **Meaning:** the policy type plus a level, for example `Corporate L3`.
- **Values:** Corporate / Personal / Special, each with L1, L2 or L3.
- **In the notebook:** the type part repeats `Policy Type`, so we keep only the level in a new column **`Policy Level`** (`L1`, `L2`, `L3`). See Section 1.5.

### `Monthly Premium Auto`
- **Meaning:** the price of the policy per month, in US dollars.
- **Values:** 61 to 298.
- **Example:** `69`

### `Months Since Policy Inception`
- **Meaning:** how many months the customer has had the policy.
- **Values:** 0 to 99.
- **Example:** `5`

### `Number of Policies`
- **Meaning:** how many policies the customer holds with the company.
- **Values:** 1 to 9.
- **Example:** `1`

### `Effective To Date` → replaced by `Effective Day`
- **Meaning:** the date of the policy, written as text (month/day/year).
- **Values:** dates in January and February 2011.
- **Example:** `2/24/11`
- **In the notebook:** converted to **`Effective Day`**, the number of days since 1 January 2011 (0 to 58). See Section 1.5.

## Claims and complaints (3 columns)

### `Months Since Last Claim`
- **Meaning:** how many months have passed since the customer's last claim.
- **Values:** 0 to 35.
- **Example:** `32`
- **Note:** 4% of values are made missing on purpose in Section 1.6.

### `Number of Open Complaints`
- **Meaning:** how many of the customer's complaints are still open.
- **Values:** 0 to 5.
- **Example:** `0`
- **In the data:** 0 for most customers (7,252 of 9,134). 3% of values are made missing on purpose in Section 1.6.

### `Total Claim Amount`
- **Meaning:** the total amount the customer has claimed, in US dollars.
- **Values:** about 0.10 to 2,893.
- **Example:** `384.81`

## Value to the company (1 column)

### `Customer Lifetime Value`
- **Meaning:** the estimated value of the customer to the company, in US dollars.
- **Values:** about 1,898 to 83,325.
- **Example:** `2763.52`
- **In the data:** a long tail of high-value customers.

## Vehicle (2 columns)

### `Vehicle Class`
- **Meaning:** the type of car insured.
- **Values:** Four-Door Car, Two-Door Car, SUV, Sports Car, Luxury SUV, Luxury Car.
- **Example:** `Two-Door Car`

### `Vehicle Size`
- **Meaning:** the size of the car.
- **Values (in order):** Small, Medsize, Large.
- **Example:** `Medsize`
- **Note:** 2% of values are made missing on purpose in Section 1.6.

## Marketing (2 columns)

### `Renew Offer Type`
- **Meaning:** which of the four renewal offers the customer received.
- **Values:** Offer1, Offer2, Offer3, Offer4.
- **Example:** `Offer1`
- **In the data:** the strongest signal. After removing copies (Section 1.4), 4.8% of customers who received Offer2 responded, but none of the 1,024 who received Offer4 did.

### `Sales Channel`
- **Meaning:** how the offer reached the customer.
- **Values:** Agent, Branch, Call Center, Web.
- **Example:** `Agent`

## Summary of the features used in the notebook

| Type | Count | Columns |
|---|---|---|
| Numeric | 9 | Customer Lifetime Value, Income, Monthly Premium Auto, Months Since Last Claim, Months Since Policy Inception, Number of Open Complaints, Number of Policies, Total Claim Amount, Effective Day |
| Categorical | 12 | State, Coverage, Education, EmploymentStatus, Location Code, Marital Status, Policy Type, Policy Level, Renew Offer Type, Sales Channel, Vehicle Class, Vehicle Size |
| Binary | 1 | Gender |
| **Total** | **22** | |
