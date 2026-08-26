# Ghana Pharma Operations: From Raw Spreadsheets to a Decision-Ready BI Dashboard

*Data Analyst case study — Med Pharmacy 2025 (Ghana Operations)*

---

## Executive Summary

**The business problem.** A mid-sized pharmaceutical distributor operating across four Ghanaian
regions (Accra, Kumasi, Tamale, Takoradi) was facing declining profitability despite steady
demand. Leadership had data — Operations, HR, Expenses, and Purchasing records — but no way to
see it: no cleaned dataset, no dashboard, no visibility into where stockouts, rising costs, and
workforce inefficiencies were actually coming from.

**The solution.** I took the raw export through a full analytics pipeline: audited and cleaned
1,220 records across four tables, built a 6-dimension star schema data model, wrote 59 DAX
measures covering operations, HR, finance, purchasing, sales, and stock, and shipped a 6-page
Power BI dashboard (Homepage, General Overview, Financial Overview, HR, Sales, Stock
Management) — all version-controlled in a documented GitHub repository so the work is
reproducible, not a one-off file.

**Impact, in numbers:**
| Metric | Value |
|---|---|
| Records cleaned & validated | 1,220 (500 Operations, 120 HR, 300 Expenses, 300 Purchasing) |
| Data quality issues resolved | 60+ (2 shuffled categorical mappings affecting 459 rows, 34 sentinel-value imputations, typos, blanks, format fixes) |
| DAX measures built | 59, across 8 business areas |
| Model relationships | 12, in a clean star schema across 6 dimension tables |
| Dashboard pages shipped | 6 |
| Rows flagged (not guessed) for human review | 10 |
| Model bug found & documented | 1 critical (disconnected date table breaking every time-intelligence measure) |

**Next steps:** connect the date table to unlock 20+ blocked time-intelligence measures, replace
two HR proxy metrics with dedicated source columns, resolve the 10 flagged "Unknown" department
rows with the business, and extend the model toward the case study's forecasting and prediction
requirements (stockout prediction, demand forecasting, expiry risk, facility clustering).

---

## Methodology

**1. Data audit.** Opened the raw workbook and inventoried every sheet, including the ones
nobody usually reads: a `Cleaning Log`, a `CALC STEPS` sheet, and a `DAX measures` planning
sheet the business had already started. Rather than clean blind, I treated these as a spec.

**2. Categorical correction.** Two columns had been randomly shuffled at source — Medicine→Category
(365 of 500 Operations rows) and Job Title→Department (94 of 120 HR rows). Rebuilt both from a
verified mapping key rather than trusting the export.

**3. Systematic cleaning.** Fixed typos (region names, supplier names), replaced blank/sentinel
placeholders (`-5` stock, `-1000` salary, `-500` expense amount) — but only after imputing them
properly, not overwriting with a guess.

**4. Tiered median imputation.** For the three sentinel-marked numeric fields (34 rows total —
Operations Unit_Price, HR Salary, Expenses Amount), built a cascading match: try the strictest
comparable group first (e.g. same medicine + category + supplier + facility + region + month),
fall back to progressively looser groupings only when the stricter tier had zero matches, and
take the median of whatever matched. This avoids both the distortion of a single global average
and the data loss of dropping incomplete rows.

**5. Format & type standardization.** Converted Excel date serials to ISO dates, applied
consistent numeric formatting, and — critically — **flagged rather than guessed** the 10
Expenses rows where department couldn't be reliably inferred.

**6. Data modeling.** Reconstructed the star schema directly from the shipped Power BI file's
data model (not redrawn by hand): 4 fact tables, 6 dimension tables, 12 relationships, extracted
programmatically to guarantee the documentation matches the actual model rather than an
idealized version of it.

**7. Measure development.** Extracted and documented all 59 real DAX measures from the
production `.pbix` — spanning core totals, financial KPIs, time-comparison chains, stock and
operations metrics, sales performance, HR/workforce, and purchasing — while flagging technical
debt found along the way (duplicate measures, a disconnected date table, two metrics built on
proxy logic rather than dedicated source fields).

**8. Documentation & version control.** Packaged the full pipeline into a Git repository with a
cleaning log, ERD, KPI catalog, DAX reference, and dashboard breakdown — so any of it can be
picked up, audited, or extended by someone else without reverse-engineering the workbook.

---

## Skills

**Data cleaning & validation** — sentinel-value detection, tiered median imputation, categorical
mapping correction, referential-integrity checks across 4 related tables

**Data modeling** — star schema design, dimension/fact separation, relationship cardinality and
cross-filter direction

**Power BI / DAX** — 59 measures covering `CALCULATE`, `ALLEXCEPT`, `TOPN`, `DATEADD`,
time-intelligence patterns, and dynamic flag/alert logic

**Technical documentation** — data dictionaries, cleaning logs, ERDs, KPI catalogs written for
a non-technical business audience as well as future analysts

**Model auditing** — reading a production `.pbix` file directly (tables, relationships, measures,
Power Query steps) to verify documentation reflects what's actually built, not what was planned

**Version control** — Git/GitHub repository structure, commit history, `.gitignore` hygiene for
a data + BI project

**Tools:** Power BI, DAX, Power Query (M), Excel/Power Pivot, Python (pandas, pbixray), Git

---

## Result

- A fully cleaned, validated, and imputed dataset (1,220 records) with every correction
  traceable to a documented rule — no silent overwrites.
- A working 6-page Power BI dashboard covering the business's stated priorities: sales, stock,
  expenses, and regional performance.
- A complete, accurate data dictionary and ERD extracted directly from the production model —
  not reconstructed from memory or notes.
- 59 documented DAX measures, each mapped to the specific business KPI it supports.
- A critical model defect identified and documented before it caused a stakeholder to trust a
  wrong number: the date table's missing relationship, which silently breaks every
  MoM/YoY/prior-period comparison in the dashboard.
- Everything version-controlled and reproducible in a public GitHub repository rather than
  living only inside one `.pbix` file on one laptop.

---

## Next Steps

**Immediate fixes (highest ROI, lowest effort):**
1. Add the missing `DateTable[Date]` → fact table relationships and mark `DateTable` as the
   model's official date table — unblocks 20+ time-intelligence measures immediately.
2. Resolve the 10 "Unknown" department rows in Expenses with the finance team.
3. Replace `Absenteeism Rate %` and `Order Accuracy %` proxy logic with dedicated source columns
   once HR/Purchasing can provide them.

**Extending toward the full case study scope** (data science deliverables not yet built):
4. **Stockout prediction model** — classification (logistic regression / random forest) on
   current stock, sales velocity, reorder point, and lead time.
5. **Demand forecast** — time-series model (ARIMA / Prophet) for expected units sold per
   product, per region, per week.
6. **Expiry risk model** — regression/survival analysis on shelf life, stock levels, and sales
   rate to flag likely write-offs before they happen.
7. **Facility clustering** — segment hospitals/pharmacies/clinics by purchase volume, payment
   reliability, and order frequency to tailor account management.
8. **Unify into one business narrative** — combine the analyst deliverables (this repo) with
   the above predictive models into a single 2025 strategy presentation for leadership.
