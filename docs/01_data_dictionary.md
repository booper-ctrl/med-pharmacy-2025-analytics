# Data Dictionary

Source of truth: the `DICTIONARY` sheet in the original workbook, reproduced here and
mirrored as CSV at `data/reference/data_dictionary.csv`.

## Operations (`data/cleaned/operations.csv`) — 500 rows

| Column | Description | Type |
|---|---|---|
| Ops_ID | Unique transaction identifier | Text |
| Date | Date of transaction | Date |
| Medicine | Name of medicine | Text |
| Category | Medicine category | Text |
| Region | Location of operation | Text |
| Facility | Type of facility | Text |
| Stock | Current stock level | Numeric |
| Units_Sold | Units sold per day | Numeric |
| Reorder_Level | Minimum stock threshold | Numeric |
| Unit_Price | Selling price per unit | Numeric |
| Supplier | Supplier name | Text |
| Delay_Days | Supplier delivery delay | Numeric |
| Days_To_Expiry | Days before expiry | Numeric |

## HR (`data/cleaned/hr.csv`) — 120 rows

| Column | Description | Type |
|---|---|---|
| Employee_ID | Unique employee identifier | Text |
| Employee_Name | Employee full name | Text |
| Job_Title | Employee role | Text |
| Department | Department name | Text |
| Region | Work location | Text |
| Experience_Years | Years of experience | Numeric |
| Salary_GHS | Base salary | Numeric |
| Bonus_Rate | Bonus percentage | Numeric |
| Overtime_Hours | Overtime worked | Numeric |
| Performance_Score | Performance rating | Numeric |
| Patients_Per_Day | Patients handled daily | Numeric |
| Prescriptions_Per_Day | Prescriptions processed daily | Numeric |
| Sales_Contribution_GHS | Revenue contribution | Numeric |
| Bonus_Amount | Calculated bonus | Numeric |
| Total_Pay | Total compensation | Numeric |

## Expenses (`data/cleaned/expenses.csv`) — 300 rows

| Column | Description | Type |
|---|---|---|
| EXP_ID | Unique expense identifier | Text |
| Date | Expense date | Date |
| Region | Location | Text |
| Department | Department incurring cost | Text |
| Expense_Category | Type of expense | Text |
| Expense_Type | Fixed or Variable | Text |
| Amount_GHS | Expense amount | Numeric |
| Approved_By | Approving manager | Text |

## Purchasing (`data/cleaned/purchasing.csv`) — 300 rows

| Column | Description | Type |
|---|---|---|
| PUR_ID | Unique purchase order identifier | Text |
| Date | Purchase date | Date |
| Supplier | Supplier name | Text |
| Medicine | Medicine purchased | Text |
| Quantity_Purchased | Units purchased | Numeric |
| Purchase_Price_Per_Unit | Cost per unit | Numeric |
| Delivery_Days | Delivery duration | Numeric |
| Region | Delivery location | Text |
| Total_Purchase_Cost | Total purchase cost | Numeric |

## Reference / lookup tables (`data/reference/`)

Split out of the workbook's combined `Lookup` sheet into one file per entity so each can be
loaded as its own dimension table in a BI model:

- `lookup_medicine.csv` (MED_ID → Medicine)
- `lookup_region.csv` (REG_ID → Region)
- `lookup_supplier.csv` (SUPP_ID → Supplier)
- `lookup_job_title.csv` (JOB_ID → Job Title)
- `lookup_department.csv` (DEPT_ID → Department)
- `category_department_mapping.csv` — the Medicine→Category and Job Title→Department
  correction key used in Phase 0 of cleaning (see `02_cleaning_log.md`)
