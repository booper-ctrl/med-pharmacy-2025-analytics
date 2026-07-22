# Median Imputation Methodology

Excel has no native `MEDIANIFS` function, so the tiered-median imputation used in Phase 2 of
cleaning was built as a `MEDIAN(IF(...))` array formula with a cascading fallback across
progressively looser tiers. This doc explains the logic once in full; it applies (with the
column names swapped) to all three imputed fields — Operations `Unit_Price`, HR `Salary_GHS`,
and Expenses `Amount_GHS`.

## Overview

- **Purpose:** fill a missing/sentinel value with the median of the *most specific* comparable
  group of rows available, rather than a single global average.
- **Method:** for each tier (most criteria → fewest), build a match array of 1s/0s across all
  rows, use it to mask the value column, and take the median of whatever's left. Stop at the
  first tier that has at least one match.

## Tier definitions (Operations Unit_Price example)

| Tier | Criteria matched |
|---|---|
| Tier 1 (strictest, 6 criteria) | Medicine + Category + Supplier + Facility + Region + Month |
| Tier 2 (5 criteria) | Medicine + Supplier + Facility + Region + Month (drops Category) |
| Tier 3 (4 criteria) | Medicine + Facility + Region + Month (drops Category & Supplier) |
| Tier 4 (3 criteria) | Medicine + Facility + Month (drops Category, Supplier & Region) |
| Tier 5 (2 criteria) | Medicine + Month |
| Tier 6 (loosest, 1 criterion) | Medicine only — global median for that medicine |

All tiers exclude rows where the value being imputed is itself a sentinel/`"N/A"`, so a missing
value is never used to impute another missing value.

## Best-tier selection logic

The cascade checks tier match counts in order and stops at the first non-empty tier:

1. Check Tier 1 count. If > 0 → median of Tier 1 matches. Stop.
2. Else check Tier 2. If > 0 → median of Tier 2 matches. Stop.
3. Else check Tier 3. If > 0 → median of Tier 3 matches. Stop.
4. Else check Tier 4. If > 0 → median of Tier 4 matches. Stop.
5. Else return `"No Match"` — no rows matched at any tier (did not occur in this dataset).

## Median calculation detail

1. **Build match array** — multiply all criteria conditions together (`TRUE=1`, `FALSE=0`) to
   get one combined 1/0 flag per row.
2. **Filter values** — where the flag is `1`, keep the value; where `0`, exclude it from the
   median (Excel: return `FALSE`, which `MEDIAN` ignores).
3. **Compute median** — `MEDIAN` over only the matched values.
4. **Single match** — median equals that one value.
5. **Multiple matches** — standard statistical median (middle value, or average of the two
   middle values for an even count).

Dates are compared at month granularity (`TEXT(date, "YYYY-MM")`), since the raw data carries
day-level dates but the grouping criterion is month.

## Worked example — Operations row 5 (Paracetamol)

| Step | Result |
|---|---|
| Check Tier 1 | 0 matches — no 6-criteria match. Move to Tier 2. |
| Check Tier 2 | 0 matches. Move to Tier 3. |
| Check Tier 3 | 0 matches. Move to Tier 4. |
| Check Tier 4 | 3 matches (Medicine=Paracetamol + Facility=Hospital + Month=2024-08). |
| Compute median | Median of the 3 matching Unit_Prices = **43.66**. |

See `02_cleaning_log.md` for the full set of imputed rows and results across Operations, HR,
and Expenses.
