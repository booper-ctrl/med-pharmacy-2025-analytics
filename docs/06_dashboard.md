# Dashboard

Built in Power BI as `KYEI_s_Project.pbix` (Pharmatrust Limited branding). Confirmed directly
from the file's report layout — 6 pages:

| Page | Built from | Key visuals |
|---|---|---|
| Homepage | — | Navigation / branding landing page (Pharmatrust logo, building photo, section nav buttons) |
| General Overview | `_measures`, `MED`, `CAT`, `CITIES` | Active SKUs, stockout frequency, stock efficiency %, expiry risk rate |
| Financial Overview | `_measures`, `DateTable` | Net profit margin %, ROI, revenue/expense/profit vs. prior month, top product revenue |
| HR | `_measures`, `CITIES`, `DEPT` | Total headcount, total payroll, staff productivity, headcount/payroll by region & department |
| Sales Overview | `_measures`, `MED`, `DateTable` | Total revenue, MoM revenue growth %, units sold 2 months ago, revenue trend |
| Stock Management | `_measures`, `CAT`, `CITIES` | Stockout frequency, inventory days on hand, expiry risk rate vs. prior year |

The KPI catalog (`04_kpi_catalog.md`) and DAX measures (`05_dax_measures.md`) in this repo
document the fuller measure set the underlying data model supports; the 6 pages above are
what's actually built and shipped in the `.pbix`. See `07_erd.md` for how the tables behind
these pages relate to each other.

## Model relationships

- `OPS[Medicine]` → `lookup_medicine.csv` (MED_ID)
- `OPS[Region]`, `PUR[Region]`, `EXP[Region]` → `lookup_region.csv` (REG_ID)
- `OPS[Supplier]`, `PUR[Supplier]` → `lookup_supplier.csv` (SUPP_ID)
- `HR[Job_Title]` → `lookup_job_title.csv` (JOB_ID)
- `HR[Department]`, `EXP[Department]` → `lookup_department.csv` (DEPT_ID)
- All date columns (`OPS[Date]`, `PUR[Date]`, `EXP[Date]`) → a marked `Calender` date table,
  required for the `DATEADD`-based MoM/YoY measures to resolve correctly.

## Alert / flag rules surfaced on the dashboard

- 🔴 **Profitability alert** — `Cost Revenue Flag` fires when cost growth outpaces revenue growth.
- 🟠 **Workforce risk alert** — Absenteeism Rate % > 5%.
- 🟡 **Supply chain alert** — Stockout Frequency trending upward month over month.

## Files in this repo

```
dashboard/
└── KYEI_s_Project.pbix     the Power BI file itself
```

Dashboard screenshots aren't included yet — export one PNG per page from Power BI
(File → Export → Export to PDF, or screenshot each page) and drop them in
`dashboard/screenshots/` if you want them versioned alongside the data.
