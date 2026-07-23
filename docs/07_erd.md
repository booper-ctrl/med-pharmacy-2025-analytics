# Entity Relationship Diagram

Extracted directly from the Power BI data model inside `KYEI_s_Project.pbix` (not
hand-drawn) — table list, columns, and relationships all come from the model's own metadata.

## Star schema

```mermaid
erDiagram
    Operations {
        string OPS_ID
        date Date
        string Medicine
        string Category
        string Cities
        string Facility
        int Stock
        int Units_Sold
        int Reorder_Level
        decimal Unit_Price
        string Supplier
        int Delay_Days
        int Days_To_Expiry
    }
    HR {
        string Employee_ID
        string Employee_Name
        string Job_Title
        string Department
        string Cities
        int Experience_Years
        decimal Salary_GHS
        decimal Bonus_Rate
        int Overtime_Hours
        decimal Performance_Score
        int Patients_Per_Day
        int Prescriptions_Per_Day
        decimal Sales_Contribution_GHS
        decimal Bonus_Amount
    }
    Expenses {
        date Date
        string Cities
        string Department
        string Expense_Category
        string Expense_Type
        decimal Amount_GHS
        string Approved_By
    }
    Purchasing {
        string PURC_ID
        date Date
        string Supplier
        string Medicine
        decimal Quantity_Purchased
        decimal Purchase_Price_Per_Unit
        int Delivery_Days
        string Cities
        decimal Total_Purchase_Cost
    }
    MED {
        string MED_ID
        string MEDICINE
    }
    CITIES {
        string CITI_ID
        string CITIES
    }
    SUPP {
        string SUPP_ID
        string SUPPLIER
    }
    DEPT {
        string DEPT_ID
        string DEPARTMENT
    }
    JOB {
        string JOB_ID
        string JOB_TITLE
    }
    CAT {
        string CAT_ID
        string CATEGORY
    }

    MED ||--o{ Operations : "Medicine"
    MED ||--o{ Purchasing : "Medicine"
    CAT ||--o{ Operations : "Category"
    SUPP ||--o{ Operations : "Supplier"
    SUPP ||--o{ Purchasing : "Supplier"
    CITIES ||--o{ Operations : "Cities"
    CITIES ||--o{ HR : "Cities"
    CITIES ||--o{ Expenses : "Cities"
    CITIES ||--o{ Purchasing : "Cities"
    DEPT ||--o{ HR : "Department"
    DEPT ||--o{ Expenses : "Department"
    JOB ||--o{ HR : "Job_Title"
```

## Relationship table (as defined in the model)

| From (many) | Column | To (one) | Column | Cardinality | Cross-filter | Active |
|---|---|---|---|---|---|---|
| Operations | Medicine | MED | MEDICINE | M:1 | Single | ✅ |
| Purchasing | Medicine | MED | MEDICINE | M:1 | Single | ✅ |
| Operations | Category | CAT | CATEGORY | M:1 | Single | ✅ |
| Operations | Supplier | SUPP | SUPPLIER | M:1 | Single | ✅ |
| Purchasing | Supplier | SUPP | SUPPLIER | M:1 | Single | ✅ |
| Operations | Cities | CITIES | CITIES | M:1 | Single | ✅ |
| HR | Cities | CITIES | CITIES | M:1 | Single | ✅ |
| Expenses | Cities | CITIES | CITIES | M:1 | Single | ✅ |
| Purchasing | Cities | CITIES | CITIES | M:1 | Single | ✅ |
| HR | Department | DEPT | DEPARTMENT | M:1 | Single | ✅ |
| Expenses | Department | DEPT | DEPARTMENT | M:1 | Single | ✅ |
| HR | Job_Title | JOB | JOB TITLE | M:1 | Single | ✅ |

All 12 relationships are single-direction (many-to-one), single cross-filter direction —
a standard star schema with `CITIES`, `MED`, `SUPP`, `DEPT`, and `CAT` acting as dimension
tables around the four fact tables (`Operations`, `HR`, `Expenses`, `Purchasing`).

## ⚠️ DateTable is not wired in

`DateTable` exists in the model as a calculated table:
```dax
DateTable =
ADDCOLUMNS(
    CALENDAR(DATE(2024,1,1), DATE(2025,5,14)),
    "Year", YEAR([Date]),
    "Month Number", MONTH([Date]),
    "Month Name", FORMAT([Date], "MMMM"),
    "Month Short", FORMAT([Date], "MMM"),
    "Year-Month", FORMAT([Date], "YYYY-MM"),
    "Quarter", "Q" & FORMAT([Date], "Q"),
    "Day", DAY([Date]),
    "Day Name", FORMAT([Date], "dddd"),
    "Week Number", WEEKNUM([Date])
)
```
But **no relationship connects `DateTable[Date]` to `Operations[Date]`, `Expenses[Date]`, or
`Purchasing[Date]`** in the current model. Every time-intelligence measure that references
`DATEADD('DateTable'[Date], ...)` — MoM/YoY growth, prior-month/prior-year comparisons, the
"vs prior year" arrow measures — depends on that relationship existing to filter correctly.
As it stands, those measures will either return blank or use `DateTable` as an unrelated
table with no effect on the fact tables. **This is the single most impactful fix available**:
add a one-to-many relationship from `DateTable[Date]` to each fact table's `Date` column and
mark `DateTable` as the model's official Date Table.

## Naming note: "Region" vs "Cities"

The source Google Sheet columns are named `Region` in HR, Expenses, and Purchasing (only
Operations is already `Cities` at source). The Power Query steps rename all of them to
`Cities` on load, so the model is consistent — but if you're cross-referencing the original
data dictionary or writing new Power Query steps, expect the source column to say `Region`.
