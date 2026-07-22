# Entity-Relationship Diagram

Reconstructed from `KYEI_s_Project.pbix`'s embedded model diagram (`DiagramLayout`, which
lists every table and its canvas position) cross-checked against the columns each report page
actually queries (`Report/Layout`). Power BI stores the live relationship graph inside its
compressed internal data model, not as plain text, so this diagram is a faithful
reconstruction rather than a raw export — table names and dimension→fact direction are
confirmed from the file; a few individual foreign-key column names on the fact-table side are
inferred from the matching source workbook (`Med_Pharmacy2025_20KC.xlsb`) rather than
confirmed byte-for-byte from the pbix.

```mermaid
erDiagram
  MED ||--o{ Operations : Medicine
  MED ||--o{ Purchasing : Medicine
  CAT ||--o{ Operations : Category
  CITIES ||--o{ Operations : Region
  CITIES ||--o{ HR : Region
  CITIES ||--o{ Expenses : Region
  CITIES ||--o{ Purchasing : Region
  SUPP ||--o{ Operations : Supplier
  SUPP ||--o{ Purchasing : Supplier
  JOB ||--o{ HR : "Job Title"
  DEPT ||--o{ HR : Department
  DEPT ||--o{ Expenses : Department
  DateTable ||--o{ Operations : Date
  DateTable ||--o{ Expenses : Date
  DateTable ||--o{ Purchasing : Date
  MED {
    string MEDICINE PK
  }
  CAT {
    string CATEGORY PK
  }
  CITIES {
    string CITIES PK
  }
  SUPP {
    string SUPPLIER PK
  }
  JOB {
    string JOB_TITLE PK
  }
  DEPT {
    string DEPARTMENT PK
  }
  DateTable {
    date Date PK
  }
  Operations {
    string Medicine FK
    string Category FK
    string Region FK
    string Supplier FK
    date Date FK
  }
  HR {
    string Job_Title FK
    string Department FK
    string Region FK
  }
  Expenses {
    string Department FK
    string Region FK
    date Date FK
  }
  Purchasing {
    string Medicine FK
    string Supplier FK
    string Region FK
    date Date FK
  }
  _measures {
    string note "disconnected DAX measure table"
  }
```

## What's confirmed vs. inferred

**Confirmed directly from the pbix:**
- The 11-table list and canvas layout, from `DiagramLayout`: `Operations`, `HR`, `Expenses`,
  `Purchasing`, `DateTable`, `_measures`, `MED`, `CITIES`, `SUPP`, `JOB`, `DEPT`, `CAT`.
- `_measures` is a standalone measure table (all DAX measures live here — `Total Revenue`,
  `MoM Revenue Growth %`, `Net Profit Margin %`, `Stockout Frequency`, etc.) and is not joined
  to any other table.
- `Expenses` directly exposes `Expense_Category` and `Expense_Type` as raw columns in report
  visuals (not just via measures) — one of the few fact-table columns visible in plain text
  in `Report/Layout`.
- Dimension tables (`MED`, `CAT`, `CITIES`, `SUPP`, `JOB`, `DEPT`) surface single business-key
  columns (`MEDICINE`, `CATEGORY`, `CITIES`, `SUPPLIER`, `JOB TITLE`, `DEPARTMENT`) in
  visuals, consistent with each being a small lookup/dimension table.
- Table layout groups `Expenses`/`HR`/`Operations`/`Purchasing` together as the four fact
  tables, with `DateTable` positioned separately below them (the layout Power BI uses for a
  marked date table joined to all four).

**Inferred, not directly confirmed:**
- The exact foreign-key column names inside `Operations`, `HR`, and `Purchasing` (e.g.
  `Operations.Medicine`, `HR.Job_Title`) — these come from the matching source workbook this
  dashboard was built from, since the pbix's compressed data model doesn't expose column
  names as searchable text.
- Whether `HR` joins to `DateTable` — no HR visuals reference a date field, and the source
  workbook's HR table has no date column, so it's left out of the diagram above.

If you have the original Power BI Desktop file, opening **Model view** will show you the
ground-truth relationships (cardinality, cross-filter direction, active/inactive) in a couple
of clicks — worth doing once to confirm this reconstruction.
