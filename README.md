# Med Pharmacy 2025 — Analytics Pipeline

A pharmaceutical company dataset (Operations, HR, Purchasing, Expenses across four Ghanaian
regions) taken from raw export through cleaning, feature engineering, KPI/DAX modeling, to a
BI dashboard.

## Repo structure

```
med-pharmacy-2025-analytics/
├── README.md                          ← you are here
├── data/
│   ├── cleaned/
│   │   ├── operations.csv             500 rows
│   │   ├── hr.csv                     120 rows
│   │   ├── purchasing.csv             300 rows
│   │   └── expenses.csv               300 rows
│   └── reference/
│       ├── data_dictionary.csv
│       ├── category_department_mapping.csv
│       ├── lookup_medicine.csv
│       ├── lookup_region.csv
│       ├── lookup_supplier.csv
│       ├── lookup_job_title.csv
│       └── lookup_department.csv
├── docs/
│   ├── 01_data_dictionary.md
│   ├── 02_cleaning_log.md
│   ├── 03_median_imputation_methodology.md
│   ├── 04_kpi_catalog.md
│   ├── 05_dax_measures.md
│   ├── 06_dashboard.md
│   └── 07_erd.md
└── dashboard/
    └── KYEI_s_Project.pbix
```

## Pipeline, step by step

| Stage | What happened | Where it's documented |
|---|---|---|
| **1. Raw source** | `Med_Pharmacy2025_20KC.xlsb` — Operations, HR, Purchasing, Expenses, plus a `Lookup`/`DICTIONARY`/`Cleaning Log`/`CALC STEPS`/DAX sheets | — |
| **2. Categorical correction** | Medicine→Category and Job Title→Department had been randomly shuffled at source; rebuilt from a correct mapping key | `docs/02_cleaning_log.md`, Phase 0 |
| **3. Simple fixes** | Typos (region, supplier names), blanks (units sold, quantity purchased, employee names), sentinel values (`-5` stock) | `docs/02_cleaning_log.md`, Phase 1 |
| **4. Tiered median imputation** | 3 sentinel-marked fields (`Unit_Price = "N/A"`, `Salary_GHS = -1000`, `Amount_GHS = -500`, 34 rows total) imputed with the median of the closest matching group, cascading through up to 6 tiers of specificity | `docs/02_cleaning_log.md` Phase 2, full methodology in `docs/03_median_imputation_methodology.md` |
| **5. Type & format fixes** | Date serials → `yyyy-mm-dd`; consistent numeric formatting; 10 ambiguous Expenses rows flagged `"Unknown"` department for manual review rather than guessed | `docs/02_cleaning_log.md`, Phase 3 |
| **6. Feature engineering** | `attends_patients` / `prescribes_medicine` role-based flags added for dashboard filtering | `docs/02_cleaning_log.md`, Phase 4 |
| **7. Data dictionary & model** | Column-level definitions and dimension tables (medicine, region, supplier, job title, department) | `docs/01_data_dictionary.md` |
| **8. KPI catalog** | 24 business KPIs across Operations, HR, Expenses, Purchasing, Sales, Stock, Regional, and Financial areas | `docs/04_kpi_catalog.md` |
| **9. DAX measures** | Every KPI implemented as a DAX measure, with notes on assumptions and known column-name gaps to confirm before production use | `docs/05_dax_measures.md` |
| **10. Entity-relationship diagram** | Tables, columns, and all 12 relationships extracted directly from the `.pbix` data model (star schema, `CITIES`/`MED`/`SUPP`/`DEPT`/`CAT` as dimensions) | `docs/07_erd.md` |
| **11. Dashboard** | The 6-page Power BI dashboard itself (`KYEI_s_Project.pbix`), page-by-page breakdown, and alert thresholds | `docs/06_dashboard.md`, `dashboard/KYEI_s_Project.pbix` |

## Data quality notes carried forward

A few things worth knowing before building on top of this data:

- **10 Expenses rows still say `"Unknown"` for Department** (rows 23, 66, 69, 84, 108, 110,
  129, 165, 182, 217) — flagged for manual review rather than imputed, since there was no
  reliable way to infer the correct department.
- **Some DAX measures reference proxy logic** pending better source columns — e.g.
  `Absenteeism Rate %` currently uses `Performance_Score = 0` as a stand-in for an actual
  absence record, and `Order Accuracy %` uses on-time delivery as a stand-in for a real
  accuracy flag. Both are called out in `docs/05_dax_measures.md`.
- **`Total Supplier Payments` and `Purchase Price Variance`** reference `PUR[Total_Purchase_Cost]`
  and `PUR[Purchase_Price_Per_Unit]` — confirm these match your model's exact column names if
  you rebuild the measures from scratch, since the source DAX sheet had a couple of
  abbreviated column references.

## Getting started

```bash
# Load the cleaned tables
import pandas as pd
ops = pd.read_csv("data/cleaned/operations.csv")
hr  = pd.read_csv("data/cleaned/hr.csv")
pur = pd.read_csv("data/cleaned/purchasing.csv")
exp = pd.read_csv("data/cleaned/expenses.csv")
```

To rebuild the BI model, join each fact table to its dimension in `data/reference/` on the
matching ID column, mark a date table against every `Date` column, and load the measures from
`docs/05_dax_measures.md`.
