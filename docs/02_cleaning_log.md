# Data Cleaning Log — Pharmacy Operations 2024–2025

This is the step-by-step record of every correction made to the raw workbook before it became
the `data/cleaned/*.csv` files in this repo. It's carried over from the workbook's own
`Cleaning Log` sheet, phase by phase.

## Phase 0 — Categorical mapping corrections

The raw export had two columns that had been randomly shuffled at the source, so they were
rebuilt from a correct lookup instead of trusted as-is.

| Step | Action | Sheet | Column(s) | Rule | Rows changed |
|---|---|---|---|---|---|
| 0.1 | Medicine → Category | Operations | Category | Amoxicillin→Antibiotic, Cough Syrup→Analgesic, Ibuprofen→Analgesic, Insulin→Hormone, Paracetamol→Analgesic, Vitamin C→Supplement | 365 of 500 |
| 0.2 | Job Title → Department | HR | Department | Admin→Admin, Doctor→Clinical, Nurse→Clinical, Pharmacist→Clinical, Sales Rep→Sales, Warehouse Officer→Supply Chain | 94 of 120 |

The correction key lives at `data/reference/category_department_mapping.csv`.

## Phase 1 — Simple fixes (typos, blanks, sentinels)

| Step | Action | Sheet | Column | Rule | Rows |
|---|---|---|---|---|---|
| 1.1 | Region typo fix | Operations | Region | "Acccra" (triple-c) → "Accra" | 10 |
| 1.2 | Supplier typo fix | Purchasing | Supplier | "Supp A" → "Supplier A" | 8 |
| 1.3 | Negative stock sentinel | Operations | Stock | `-5` sentinel for missing/error data → `0` | 20 |
| 1.4 | Blank Units_Sold | Operations | Units_Sold | Blank → `0` (no sales recorded) | 18 |
| 1.5 | Blank Quantity_Purchased | Purchasing | Quantity_Purchased | Blank → `0` (no purchase recorded) | 10 |
| 1.6 | Blank Employee_Name | HR | Employee_Name | Generated placeholder from ID pattern (`EMP1005` → `Employee_5`) | 5 |

## Phase 2 — Tiered median imputation

Three columns used sentinel/placeholder values to mark missing numeric data
(`Unit_Price = "N/A"`, `Salary_GHS = -1000`, `Amount_GHS = -500`). Rather than drop those rows
or fill with a single global average, each was imputed with the **median of the closest
matching group**, falling back to looser groupings only when a stricter one had no matches.
The full worked methodology (tier definitions, formula logic, and a row-by-row walkthrough)
is in `03_median_imputation_methodology.md`.

### 2.1 Operations Unit_Price — 9 rows imputed

| Row | Medicine | Category | Region/Facility | Tier used | Matches | Imputed price (GHS) |
|---|---|---|---|---|---|---|
| 5 | Vitamin C | Supplement | Accra / Hospital | Tier 1 (6 criteria) | 1 | 29.27 |
| 87 | Cough Syrup | Analgesic | Kumasi / Clinic | Tier 3 (4 criteria) | 1 | 98.90 |
| 167 | Vitamin C | Supplement | Accra / Clinic | Tier 5 (2 criteria) | 3 | 71.43 |
| 224 | Paracetamol | Analgesic | Kumasi / Hospital | Tier 4 (3 criteria) | 3 | 43.66 |
| 339 | Amoxicillin | Antibiotic | Accra / Hospital | Tier 6 (medicine only) | 74 | 56.39 |
| 345 | Vitamin C | Supplement | Accra / Pharmacy | Tier 1 (6 criteria) | 1 | 9.25 |
| 377 | Paracetamol | Analgesic | Tamale / Pharmacy | Tier 4 (3 criteria) | 1 | 84.66 |
| 384 | Insulin | Hormone | Accra / Pharmacy | Tier 4 (3 criteria) | 2 | 14.89 |
| 449 | Cough Syrup | Analgesic | Tamale / Clinic | Tier 4 (3 criteria) | 3 | 54.63 |

### 2.2 HR Salary_GHS — 10 rows imputed (sentinel `-1000`)

| Row | Employee | Department | Region / Exp. | Tier used | Matches | Imputed salary (GHS) | Recalculated bonus / total |
|---|---|---|---|---|---|---|---|
| 17 | EMP1015 / Pharmacist | Clinical | Kumasi / 14yr | Tier 2 (Dept+Reg+Job) | 5 | 6,827.00 | 1,092.32 (16%) / 7,919.32 |
| 20 | EMP1018 / Nurse | Clinical | Kumasi / 4yr | Tier 2 | 4 | 9,492.50 | 1,803.58 (19%) / 11,296.08 |
| 24 | EMP1022 / Admin | Admin | Tamale / 10yr | Tier 1 (Dept+Reg+Job+Exp) | 1 | 3,956.00 | 870.32 (22%) / 4,826.32 |
| 26 | EMP1024 / Pharmacist | Clinical | Tamale / 4yr | Tier 1 | 3 | 5,854.00 | 819.56 (14%) / 6,673.56 |
| 55 | EMP1053 / Warehouse Officer | Supply Chain | Kumasi / 8yr | Tier 2 | 1 | 9,119.00 | 638.33 (7%) / 9,757.33 |
| 74 | EMP1072 / Sales Rep | Sales | Takoradi / 1yr | Tier 1 | 2 | 11,779.00 | 2,238.01 (19%) / 14,017.01 |
| 84 | EMP1082 / Warehouse Officer | Supply Chain | Kumasi / 10yr | Tier 2 | 1 | 9,119.00 | 820.71 (9%) / 9,939.71 |
| 94 | EMP1092 / Sales Rep | Sales | Kumasi / 9yr | Tier 1 | 1 | 7,368.00 | 442.08 (6%) / 7,810.08 |
| 99 | EMP1097 / Admin | Admin | Tamale / 2yr | Tier 2 | 5 | 8,509.00 | 1,531.62 (18%) / 10,040.62 |
| 116 | EMP1114 / Warehouse Officer | Supply Chain | Takoradi / 1yr | Tier 1 | 1 | 13,576.00 | 2,986.72 (22%) / 16,562.72 |

### 2.3 Expenses Amount_GHS — 15 rows imputed (sentinel `-500`)

| Row | Region / Department | Category | Type | Tier | Matches | Imputed amount (GHS) |
|---|---|---|---|---|---|---|
| 2 | Kumasi / Admin | Utilities | Variable | Tier 2 | 1 | 6,824.41 |
| 29 | Kumasi / Supply Chain | Salaries | Variable | Tier 3 | 3 | 4,115.47 |
| 36 | Takoradi / Admin | Maintenance | Fixed | Tier 2 | 1 | 17,391.43 |
| 37 | Accra / Sales | Utilities | Fixed | Tier 2 | 4 | 10,737.89 |
| 57 | Tamale / Admin | Utilities | Variable | Tier 2 | 2 | 6,927.92 |
| 81 | Kumasi / Supply Chain | Maintenance | Variable | Tier 2 | 3 | 14,431.96 |
| 113 | Tamale / Supply Chain | Salaries | Fixed | Tier 2 | 1 | 2,575.03 |
| 118 | Kumasi / Admin | Maintenance | Variable | Tier 2 | 1 | 11,833.70 |
| 133 | Takoradi / Supply Chain | Maintenance | Variable | Tier 1 | 1 | 5,173.09 |
| 165 | Accra / Unknown | Maintenance | Variable | Tier 2 | 1 | 14,735.03 |
| 189 | Tamale / Admin | Maintenance | Fixed | Tier 2 | 2 | 10,919.15 |
| 218 | Accra / Clinical | Salaries | Variable | Tier 1 | 1 | 5,721.95 |
| 277 | Kumasi / Sales | Utilities | Variable | Tier 2 | 2 | 16,446.08 |
| 287 | Kumasi / Clinical | Marketing | Variable | Tier 2 | 2 | 4,124.81 |
| 289 | Tamale / Admin | Utilities | Fixed | Tier 2 | 1 | 766.40 |

## Phase 3 — Data type & format fixes

| Step | Action | Sheet | Column(s) | Format applied | Rows |
|---|---|---|---|---|---|
| 3.1 | Date format | Operations | Date | `yyyy-mm-dd` (was serial number) | 500 |
| 3.2 | Date format | Expenses | Date | `yyyy-mm-dd` | 300 |
| 3.3 | Date format | Purchasing | Date | `yyyy-mm-dd` | 300 |
| 3.4 | Number formats | Operations | Stock, Units_Sold, Reorder_Level, Unit_Price, Delay_Days, Days_To_Expiry | Integers `#,##0`; prices `#,##0.00` | 500 |
| 3.5 | Number formats | HR | Salary, Bonus_Rate, Overtime, Performance, Patients/Rx per day, Sales_Contribution, Bonus_Amount, Total_Pay | Currency `#,##0.00`; rate `0.00%`; integers `#,##0`; score `0.0` | 120 |
| 3.6 | Number formats | Expenses | Amount_GHS | `#,##0.00` | 300 |
| 3.7 | Number formats | Purchasing | Quantity, Delivery_Days, Purchase_Price_Per_Unit, Total_Purchase_Cost | Integers `#,##0`; prices `#,##0.00` | 300 |
| 3.8 | Unknown department flag | Expenses | Department | 10 rows flagged `"Unknown"` for manual review (rows 23, 66, 69, 84, 108, 110, 129, 165, 182, 217) | 10 |

The `"Unknown"` department flag was **not** overwritten — those 10 Expenses rows are left as
`Unknown` in `expenses.csv` and still need a human decision, not an inferred one.

## Phase 4 — Feature engineering

Two boolean-style flags were added to Operations/HR context to make role-based dashboard
filtering possible:

| Feature | Logic | Purpose |
|---|---|---|
| `attends_patients` | 1 if Job_Title is Doctor or Nurse, else 0 | Filter valid patient-contact metrics |
| `prescribes_medicine` | 1 if Job_Title is Doctor, else 0 | Filter prescription KPIs |

**Role-based business rules encoded by these flags:**
- Only Doctors prescribe medicines.
- Nurses attend patients but do not prescribe.
- Pharmacists do not prescribe (in this dataset's context).
- Non-clinical roles carry `0` for both flags.
