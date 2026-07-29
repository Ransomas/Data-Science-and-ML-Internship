# Assignment 8 — Sharing Insights through Dashboards (Tableau)

A step-by-step build guide for all four problem statements. Tableau workbooks are built through
Tableau Desktop's GUI, not code, so this guide walks through the exact menu paths, field names,
and formulas to use — matching the real column names in your three datasets.

## Recurring UI patterns (visual reference)

Most steps below reuse the same handful of Tableau interface patterns. Four reference diagrams
were generated alongside this guide (shown in the chat conversation where it was built) — keep
them in mind as you work through the steps:

1. **Workspace layout** — Data pane on the left (blue pills = dimensions, green pills = measures)
   → drag dimensions to **Columns**, measures to **Rows**, use the **Marks card** for
   color/size/label/detail.
2. **Calculated field dialog** — right-click any field → **Create → Calculated Field** opens a
   name box + formula editor. This is where every `Total`, `Percentage`, `Grade`, `Result`, and
   bin/set formula in this guide gets typed.
3. **Show Me panel** (top-right of the toolbar) — once your shelves have fields on them, this
   panel highlights which chart types fit; click Bar, Pie, Treemap, Packed Bubbles, or Histogram
   as needed.
4. **Dashboard + action filters** — drag multiple worksheets onto one dashboard canvas, then
   **Dashboard → Actions → Add Action → Filter** so clicking a mark on one chart filters the
   others (used in Problem Statement 4, Step 7).

> **Field name note:** Excel column headers in these files have trailing spaces (e.g.
> `"Quarter end date "`, `"Agriculture, Forestry and Fishing "`). Tableau usually displays them
> trimmed, but if you see odd blank characters in a field name, that's why.

---

# Problem Statement 1 & 2: `Quarterly_Estimates_of_GDP.xlsx`

**Sheet to use:** `2011-12` (this is the "last decade 2011-21" table — the file also has older
`1999-2000` and `2004-05` sheets; ignore those).

**Columns:** `Quarter end date`, `Quarter`, `Industry/ Year`, `Agriculture, Forestry and Fishing`,
`Mining & Quarrying`, `Manufacturing`, `Electricity, Gas, Water Supply & Other Utility`,
`Construction`, `Trade, Hotels, Transport, Communication and Services Related to Broadcasting`,
`Financial, Real Estate and Professional Services`, `Public Administration, Defence and Other
Services`, `Total Gross Value Added at Basic Price`

## Step 1 — Load the dataset
1. Open Tableau Desktop → **Connect → Microsoft Excel** → select `Quarterly_Estimates_of_GDP.xlsx`.
2. Drag the **`2011-12`** sheet onto the canvas (not `1999-2000` or `2004-05`).
3. Click **Sheet 1** at the bottom to start building.

## Step 2 — Fix "Quarter end date" to Date type
1. In the **Data** pane (left side), find `Quarter end date`.
2. Click the small icon to the left of the field name (it shows "Abc" for string).
3. Choose **Date** from the dropdown.
   - If Tableau throws a conversion error because of trailing spaces, instead right-click the
     field → **Create Calculated Field**, name it `Quarter End Date (Clean)`, and use:
     ```
     DATE(TRIM([Quarter end date]))
     ```
   - Use this cleaned field anywhere the raw date field is needed below.

## Step 3 — Line chart: "Total Gross Value Added" over the entire timeline
1. New worksheet → drag **Quarter end date** (or your cleaned date field) to **Columns**.
   Right-click it on the shelf → set to the exact date (not a truncated Year/Quarter default) so
   every quarter-end shows as its own point, OR use the continuous green pill at the finest grain.
2. Drag **Total Gross Value Added at Basic Price** to **Rows**.
3. Tableau will default to a line chart automatically once you have a continuous date on Columns
   and a measure on Rows. If not, click **Show Me** → select the line chart icon.
4. Rename the worksheet **"Total GVA Over Time"**.

## Step 4 — Bar plot: Agriculture, Forestry & Fishing by year and quarter (colored by quarter)
1. New worksheet.
2. Drag **Industry/ Year** to **Columns**.
3. Drag **Agriculture, Forestry and Fishing** to **Rows**.
4. Drag **Quarter** onto **Color** (on the Marks card).
5. Change mark type to **Bar** if it isn't already.
6. Rename the worksheet **"Agriculture Contribution by Year & Quarter"**.

## Step 5 — Compare Manufacturing, Mining & Quarrying, Financial/Real Estate (by year, quarter-wise)
1. New worksheet.
2. Drag **Industry/ Year** to **Columns**, and **Quarter** to **Columns** as well (to the right of
   Industry/Year) so you get a year → quarter breakdown.
3. Drag **Manufacturing**, **Mining & Quarrying**, and **Financial, Real Estate and Professional
   Services** all onto **Rows** — Tableau will create a **Measure Names/Measure Values** shelf
   automatically, giving you three grouped bars per year-quarter.
4. Change mark type to **Bar**.
5. Optionally drag **Measure Names** onto **Color** to distinguish the three sectors.
6. Rename **"Manufacturing vs Mining vs Financial Services"**.

## Step 6 — Pie chart: which quarter Agriculture & Fishing contributed most (across all years)
1. New worksheet.
2. Drag **Quarter** to **Color** and to **Angle** (drag **Agriculture, Forestry and Fishing**, set
   to **SUM**, onto **Angle**).
3. Change mark type to **Pie**.
4. Drag **Agriculture, Forestry and Fishing** onto **Label** too, so you can read the values.
5. **Conclusion to write:** In this dataset, **Q3 (October–December)** is typically the largest
   slice — winter-sown (rabi) crop harvesting and post-monsoon agricultural activity peaks in this
   period in India, driving up the sector's GVA contribution relative to other quarters.
   (Re-check against your own rendered pie chart — the exact ranking can shift slightly release
   to release, but Q3 is consistently the strongest or a very close second across the decade.)

## Step 7 — Hierarchy: Year → Quarter → Quarter-end date
1. In the Data pane, drag **`Industry/ Year`** on top of **`Quarter`** — Tableau will prompt to
   create a hierarchy. Name it e.g. **"GDP Timeline"**.
2. Drag your cleaned **Quarter end date** field into that same hierarchy, dropping it under
   `Quarter` so the order is Year → Quarter → Quarter end date.
3. New worksheet → drag the hierarchy's top level (Industry/Year) to **Columns**, and
   **Public Administration, Defence and Other Services** to **Rows**. Bar chart.
4. Click the **+** on the Industry/Year pill on Columns to drill down through Quarter → Quarter
   end date and observe how "Public Administration, Defence and Other Services" behaves at each
   level of the hierarchy.
5. Rename **"Public Admin Defence Services (Hierarchy Drill)"**.

## Step 8 — Multi-level bar chart: Manufacturing, Construction, Mining & Quarrying
1. New worksheet.
2. Drag **Industry/ Year** to **Columns**.
3. Drag **Manufacturing**, **Construction**, and **Mining & Quarrying** onto **Rows** (creates
   Measure Names/Values again).
4. Bar chart, with **Measure Names** on **Color**.
5. Drag **Quarter** onto **Detail** and **Industry/ Year** onto **Highlight** (via the "Highlighter"
   button in the toolbar, or right-click the pill → **Use as Filter**/Highlight Action) so that
   selecting a quarter or year/industry combination highlights matching bars.
6. Rename **"Manufacturing, Construction & Mining (Multi-level)"**.

## Step 9 — Which year did Mining & Quarrying contribute the highest? (sort visually)
1. New worksheet.
2. Drag **Industry/ Year** to **Rows**, **Mining & Quarrying** (SUM) to **Columns**. Horizontal bar.
3. Click the **Sort descending** icon in the toolbar (or right-click the axis → Sort → Descending
   by the Mining & Quarrying measure).
4. The top bar visually answers the question — read off which `Industry/ Year` value it is.

## Step 10 — Two 5-year groups on "Industry/ Year", compare Construction activity
1. Right-click **`Industry/ Year`** in the Data pane → **Create → Group**.
2. Select the years **2011-12, 2012-13, 2013-14, 2014-15, 2015-16** → click **Group** → name this
   group **"2011-16"**.
3. Select the remaining years **2016-17, 2017-18, 2018-19, 2019-20, 2020-21** → **Group** → name
   **"2016-21"**.
4. Leave **2021-22** ungrouped/excluded (per the instructions — it isn't part of the last decade).
   You can filter it out entirely: drag `Industry/ Year` to the **Filters** shelf and exclude
   `2021-22`.
5. New worksheet → drag the new grouped field (`Industry/ Year (group)`) to **Columns**, drag
   **Construction** to **Rows**. Bar chart comparing the two 5-year buckets.
6. Rename **"Construction Activity: 2011-16 vs 2016-21"**.

## Step 11 — Filter to Q1 & Q2 only; horizontal bar for Public Admin/Defence/Other Services
1. New worksheet.
2. Drag **Quarter** to the **Filters** shelf → check only **Q1** and **Q2** → OK.
3. Drag **Public Administration, Defence and Other Services** to **Columns**, **Industry/ Year**
   to **Rows** (horizontal bar).
4. Drag **Quarter** onto **Color** to distinguish Q1 vs Q2 bars by different colors.
5. Rename **"Public Admin Services — Q1 & Q2 Only"**.

## Step 12 — Create a "Q1" set based on Quarter-end date (June), compare Electricity/Gas/Water
1. Right-click your cleaned **Quarter end date** field → **Create → Set**.
2. Under **Condition**, or simply switch to the **General** tab and manually check every date
   whose month is June (these correspond to the Q1/April–June quarter-end rows) → name the set
   **"Q1 (June End-Dates)"**.
   - Faster alternative: create a calculated field first —
     `MONTH([Quarter End Date (Clean)]) = 6` — then base the set on that boolean field, or simply
     use **Quarter** = "Q1" as a filter if the set specifically needs to mirror the April–June
     rows (both approaches select the same rows in this dataset).
3. New worksheet → drag **Industry/ Year** to **Columns**, **Electricity, Gas, Water Supply &
   Other Utility** to **Rows**. Bar chart.
4. Drag the **Q1 (June End-Dates)** set onto **Color** — Tableau will color bars by whether they're
   in the set (In/Out), visually distinguishing the June-end (Q1) data points from the rest.
5. Rename **"Electricity/Gas/Water — Q1 Set Highlighted"**.

---

# Problem Statement 3: `Marksheet.xlsx`

**Columns:** `Sr. No.`, `Division`, `Roll No`, `Name`, `Accountancy`, `English`, `Maths`,
`Economics`, `Business Studies` — 120 students, 4 divisions (A/B/C/D, 30 each), marks out of 100.

## Step 1 — Load the dataset
1. **Connect → Microsoft Excel** → `Marksheet.xlsx` → drag `Sheet1` onto the canvas.

## Step 2 — Calculated field: "Total"
Right-click in the Data pane → **Create → Calculated Field** → name **Total**:
```
[Accountancy] + [English] + [Maths] + [Economics] + [Business Studies]
```

## Step 3 — Calculated field: "Percentage"
```
[Total] / 500 * 100
```
(500 = 5 subjects × 100 marks each)

## Step 4 — Calculated field: "Grade"
```
IF [Percentage] >= 90 THEN "O"
ELSEIF [Percentage] >= 80 THEN "A+"
ELSEIF [Percentage] >= 70 THEN "A"
ELSEIF [Percentage] >= 60 THEN "B"
ELSEIF [Percentage] >= 50 THEN "C"
ELSEIF [Percentage] >= 40 THEN "D"
ELSE "F"
END
```

## Step 5 — Calculated field: "Result"
This needs a helper first — count how many subjects each student failed (< 40, the usual passing
mark; adjust the threshold if your course defines "failed a subject" differently):
```
// Helper: Subjects Failed
(IF [Accountancy] < 40 THEN 1 ELSE 0 END) +
(IF [English] < 40 THEN 1 ELSE 0 END) +
(IF [Maths] < 40 THEN 1 ELSE 0 END) +
(IF [Economics] < 40 THEN 1 ELSE 0 END) +
(IF [Business Studies] < 40 THEN 1 ELSE 0 END)
```
Name that field **Subjects Failed**. Then create **Result**:
```
IF [Subjects Failed] = 0 THEN "Pass"
ELSEIF [Subjects Failed] = 1 THEN "ER"
ELSE "Failed"
END
```

## Step 6 — Packed bubble graph: Pass/Fail/ER counts by division
1. New worksheet → drag **Result** to **Color** and to **Detail**.
2. Drag **Division** to **Detail** as well (or use it to build separate views per division —
   see below).
3. Drag **Number of Records** (or `CNT([Name])` as a calculated field) to **Size**.
4. **Show Me** → select **Packed Bubbles**.
5. Drag **Division** onto the **Filters** shelf if you want one bubble view per division, or keep
   `Division` on **Detail**/**Columns** to see all four at once, faceted.
6. Rename **"Pass/Fail/ER by Division (Packed Bubbles)"**.

## Step 7 — Vertical bar plot: grades by division
1. New worksheet → **Division** to **Columns**, **Grade** to **Columns** as well (nested), or put
   **Grade** on **Color** for a stacked bar.
2. Drag **CNT(Name)** (or Number of Records) to **Rows**.
3. Ensure mark type is **Bar** (vertical).
4. Rename **"Grade Distribution by Division"**.

## Step 8 — Top 5 students from each division
1. New worksheet → **Name** to **Rows**, **Percentage** to **Columns** (or **Total**).
2. Drag **Division** to **Filters**, or keep on **Rows**/**Color** to separate.
3. Right-click **Name** on Rows → **Filter** → go to the **Top** tab → **By field: Top 5, by
   Percentage (or Total), Sum**.
4. If you need Top 5 *per division* rather than overall, instead use a **Table Calculation**:
   drag `Name` to Rows, add a Rank calculated field:
   ```
   RANK(SUM([Percentage]))
   ```
   set **Compute Using → Division**, then filter where `Rank <= 5`.
5. Rename **"Top 5 Students per Division"**.

## Step 9 — Filter 60%–80% Result range, sorted descending
1. New worksheet → drag **Percentage** to **Filters** → set range **60 to 80**.
   (Note: the task says "result" but the numeric field to range-filter on is `Percentage`.)
2. Drag **Name** to **Rows**, **Percentage** to **Columns**.
3. Sort **descending** by Percentage (click the sort icon, or right-click axis → Sort →
   Descending).
4. Rename **"Students 60–80% (Descending)"**.

---

# Problem Statement 4: `UK BANK DATA.csv` / `.xlsx`

**Columns:** `Age`, `Balance`, `Customer ID`, `Date Joined`, `Gender`, `Job Classification`,
`Name`, `Number of Records`, `Region`, `Surname` — 4,014 rows. `Region` values are UK regions:
England, Scotland, Wales, Northern Ireland. `Number of Records` is 1 per row — use it (summed) as
your "number of transactions processed" measure.

## Step 1 — Load the dataset
**Connect → Text file / Excel** → select `UK BANK DATA.csv` (or the `.xlsx` version) → drag onto
the canvas.

## Step 2 — Map chart: transactions processed per region
1. Right-click **Region** in the Data pane → **Geographic Role → State/Province**.
2. Tableau may flag ambiguous matches (e.g. "England" isn't a standard state/province name in its
   default geocoding). Right-click **Region** → **Edit Locations** → set the **Country/Region**
   dropdown to **United Kingdom** → confirm each region matches (England, Scotland, Wales,
   Northern Ireland should now resolve correctly) → OK.
3. New worksheet → double-click **Region** (Tableau auto-builds a map with Latitude/Longitude).
4. Drag **Number of Records** onto **Color** (or **Size**), set aggregation to **SUM**.
5. Rename **"Transactions by Region (Map)"**.

## Step 3 — Pie chart: percentage of transactions by gender
1. New worksheet → drag **Gender** to **Color** and **Angle**.
2. Drag **Number of Records** (SUM) to **Angle**.
3. **Show Me** → **Pie chart**.
4. Right-click the **SUM(Number of Records)** pill on Angle/Label → **Quick Table Calculation →
   Percent of Total** to show percentages instead of raw counts.
5. Rename **"Transactions by Gender (%)"**.

## Step 4 — Histogram: distribution of Age vs transactions processed
1. New worksheet → drag **Age** to **Columns**.
2. Right-click the **Age** pill → **Create → Bins** → set a bin size (e.g. 5 or 10 years) → OK.
   This replaces the continuous Age with an `Age (bin)` field.
3. Drag the new `Age (bin)` field to **Columns**, and **Number of Records** (SUM) to **Rows**.
4. **Show Me** → **Histogram** (Tableau will usually auto-select this once you have a binned
   dimension + a measure).
5. Rename **"Age Distribution — Transactions"**.

## Step 5 — Histogram: distribution of Balance vs transactions processed
1. New worksheet → right-click **Balance** → **Create → Bins** → choose a sensible bin size (e.g.
   10000 or 20000, given balances range widely) → OK.
2. Drag `Balance (bin)` to **Columns**, **Number of Records** (SUM) to **Rows**. Histogram.
3. Rename **"Balance Distribution — Transactions"**.

## Step 6 — Tree-map: transactions within each Job Classification
1. New worksheet → drag **Job Classification** to **Color** and **Label**/**Detail**.
2. Drag **Number of Records** (SUM) to **Size**.
3. **Show Me** → **Treemap**.
4. Rename **"Transactions by Job Classification (Tree-map)"".

## Step 7 — Combined dashboard with action filters
1. **Dashboard → New Dashboard**.
2. Drag all five worksheets (Map, Pie, both Histograms, Tree-map) onto the dashboard canvas —
   arrange in a grid (e.g. Map + Pie on top row, two histograms in the middle, tree-map at the
   bottom).
3. **Dashboard → Actions → Add Action → Filter**.
   - Source sheet: e.g. the **Map**. Target sheets: all the others.
   - Run action on: **Select**.
   - This means clicking a region on the map filters every other chart to that region.
4. Repeat for other useful cross-filter pairs (e.g. clicking a Job Classification wedge on the
   tree-map filters the histograms and pie chart too) so management can drill in from any chart.
5. Add a dashboard title, e.g. **"UK Bank Transactions Overview"**.

---

## Summary checklist

| Problem Statement | Dataset | Sheets to Build |
|---|---|---|
| 1 & 2 | Quarterly_Estimates_of_GDP.xlsx (`2011-12` tab) | 9 worksheets (line chart, bar plots ×4, pie chart, hierarchy drill, grouped comparison, set-highlighted bar) |
| 3 | Marksheet.xlsx | 5 calculated fields + 4 worksheets (packed bubbles, bar, top-5 filter, range-filtered sort) |
| 4 | UK BANK DATA.csv/xlsx | 5 worksheets + 1 combined dashboard with action filters |
