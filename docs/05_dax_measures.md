# DAX Measures Reference

The complete, real measure set (59 measures, all in the `_measures` table) extracted directly
from `KYEI_s_Project.pbix` — not reconstructed from notes. Table names as they actually appear
in the model: `Operations`, `HR`, `Expenses`, `Purchasing`, `MED`, `CITIES`, `SUPP`, `DEPT`,
`JOB`, `CAT`, `DateTable`.

⚠️ **Read `07_erd.md` first** — `DateTable` has no active relationship to any fact table's
`Date` column, so every measure below that uses `DATEADD('DateTable'[Date], ...)` will not
filter correctly until that relationship is added.

## Core totals

```dax
Total Units Sold = sum(Operations[Units_Sold])

Total Revenue =
SUMX(
    Operations,
    Operations[Units_Sold] * Operations[Unit_Price]
)

Total Sales =
SUMX(
    Operations,
    [Total Units Sold] * Operations[Unit_price]
)

Total Expense = sum(Expenses[Amount_GHS])

Total Headcount = DISTINCTCOUNT(HR[Employee_ID])

Total Payroll = SUM(HR[Salary_GHS])
```
`Total Sales` and `Total Revenue` compute the same thing two different ways — harmless
duplication, but worth collapsing to one measure if you're cleaning up the model.

## Financial overview

```dax
Net Income =
VAR Rev = [Total Revenue]
VAR TotalExp = [Total Expense]
RETURN Rev - TotalExp

Profit = [Total Revenue] - [Total Expense]

Net Profit Margin % = DIVIDE([Profit], [Total Revenue], 0)

Gross Margin % = DIVIDE([Total Units Sold] - [Total Expense], [Total Units Sold], 0)

ROI = DIVIDE([Profit], [Total Expense], 0)

Opex vs Revenue % = DIVIDE([Total Expense], [Total Revenue], 0) * 100

Cost Variance = SUM(Expenses[Amount_GHS]) - AVERAGEX(ALL(Expenses), Expenses[Amount_GHS])

Cost Revenue Flag =
IF(
    [MoM Cost Growth %] > [MoM Revenue Growth %],
    "WARNING: COSTS GROWING FASTER THAN REVENUE",
    "HEALTHY"
)

Top 3 Cost Drivers =
CALCULATE(
    SUM(Expenses[Amount_GHS]),
    TOPN(3, VALUES(Expenses[Expense_Category]), SUM(Expenses[Amount_GHS]), DESC)
)
```
`Profit` and `Net Income` are also duplicates of each other.

### Time-comparison chain (Revenue / Expense / Profit / Units Sold)

The dashboard's "vs prior month" and "vs prior year" arrow indicators (↑/↓/→) are each built
from a small chain of 3 helper measures. The pattern repeats four times — for Revenue,
Expense, Profit, and Units Sold — so it's shown once in full for Revenue and just listed for
the rest.

```dax
Revenue 2 Months Ago =
CALCULATE([Total Revenue], DATEADD('DateTable'[Date], -2, MONTH))

Revenue Prev Month =
VAR _MaxDate = MAX(DateTable[Date])
VAR _PrevStart = EOMONTH(_MaxDate, -2) + 1
VAR _PrevEnd = EOMONTH(_MaxDate, -1)
RETURN
  CALCULATE([Total Revenue],
    FILTER(ALL(DateTable), DateTable[Date] >= _PrevStart && DateTable[Date] <= _PrevEnd))

Revenue vs Prior Month =
VAR _Curr = [Revenue Prev Month]
VAR _Prev = [Revenue 2 Months Ago]
VAR _Chg = DIVIDE(_Curr - _Prev, _Prev, 0) * 100
VAR _Arrow = IF(_Chg > 0, "↑ +", IF(_Chg < 0, "↓ ", "→ "))
RETURN _Arrow & FORMAT(ABS(_Chg), "#,##0.0") & "% vs prior month"
```

Same 3-step pattern for the others:
- `Revenue Previous Month` — a second, near-duplicate of `Revenue Prev Month` (same EOMONTH
  logic), left in the model from an earlier iteration.
- `Net Profit 2 Months Ago` → `Profit Prev Month` → `Net Profit vs Prior Month`
- `Expense 2 Months Ago Prior Year` (`DATEADD(...,-14,MONTH)`) → `Expense Prev Month Prior
  Year` (`DATEADD(...,-13,MONTH)`) → `Expense vs Prior Month` — note this chain is offset by
  a year (-13/-14 months) rather than -1/-2 like the others; confirm that offset is
  intentional before trusting the output.
- `Units Sold 2 Months Ago` → `Units Sold Prev Month` → `Total Units Sold vs Prior Month`

### Year-over-year comparisons

```dax
MoM Revenue Growth % =
VAR Curr = [Total Revenue]
VAR Prev = CALCULATE([Total Revenue], DATEADD(DateTable[Date],-1,MONTH))
RETURN DIVIDE(Curr - Prev, Prev, 0) * 100

YoY Revenue Growth % =
VAR Curr = [Total Revenue]
VAR Prev = CALCULATE([Total Revenue], DATEADD(DateTable[Date],-1,YEAR))
RETURN DIVIDE(Curr - Prev, Prev, 0) * 100

MoM Cost Growth % =
VAR Curr = SUM(Expenses[Amount_GHS])
VAR Prev = CALCULATE(SUM(Expenses[Amount_GHS]), DATEADD(DateTable[Date],-1,MONTH))
RETURN DIVIDE(Curr - Prev, Prev, 0) * 100

Net Income Prior Year = CALCULATE([Net Income], DATEADD('DateTable'[Date], -1, YEAR))

Net Income vs Prior Year =
VAR _Curr = [Net Income]
VAR _Prev = CALCULATE([Net Income], DATEADD('DateTable'[Date], -1, YEAR))
VAR _Chg = DIVIDE(_Curr - _Prev, _Prev, 0) * 100
VAR _Arrow = IF(_Chg > 0, "↑ +", IF(_Chg < 0, "↓ ", "→ "))
RETURN _Arrow & FORMAT(ABS(_Chg), "#,##0.0") & "% vs prior year"

MoM Revenue Growth vs Prior Year =
VAR _CurrMoM = DIVIDE([Total Revenue] - [Revenue Previous Month], [Revenue Previous Month], 0) * 100
VAR _PrevMoM =
    CALCULATE(
        DIVIDE([Total Revenue] - [Revenue Previous Month], [Revenue Previous Month], 0) * 100,
        DATEADD('DateTable'[Date], -1, YEAR)
    )
VAR _Chg = _CurrMoM - _PrevMoM
VAR _Arrow = IF(_Chg > 0, "↑ +", IF(_Chg < 0, "↓ ", "→ "))
RETURN _Arrow & FORMAT(ABS(_Chg), "#,##0.0") & "pp vs prior year"

Staff Productivity vs Prior Year =
VAR _Curr = DIVIDE([Total Revenue], [Total Headcount], 0)
VAR _Prev =
    CALCULATE(
        DIVIDE([Total Revenue], [Total Headcount], 0),
        DATEADD('DateTable'[Date], -1, YEAR)
    )
VAR _Chg = DIVIDE(_Curr - _Prev, _Prev, 0) * 100
VAR _Arrow = IF(_Chg > 0, "↑ +", IF(_Chg < 0, "↓ ", "→ "))
RETURN _Arrow & FORMAT(ABS(_Chg), "#,##0.0") & "% vs prior year"

Total Payroll vs Prior Year =
VAR _Curr = [Total Payroll]
VAR _Prev = CALCULATE([Total Payroll], DATEADD('DateTable'[Date], -1, YEAR))
VAR _Chg = DIVIDE(_Curr - _Prev, _Prev, 0) * 100
VAR _Arrow = IF(_Chg > 0, "↑ +", IF(_Chg < 0, "↓ ", "→ "))
RETURN _Arrow & FORMAT(ABS(_Chg), "#,##0.0") & "% vs prior year"
```

## Operations & Stock Management

```dax
Active SKUs = CALCULATE(DISTINCTCOUNT(Operations[Medicine]), Operations[Stock] > 0)

Stockout Frequency = CALCULATE(COUNTROWS(Operations), Operations[Stock] = 0)

Inventory Days on Hand =
DIVIDE(AVERAGE(Operations[Stock]), DIVIDE(SUM(Operations[Units_Sold]), 30, 0), 0)

Expiry Risk Rate % =
DIVIDE(
    CALCULATE(COUNTROWS(Operations), Operations[Days_To_Expiry] <= 90, Operations[Days_To_Expiry] > 0),
    COUNTROWS(Operations), 0
) * 100

Expiry Risk Rate vs Prior Year =
VAR _Curr = [Expiry Risk Rate %]
VAR _Prev = CALCULATE([Expiry Risk Rate %], DATEADD('DateTable'[Date], -1, YEAR))
VAR _Chg = DIVIDE(_Curr - _Prev, _Prev, 0) * 100
VAR _Arrow = IF(_Chg > 0, "↑ +", IF(_Chg < 0, "↓ ", "→ "))
RETURN _Arrow & FORMAT(ABS(_Chg), "#,##0.0") & "% vs prior year"

Stock Efficiency % =
DIVIDE(SUM(Operations[Units_Sold]), SUM(Operations[Units_Sold]) + SUM(Operations[Stock]), 0) * 100

Distribution Efficiency % =
DIVIDE(SUM(Operations[Units_Sold]), SUM(Operations[Stock]) + SUM(Operations[Units_Sold]), 0) * 100

Stock Efficiency by Cities =
DIVIDE(SUM(Operations[Units_Sold]), SUM(Operations[Units_Sold]) + SUM(Operations[Stock]), 0) * 100

Facilities Per Cities =
CALCULATE(DISTINCTCOUNT(Operations[Facility]), ALLEXCEPT(Operations, Operations[Cities]))
```
`Stock Efficiency %` and `Stock Efficiency by Cities` are identical formulas — the "by
Cities" version relies on the visual's own row context (e.g. a Cities column in a table/map)
rather than an explicit `ALLEXCEPT`, so it's really the same measure reused across two chart
contexts.

## Sales Performance

```dax
Revenue by Cities = CALCULATE([Total Revenue], ALLEXCEPT(Operations, Operations[Cities]))

Revenue per Facility = DIVIDE([Total Revenue], DISTINCTCOUNT(Operations[Facility]), 0)

Top Product Revenue =
CALCULATE([Total Revenue], TOPN(10, VALUES(Operations[Medicine]), [Total Revenue], DESC))

Bottom Product Revenue =
CALCULATE([Total Revenue], TOPN(10, VALUES(Operations[Medicine]), [Total Revenue], ASC))
```

## HR / Workforce

```dax
Headcount by Dept =
CALCULATE(DISTINCTCOUNT(HR[Employee_ID]), ALLEXCEPT(HR, HR[Department]))

Staff Productivity = DIVIDE([Total Revenue], DISTINCTCOUNT(HR[Employee_ID]), 0)

Payroll Cost Ratio % = DIVIDE([Total Payroll], [Total Revenue], 0) * 100

Absenteeism Rate % =
DIVIDE(CALCULATE(COUNTROWS(HR), HR[Performance_Score] = 0), COUNTROWS(HR), 0) * 100

Turnover Rate % =
DIVIDE(CALCULATE(COUNTROWS(HR), HR[Performance_Score] < 2), DISTINCTCOUNT(HR[Employee_ID]), 0) * 100
```
Both `Absenteeism Rate %` and `Turnover Rate %` are proxy measures built on
`Performance_Score` thresholds rather than dedicated absence/exit columns — reasonable
stand-ins, but worth relabeling or replacing if a real absenteeism/turnover field becomes
available.

## Purchasing

```dax
Avg Lead Time Days = AVERAGE(Purchasing[Delivery_Days])

On Time Delivery % =
DIVIDE(CALCULATE(COUNTROWS(Purchasing), Purchasing[Delivery_Days] <= 7), COUNTROWS(Purchasing), 0) * 100

Order Accuracy % =
VAR AvgDays = AVERAGE(Purchasing[Delivery_Days])
RETURN
DIVIDE(
    CALCULATE(COUNTROWS(Purchasing), Purchasing[Delivery_Days] <= AvgDays),
    COUNTROWS(Purchasing), 0
) * 100

Purchase Price Variance =
SUM(Purchasing[Total_Purchase_Cost])
- (SUM(Purchasing[Quantity_Purchased]) * AVERAGE(Purchasing[Purchase_Price_Per_Unit]))

Total Supplier Payments =
CALCULATE(SUM(Purchasing[Total_Purchase_Cost]), ALLEXCEPT(Purchasing, SUPP[SUPPLIER]))
```
`Order Accuracy %` uses "delivered no slower than the average lead time" as a stand-in for a
real accuracy flag — same caveat as the HR proxy measures above.

## Regional / distribution

```dax
Cost per Unit Distributed = DIVIDE([Total Expense], SUM(Operations[Units_Sold]), 0)
```
