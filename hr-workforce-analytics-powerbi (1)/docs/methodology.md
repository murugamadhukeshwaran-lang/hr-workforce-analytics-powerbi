# Methodology and validation

## Data preparation

The original Power Query partition for `HRDataset_v14` opens an Excel workbook, selects the source sheet, promotes the first row to headers, assigns field types and applies `Table.Distinct` on `EmpID`. The stored table contains 311 rows and 311 distinct employee IDs. This makes one row per employee the verified grain of this snapshot. The model also stores personal fields such as employee name, manager name and salary. The public material contains aggregate results only.

## KPI definitions

The [DAX file](../dax/workforce-measures.dax) contains the expression bodies from all eight measures in the original semantic model. The five expressions used in the overview are summarized below.

| Model measure | Calculation | Full-dataset check |
| --- | --- | ---: |
| Total Employees | Counts rows of the employee table after Power Query deduplication. | 311 |
| Active Headcount | Counts rows with the termination flag `Termd = 0`. | 207 |
| Terminated Employees | Counts rows with `Termd = 1`. | 104 |
| Attrition Rate | Divides terminated employees by total employees. The measure returns zero for a zero denominator. | 104 ÷ 311 = 33.44%, displayed as 33.4% |
| Average Salary | Averages the Salary field across the current filter context. The unfiltered value includes active and terminated employees. | $69,020.68 |

The three other explicit measures are `Male Count`, `Female Count`, and `Count of PerformanceScore average per Department`. The male count is negative so that bars extend to the left in the population pyramid. The performance helper averages **counts of nonblank rating labels** across departments. The Performance page’s average score card separately averages the numeric `PerfScoreID`. The Compensation page’s median salary card uses a visual aggregation on `Salary`.

## Cross-checks

1. **Semantic model.** The saved Power Query definition and DAX expressions were read directly from the PBIX. The headcount, termination flags, departments and salary aggregates were checked against the imported model data. The 207 active and 104 terminated employee records sum to 311.
2. **Report definitions.** The five page names, card bindings, slicers and chart fields were checked against the saved report definitions. The executive overview uses the five explicit measures above. The “Headcount Trend by Hire Year” visual groups employee records by hire date, so its year axis describes hiring cohorts. A historical month-end workforce balance would also need to account for departures.
3. **Rendered output.** The overview PDF shows 311 total employees, 207 active, 104 terminated, 33.4% attrition, and 69.02K average salary. The salary cards use compact display units. The saved data yields $69,020.68 for the mean and $62,810 for the median displayed as 63K. Dollar notation follows the project handover.
4. **Department comparison.** Production had 83 terminations among 209 employees. The remaining departments together had 21 terminations among 102 employees. The within-group shares are 39.7% and 20.6%. The performance distribution in the export also reconciles to the same 311 employees (243 + 37 + 18 + 13).

## Reproducing the overview

With access to the original PBIX, open DAX Query View and run the supplied query. Its `DEFINE` block uses the saved expression bodies as query-scoped measures. The final `EVALUATE ROW` returns one row of five KPIs. The query applies no report slicers. To compare with the report, clear the overview slicers and account for the cards’ display units and rounding.

## Publication scope

The portfolio uses five raster excerpts from the original PDF. The overview shows headcount and overall composition. The other excerpts show department and year totals, the overall rating distribution, company-wide mean and median pay, and broad demographic groupings. The underlying PBIX, original PDF, source workbook, local source path and employee-level data are excluded. Salary extrema, pay by position or small department, and manager views are also excluded. The theme file contains formatting settings.
