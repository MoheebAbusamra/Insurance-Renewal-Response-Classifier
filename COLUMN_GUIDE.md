# Column Guide

This guide explains every column used in the project: what it means, what its values look like, a real-life example, and what the training data shows about it.

**How to read it**

- Each row of the dataset is **one home-purchase record** that a Vermont lender reported in 2023.
- The target is **`preapproval`**: 1 = the buyer requested a preapproval, 0 = they did not.
- "In the training data" uses the **training set only** (4,474 records, 280 of them "requested"). Across all of these records, **6.3%** are "requested". A value with a much higher or lower rate than 6.3% helps the model.
- "Missing" values are explained in the notebook (Section 1.5 and 1.9.3).

Source: [Public HMDA – LAR Data Fields](https://ffiec.cfpb.gov/documentation/publications/loan-level-datasets/lar-data-fields) (CFPB). Columns removed from the original file, and why, are listed in Section 1.6 of the notebook.

---

## Quick glossary

| Term | Meaning |
|---|---|
| **Preapproval** | A lender's letter, given before the buyer chooses a house, saying how much it would lend. |
| **Down payment** | The part of the price the buyer pays from their own money. A \$400,000 home with a \$320,000 loan has an \$80,000 (20%) down payment. |
| **Lien** | The lender's legal claim on the house if the loan is not repaid. |
| **FHA / VA / USDA** | Government programmes that guarantee loans: FHA for buyers with small down payments, VA for military veterans, USDA for rural areas. |
| **Census tract** | A small neighbourhood defined by the US Census Bureau, usually about 1,200–8,000 people. |
| **Metropolitan area (MSA)** | A city and its surrounding towns. In Vermont the only one is the **Burlington** area. |

---

## Target

### `preapproval`
- **Meaning:** whether the record involved a request for a preapproval.
- **Values:** 1 = requested, 0 = not requested (the raw file uses 1 and 2; 2 was changed to 0).
- **Example:** a couple asks their bank "how much can we borrow?" before house-hunting → 1.
- **In the training data:** 280 requested (6.3%), 4,194 not requested.

---

## The loan (11 columns)

### `loan_amount` (numeric)
- **Meaning:** the amount of money borrowed or applied for, in dollars.
- **Values:** from \$5,000 to \$6,805,000; middle value \$275,000.
- **Example:** 275000 = a \$275,000 loan.
- **In the training data:** middle value \$255,000 for "requested" vs \$275,000 for "not requested". Requesters borrow slightly less.

### `loan_type` (categorical)
- **Meaning:** who guarantees the loan.
- **Values:** `Conventional` (no government guarantee), `FHA`, `VA`, `USDA/RHS/FSA`.
- **Example:** a first-time buyer with a 3.5% down payment often uses an `FHA` loan.
- **In the training data:** FHA 9.7%, Conventional 6.2%, VA 3.9%, USDA 0% (only 28 records).

### `lien_status` (binary)
- **Meaning:** whether this loan is the first claim on the house or a second one.
- **Values:** 1 = first lien (the main mortgage), 0 = subordinate lien (a second, smaller loan on the same house).
- **Example:** a buyer takes a main mortgage (1) plus a small second loan to cover part of the down payment (0).
- **In the training data:** 6.4% for first liens; 0% for the 122 second liens.

### `loan_term` (numeric)
- **Meaning:** how many months the borrower has to repay the loan.
- **Values:** usually 360 (30 years); also 180 (15 years), 240 (20 years), 120 (10 years).
- **Example:** 360 = a 30-year mortgage.
- **In the training data:** 84% of loans are 360 months. The middle value is 360 for both classes.

### `intro_rate_period` (numeric)
- **Meaning:** for loans whose interest rate can change, the number of months before the first change. **Empty = a fixed-rate loan** (the rate never changes).
- **Values:** mostly 60 (5 years), 84 (7 years), 120 (10 years); 87.5% empty.
- **Example:** 60 = the rate is fixed for 5 years, then it can change.
- **In the training data:** 6.9% "requested" when empty (fixed rate) vs 2.0% when filled.

### `interest_only_payment` (binary)
- **Meaning:** whether the borrower can, for a period, pay only the interest and none of the loan itself.
- **Values:** 1 = yes, 0 = no. Empty for "Exempt" lenders.
- **In the training data:** 0.7% for interest-only loans (134 records), 4.5% for the others, 41.6% when empty.

### `balloon_payment` (binary)
- **Meaning:** whether the loan ends with one large final payment (a "balloon").
- **Values:** 1 = yes, 0 = no. Empty for "Exempt" lenders.
- **In the training data:** 0.9% for balloon loans (110 records), 4.5% for the others.

### `other_nonamortizing_features` (binary)
- **Meaning:** whether the loan has any other term that lets payments not fully repay the loan over time.
- **Values:** 1 = yes, 0 = no. Empty for "Exempt" lenders.
- **In the training data:** only **1** record has the value 1, so this column carries almost no information. Feature selection will decide.

### `business_or_commercial_purpose` (binary)
- **Meaning:** whether the loan is mainly for a business (for example, buying a house to rent out as a business).
- **Values:** 1 = yes, 0 = no. Empty for "Exempt" lenders.
- **In the training data:** 1.5% for business loans, 4.6% for the others.

### `conforming_loan_limit` (binary)
- **Meaning:** whether the loan amount is within the national "conforming" limit. Loans above it ("jumbo" loans) follow different rules.
- **Values:** 1 = within the limit, 0 = above it. (For a one-unit home in 2023 the standard limit was \$726,200.)
- **In the training data:** 6.4% within the limit, 3.6% above it.

### `loan_to_value_ratio` (numeric)
- **Meaning:** the loan as a percentage of the property's value. 100 minus this number is roughly the down payment.
- **Values:** from 3.5 to 120; common values 80 (20% down) and 95 (5% down).
- **Example:** 90 = the loan covers 90% of the price and the buyer pays 10%.
- **In the training data:** middle value **90** for "requested" vs **80** for "not requested". Requesters make smaller down payments.

---

## The property (6 columns)

### `property_value` (numeric)
- **Meaning:** the value of the home, in dollars (rounded to the middle of a \$10,000 band).
- **Values:** from \$5,000 to \$8,505,000; middle value \$355,000.
- **Example:** 355000 = a home worth about \$355,000.
- **In the training data:** middle value \$325,000 for "requested" vs \$355,000 for "not requested".

### `construction_method` (binary)
- **Meaning:** how the home was built.
- **Values:** 1 = site-built (built on its land), 0 = manufactured home (built in a factory and moved to the land).
- **In the training data:** 8.3% for manufactured homes, 6.1% for site-built homes.

### `total_units` (numeric)
- **Meaning:** how many separate homes the property contains.
- **Values:** 1, 2, 3 or 4 (properties with 5 or more were removed in Section 1.4).
- **Example:** 2 = a two-family house (for example, the owner lives in one half and rents the other).
- **In the training data:** 94% are 1 unit. Rates: 1 unit 6.5%, 2 units 1.3%, 3 units 1.6%, 4 units 11.4% (35 records).

### `occupancy_type` (categorical)
- **Meaning:** how the buyer will use the home.
- **Values:** `Principal residence` (they will live there), `Second residence` (a holiday home), `Investment property` (to rent out).
- **In the training data:** principal residence 7.0%, second residence 3.6%, investment 3.0%.

### `manufactured_home_secured_property_type` (categorical)
- **Meaning:** for manufactured homes only, whether the loan is backed by the home and the land, or by the home alone.
- **Values:** `Home and land`, `Home only (not land)`, `Not applicable` (the home is not manufactured).
- **In the training data:** 4,044 records are `Not applicable` (4.5%); 41.6% when empty.

### `manufactured_home_land_property_interest` (categorical)
- **Meaning:** for manufactured homes only, how the buyer holds the land the home stands on.
- **Values:** `Direct ownership` (they own it), `Indirect ownership`, `Paid leasehold` / `Unpaid leasehold` (they rent the land), `Not applicable`.
- **In the training data:** mostly `Not applicable`; `Indirect ownership` (4 records) and `Unpaid leasehold` (2) are very rare.

---

## The applicant (9 columns)

### `income` (numeric)
- **Meaning:** the applicant's yearly income before tax, in **thousands** of dollars.
- **Values:** middle value 118; 9 records have 0 or less (not possible; treated as missing in Section 2).
- **Example:** 120 = \$120,000 a year.
- **In the training data:** middle value **\$97,500** for "requested" vs **\$120,000** for "not requested".

### `debt_to_income_ratio` (categorical)
- **Meaning:** the applicant's monthly debt payments as a percentage of monthly income. Lenders use it to judge whether a loan is affordable.
- **Values:** bands `<20%`, `20%-<30%`, `30%-<36%`, then single values `36` … `49`, then `50%-60%` and `>60%`.
- **Example:** `44` = 44% of the monthly income goes to debts.
- **In the training data:** mostly between 2% and 9%; 18.8% for `>60%` (16 records); 28.8% when empty.

### `applicant_age` (categorical)
- **Meaning:** the main applicant's age group.
- **Values:** `<25`, `25-34`, `35-44`, `45-54`, `55-64`, `65-74`, `>74`.
- **In the training data:** about 7% for buyers under 45, 4.2% for 65–74, 0% above 74 (50 records).

### `applicant_age_above_62` (binary)
- **Meaning:** whether the main applicant is 62 or older.
- **Values:** 1 = yes, 0 = no.
- **In the training data:** 5.3% for 62+, 6.5% for younger applicants. It overlaps with `applicant_age`; feature selection will check whether both are needed.

### `co-applicant_age` (categorical)
- **Meaning:** the age group of a second person applying together with the main applicant (for example, a spouse).
- **Values:** the same age groups, or `No co-applicant`.
- **In the training data:** 7.3% when there is no co-applicant; lower for most co-applicant age groups.

### `co-applicant_age_above_62` (categorical)
- **Meaning:** whether the co-applicant is 62 or older.
- **Values:** `Yes`, `No`, `No co-applicant`.
- **In the training data:** Yes 4.5%, No 5.5%, No co-applicant 7.3%.

### `derived_ethnicity` (categorical)
- **Meaning:** HMDA's single summary of the applicant's (and co-applicant's) ethnicity.
- **Values:** `Not Hispanic or Latino`, `Hispanic or Latino`, `Joint` (the two applicants differ), `Ethnicity Not Available`, `Free Form Text Only`.
- **In the training data:** Hispanic or Latino 10.0% (70 records), Not Hispanic or Latino 6.5%.

### `derived_race` (categorical)
- **Meaning:** HMDA's single summary of the applicant's (and co-applicant's) race.
- **Values:** `White`, `Asian`, `Black or African American`, `American Indian or Alaska Native`, `Native Hawaiian or Other Pacific Islander`, `2 or more minority races`, `Joint`, `Race Not Available`, `Free Form Text Only`.
- **In the training data:** Black 42.1% (38 records), Asian 26.3% (95), American Indian 15.4% (13), White 5.8%. The small groups make these rates uncertain. Race is a sensitive attribute.

### `derived_sex` (categorical)
- **Meaning:** HMDA's single summary of the applicants' sex.
- **Values:** `Male`, `Female`, `Joint` (a man and a woman applying together), `Sex Not Available`.
- **In the training data:** Female 8.1%, Male 6.8%, Joint 5.6%, Not available 4.8%.

---

## How the application was made (2 columns)

### `submission_of_application` (binary)
- **Meaning:** whether the buyer applied directly to the lender, or through someone else such as a mortgage broker.
- **Values:** 1 = directly, 0 = through someone else. Empty for "Exempt" lenders.
- **In the training data:** directly 5.0%, through someone else 1.8%, empty 41.6%.

### `initially_payable_to_institution` (categorical)
- **Meaning:** whether the loan is (or would be) owed first to this lender, or to another company.
- **Values:** `Payable to this lender`, `Not payable to this lender`, `Not applicable`.
- **In the training data:** `Not applicable` 90.6% (32 records), the strongest single value. These are mostly requests that stopped at the preapproval stage, where no loan exists yet.

---

## Location (9 columns)

### `county_code` (categorical)
- **Meaning:** the Vermont county of the property (the file's code was changed to the county name).
- **Values:** 14 counties, e.g. `Chittenden` (the largest, around Burlington), `Windsor`, `Franklin`, `Washington`, `Rutland`.
- **In the training data:** between 1.5% (Lamoille) and 6.9% (Grand Isle) when known; **83.9%** when empty (requests that stopped before a house was chosen).

### `derived_msa-md` (binary)
- **Meaning:** whether the property is in a metropolitan (city) area.
- **Values:** 1 = Burlington area, 0 = outside any city area.
- **In the training data:** outside 7.1%, Burlington 4.8%.

### `tract_population` (numeric)
- **Meaning:** how many people live in the property's census tract (neighbourhood).
- **Values:** 1,005 to 8,002; middle value 3,778.
- **In the training data:** very similar for both classes (middle 4,060 vs 3,778).

### `tract_minority_population_percent` (numeric)
- **Meaning:** the percentage of the neighbourhood's people who belong to a minority group.
- **Values:** 4.9 to 34.3; middle value 8.9 (Vermont is mostly white).
- **In the training data:** almost the same for both classes (9.0 vs 8.9).

### `ffiec_msa_md_median_family_income` (numeric)
- **Meaning:** the middle family income of the wider area.
- **Values:** only two: \$94,700 (outside the Burlington area) and \$115,700 (Burlington area).
- **In the training data:** it matches `derived_msa-md` exactly, so it repeats the same information. One of the two will be removed in Section 2.

### `tract_to_msa_income_percentage` (numeric)
- **Meaning:** the neighbourhood's middle family income as a percentage of the wider area's. Above 100 = richer than the area, below 100 = poorer.
- **Values:** middle value 99; 54 records are 0 (not possible; treated as missing in Section 2).
- **Example:** 120 = families in this neighbourhood earn 20% more than in the wider area.
- **In the training data:** middle 95.5 for "requested" vs 99.0 for "not requested".

### `tract_owner_occupied_units` (numeric)
- **Meaning:** how many homes in the neighbourhood are lived in by their owners (not rented).
- **Values:** 118 to 2,401; middle value 1,137.
- **In the training data:** middle 1,212 for "requested" vs 1,125 for "not requested".

### `tract_one_to_four_family_homes` (numeric)
- **Meaning:** how many buildings in the neighbourhood are houses for 1–4 families.
- **Values:** 253 to 3,590; middle value 1,780.
- **In the training data:** similar for both classes (1,816 vs 1,759).

### `tract_median_age_of_housing_units` (numeric)
- **Meaning:** the middle age, in years, of the homes in the neighbourhood.
- **Values:** middle value 43 years; 327 records are 0 (not possible; treated as missing in Section 2).
- **In the training data:** almost the same for both classes (42 vs 43).
