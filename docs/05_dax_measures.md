# DAX Measures Reference

All measures below are written against these table names in the Power BI/Power Pivot model:
`OPS` (Operations), `HR` (HR), `EXP` (Expenses), `PUR` (Purchasing), `REG` (Region dimension),
`DEPT` (Department dimension), `SUPP` (Supplier dimension), `Calender` (date table — spelled
as in the source model; must be marked as a Date Table for the time-intelligence measures to
work).

## ⚙️ Operations

**Active SKUs** — no. of active SKUs in stock (`OPS`)
```dax
Active SKUs =
CALCULATE(
    DISTINCTCOUNT(OPS[Medicine]),
    OPS[Stock] > 0
)
```
Distinct medicines with current stock greater than zero. Filter by Region or Facility to drill down.

**Stockouts Per Product Month** — no. of stockouts per product per month (`OPS`, `Calender`)
```dax
Stockouts Per Product Month =
CALCULATE(
    COUNTROWS(OPS),
    OPS[Stock] = 0
)
```
Counts OPS records where stock is zero. Pair with a month slicer to see frequency trends.

**Distribution Efficiency %** — units delivered ÷ units dispatched × 100 (`OPS`)
```dax
Distribution Efficiency % =
DIVIDE(
    SUM(OPS[Units_Sold]),
    SUM(OPS[Stock]) + SUM(OPS[Units_Sold]),
    0
) * 100
```
% of total available units (sold + remaining stock) actually distributed. 100% = all stock moved.

**Facilities Per Region** — no. of facilities served per region (`OPS`, `REG`)
```dax
Facilities Per Region =
CALCULATE(
    DISTINCTCOUNT(OPS[Facility]),
    ALLEXCEPT(OPS, OPS[Region])
)
```
Unique facilities per region; use in a matrix with `REG[REGION]` as rows.

## 👥 HR / Workforce

**Headcount by Dept** (`HR`, `DEPT`)
```dax
Headcount by Dept =
CALCULATE(
    DISTINCTCOUNT(HR[Employee_ID]),
    ALLEXCEPT(HR, DEPT[DEPARTMENT])
)
```

**Staff Productivity** — revenue ÷ total employees (`OPS`, `HR`)
```dax
Staff Productivity =
DIVIDE(
    SUMX(OPS, OPS[Units_Sold] * OPS[Unit_Price]),
    DISTINCTCOUNT(HR[Employee_ID]),
    0
)
```

**Absenteeism Rate %** (`HR`)
```dax
Absenteeism Rate % =
DIVIDE(
    CALCULATE(
        COUNTROWS(HR),
        HR[Performance_Score] = 0
    ),
    COUNTROWS(HR),
    0
) * 100
```
Uses `Performance_Score = 0` as a proxy for absence — swap in a dedicated absence column if one
becomes available. Alert threshold: flag if > 5% in any period.

**Payroll Cost Ratio %** (`HR`, `OPS`)
```dax
Payroll Cost Ratio % =
DIVIDE(
    SUM(HR[Total_Pay]),
    SUMX(OPS, OPS[Units_Sold] * OPS[Unit_Price]),
    0
) * 100
```
Healthy pharma benchmark is typically 15–25%.

## 💰 Expenses

**Opex vs Revenue %** (`EXP`, `OPS`)
```dax
Opex vs Revenue % =
DIVIDE(
    SUM(EXP[Amount_GHS]),
    SUMX(OPS, OPS[Units_Sold] * OPS[Unit_Price]),
    0
) * 100
```
Industry target is typically below 60%.

**Cost Variance** (`EXP`)
```dax
Cost Variance =
SUM(EXP[Amount_GHS]) - AVERAGEX(ALL(EXP), EXP[Amount_GHS])

Cost Variance % =
DIVIDE(
    [Cost Variance],
    SUM(EXP[Amount_GHS]),
    0
) * 100
```
Confirm `Approved_By` is the intended budget reference column before relying on this in production.

**Total Cost by Dept** (`EXP`, `DEPT`)
```dax
Total Cost by Dept =
CALCULATE(
    SUM(EXP[Amount_GHS]),
    ALLEXCEPT(EXP, DEPT[DEPARTMENT])
)
```

**Total Supplier Payments** (`PUR`, `SUPP`)
```dax
Total Supplier Payments =
CALCULATE(
    SUM(PUR[Total_Purchase_Cost]),
    ALLEXCEPT(PUR, SUPP[SUPPLIER])
)
```

## 🛒 Purchasing

**Avg Lead Time Days** (`PUR`)
```dax
Avg Lead Time Days = AVERAGE(PUR[Delivery_Days])
```

**Order Accuracy %** (`PUR`)
```dax
Order Accuracy % =
DIVIDE(
    CALCULATE(
        COUNTROWS(PUR),
        PUR[Delivery_Days] <= AVERAGE(PUR[Delivery_Days])
    ),
    COUNTROWS(PUR),
    0
) * 100
```
Uses on-time delivery as a proxy for accuracy pending a dedicated accuracy column.

**Purchase Price Variance** (`PUR`)
```dax
Purchase Price Variance =
SUM(PUR[Total_Purchase_Cost])
- (
    SUM(PUR[Quantity_Purchased])
    * AVERAGE(PUR[Purchase_Price_Per_Unit])
  )
```
Positive variance = paid more than expected — a procurement red flag.

**On Time Delivery %** (`PUR`)
```dax
On Time Delivery % =
DIVIDE(
    CALCULATE(
        COUNTROWS(PUR),
        PUR[Delivery_Days] <= 7
    ),
    COUNTROWS(PUR),
    0
) * 100
```
Adjust the 7-day threshold to match your actual SLA.

## 📊 Sales Performance

**Total Revenue** — the base measure everything else references (`OPS`)
```dax
Total Revenue =
SUMX(
    OPS,
    OPS[Units_Sold] * OPS[Unit_Price]
)
```

**Revenue by Region** (`OPS`, `REG`)
```dax
Revenue by Region =
CALCULATE(
    [Total Revenue],
    ALLEXCEPT(OPS, REG[REGION])
)
```

**MoM Revenue Growth %** (`OPS`, `Calender`)
```dax
MoM Revenue Growth % =
VAR CurrentMonth = [Total Revenue]
VAR PrevMonth =
    CALCULATE(
        [Total Revenue],
        DATEADD(Calender[Date], -1, MONTH)
    )
RETURN
DIVIDE(
    CurrentMonth - PrevMonth,
    PrevMonth, 0
) * 100
```

**YoY Revenue Growth %** (`OPS`, `Calender`)
```dax
YoY Revenue Growth % =
VAR CurrentYear = [Total Revenue]
VAR PrevYear =
    CALCULATE(
        [Total Revenue],
        DATEADD(Calender[Date], -1, YEAR)
    )
RETURN
DIVIDE(
    CurrentYear - PrevYear,
    PrevYear, 0
) * 100
```

**Top / Bottom Product Revenue** (`OPS`)
```dax
Top Product Revenue =
CALCULATE(
    [Total Revenue],
    TOPN(
        10,
        VALUES(OPS[Medicine]),
        [Total Revenue],
        DESC
    )
)

Bottom Product Revenue =
CALCULATE(
    [Total Revenue],
    TOPN(
        10,
        VALUES(OPS[Medicine]),
        [Total Revenue],
        ASC
    )
)
```
Bottom performers combined with Expiry Risk Rate flag slow-moving stock near expiry.

## 📦 Stock Management

**Stockout Frequency** (`OPS`, `Calender`)
```dax
Stockout Frequency =
CALCULATE(
    COUNTROWS(OPS),
    OPS[Stock] = 0
)
```

**Inventory Days on Hand** (`OPS`)
```dax
Inventory Days on Hand =
DIVIDE(
    AVERAGE(OPS[Stock]),
    DIVIDE(
        SUM(OPS[Units_Sold]),
        30,
        0
    ),
    0
)
```
Below 30 days should trigger a reorder alert.

**Expiry Risk Rate %** (`OPS`)
```dax
Expiry Risk Rate % =
DIVIDE(
    CALCULATE(
        COUNTROWS(OPS),
        OPS[Days_To_Expiry] <= 90,
        OPS[Days_To_Expiry] > 0
    ),
    COUNTROWS(OPS),
    0
) * 100
```
The `> 0` filter excludes already-expired items from the denominator.

## 🌍 Regional Performance

**Revenue per Facility** (`OPS`)
```dax
Revenue per Facility =
DIVIDE(
    [Total Revenue],
    DISTINCTCOUNT(OPS[Facility]),
    0
)
```

**Stock Efficiency %** (`OPS`)
```dax
Stock Efficiency % =
DIVIDE(
    SUM(OPS[Units_Sold]),
    SUM(OPS[Units_Sold]) + SUM(OPS[Stock]),
    0
) * 100
```

**Cost per Unit Distributed** (`EXP`, `OPS`)
```dax
Cost per Unit Distributed =
DIVIDE(
    SUM(EXP[Amount_GHS]),
    SUM(OPS[Units_Sold]),
    0
)
```
Filter by `EXP[Expense_Category]` to isolate logistics/distribution costs specifically.

## 🔑 Financial Overview

**Net Income** (`OPS`, `EXP`)
```dax
Net Income :=
VAR Rev = [Total Revenue]
VAR Total_Exp =
    CALCULATE(
        SUM(EXP[Amount_GHS]),
        FILTER(
            ALL(EXP),
            EXP[Date] >= MIN(Calender[Date]) &&
            EXP[Date] <= MAX(Calender[Date])
        )
    )
RETURN
Rev - Total_Exp
```

**MoM Cost Growth %** (`EXP`, `Calender`)
```dax
MoM Cost Growth % =
VAR CurrentCost = SUM(EXP[Amount_GHS])
VAR PrevCost =
    CALCULATE(
        SUM(EXP[Amount_GHS]),
        DATEADD(Calender[Date], -1, MONTH)
    )
RETURN
DIVIDE(
    CurrentCost - PrevCost,
    PrevCost, 0
) * 100
```

**Cost Revenue Flag** (`OPS`, `EXP`, `Calender`)
```dax
Cost Revenue Flag =
IF(
    [MoM Cost Growth %] > [MoM Revenue Growth %],
    "⚠️ COSTS GROWING FASTER",
    "✅ HEALTHY"
)
```
Drives the 🔴 profitability alert in the dashboard's flag rules.

**Top 3 Cost Drivers** (`EXP`)
```dax
Top 3 Cost Drivers =
CALCULATE(
    SUM(EXP[Amount_GHS]),
    TOPN(
        3,
        VALUES(EXP[Expense_Category]),
        SUM(EXP[Amount_GHS]),
        DESC
    )
)
```
