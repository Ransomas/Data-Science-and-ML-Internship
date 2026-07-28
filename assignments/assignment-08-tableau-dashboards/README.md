# Assignment 8 — Sharing Insights through Dashboards (Tableau)

This assignment is Tableau-based (not Python/notebooks), so the deliverable here is a detailed
build guide rather than a runnable script.

## Contents

| Problem Statement | Focus | Dataset |
|---|---|---|
| 1 & 2 | India GDP by sector — line/bar/pie charts, hierarchies, groups, sets | `data/Quarterly_Estimates_of_GDP.xlsx` (use the `2011-12` sheet) |
| 3 | Student marksheet — calculated fields (Total/%/Grade/Result), bubble & bar charts | `data/Marksheet.xlsx` |
| 4 | UK bank transactions — map, pie, histograms, tree-map, combined dashboard | `data/UK_BANK_DATA.xlsx` |

## How to use

1. Open **Tableau Desktop** (or [Tableau Public](https://public.tableau.com/), free) — this
   assignment can't be done in Jupyter/Python since it requires building actual Tableau
   worksheets and dashboards through the GUI.
2. Open **`Assignment8_Tableau_Guide.md`** — it has exact menu paths, field names (matching the
   real column headers in these files), and every calculated-field formula needed (Total,
   Percentage, Grade, Result, Age/Balance bins, the Q1 set, etc.).
3. Work through each problem statement's steps in order, saving each new chart as its own
   worksheet, and building the final dashboard in Problem 4 with action filters connecting the
   sheets.

## Note on datasets

- The GDP workbook has three sheets (`1999-2000`, `2004-05`, `2011-12`) — only `2011-12` covers
  the last decade referenced in the assignment; the other two should be ignored.
- Several Excel column headers have trailing spaces (e.g. `"Quarter end date "`). Tableau usually
  trims these automatically when you reference the field, but it's worth being aware of if a
  calculated field formula doesn't match on the first try.
