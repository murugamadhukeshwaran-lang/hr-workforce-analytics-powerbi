# HR Workforce Analytics Dashboard

I built this five-page Power BI report during my Data Analytics internship at Springer Capital. It examines **311 employee records across six departments**. The analysis asks how much a department’s size explains its share of employee departures.

The report uses the `HRDataset_v14` worksheet for this case study. Its name and fields match the synthetic HR teaching dataset designed by Dr. Rich Huebner and Dr. Carla Patalano. The figures below describe the project dataset. [HR Dataset v14 codebook](https://rstudio-pubs-static.s3.amazonaws.com/762456_43a3bdd743c24630bdd04261ef3d9801.html)

![Workforce Intelligence overview showing five KPI cards, department headcounts, employment status, gender distribution and report filters](previews/workforce-intelligence.png)

**Tools used** · Power BI Desktop · Power Query · DAX · Excel

[Dashboard walkthrough](#dashboard-walkthrough) · [Data preparation and measures](#data-preparation-and-measures) · [Validation and project files](#validation-and-project-files)

## Workforce at a glance

| KPI | Full dataset | How to read it |
| --- | ---: | --- |
| Total employees | 311 | One row per employee after deduplication on employee ID. |
| Active headcount | 207 | Employee records with the termination flag set to 0. |
| Terminated employees | 104 | Employee records with the termination flag set to 1. |
| Attrition rate | 33.4% | Share of employee records marked terminated in the selected filter context. |
| Average salary | $69,020.68 | Mean salary across all 311 records, including active and terminated employees. |

**How to interpret attrition.** The overview divides 104 terminated records by 311 total records. It covers the full dataset. An annual turnover calculation would need departures in a defined year and a workforce denominator for that same period.

## Where departures were concentrated

| Group | Employee records | Terminated records | Share of all departures | Terminated share within group |
| --- | ---: | ---: | ---: | ---: |
| Production | 209 | 83 | 79.8% | 39.7% |
| Other five departments combined | 102 | 21 | 20.2% | 20.6% |
| All departments | 311 | 104 | 100.0% | 33.4% |

Production held **67.2% of employee records** and accounted for **79.8% of departures**. Its larger workforce explains part of the count. Looking within each group, 83 of 209 Production records were marked terminated, compared with 21 of 102 elsewhere. A useful follow-up question is whether that difference persists among employees hired in similar years or working in comparable roles.

## Dashboard walkthrough

### 1. Workforce Intelligence

The opening page brings together the five headline KPIs, headcount by department, employment status, and gender distribution. In the interactive report, department, employment status, gender, and hire-year slicers set the population being examined. For example, selecting a hire year answers questions about people hired that year. A historical year-end headcount would also need to account for who had left by that date.

### 2. Workforce & Attrition

This page shows **where departures occurred and when**. The department chart counts terminated employees, while the year chart groups departures by termination date. The original page also breaks down employment status, recruitment sources, and termination reasons. The department comparison above supplies the denominator for interpreting the bars.

![Original attrition charts showing terminated employees by department and terminations by year](previews/workforce-attrition.png)

### 3. Performance

**243 employees (78.1%) received a “Fully Meets” rating.** Of the remaining employees, 37 were rated “Exceeds,” 18 were rated “Needs Improvement,” and 13 were recorded under “PIP.” Together the four categories account for all 311 records. The wider page also compares average numeric performance scores, engagement, and satisfaction across departments.

![Original performance score distribution showing the four rating categories and their counts](previews/performance.png)

### 4. Compensation

Median salary was **$62,810**, while average salary was **$69,020.68**, a difference of **$6,210.68**. The median gives a reference point for the employee in the middle of the pay distribution. The original cards round these values to **63K** and **69.02K** respectively. The public preview shows the overall salary cards.

![Original compensation cards showing average salary of 69.02K and median salary of 63K](previews/compensation.png)

### 5. Demographics

The report records **176 employees under Female (56.6%)** and **135 under Male (43.4%)**. The donut chart gives the overall mix, while the population pyramid breaks those counts down by age band. The model plots male counts as negative values to draw those bars to the left of the central axis.

![Original demographic charts showing the overall gender distribution and a population pyramid by age band](previews/demographics.png)

## Data preparation and measures

Power Query reads the Excel worksheet, promotes the first row to column headers, and assigns data types to fields such as salary, dates, and employee IDs. It then applies `Table.Distinct` to `EmpID`. The stored model contains **311 rows and 311 distinct employee IDs**, so counting rows gives employee headcount at the grain of this dataset.

The overview uses five explicit DAX measures. Three of their saved definitions show how the denominator and termination flag work together.

```dax
Total Employees =
COUNTROWS(HRDataset_v14)

Terminated Employees =
CALCULATE(
    COUNTROWS(HRDataset_v14),
    HRDataset_v14[Termd] = 1
)

Attrition Rate =
DIVIDE(
    [Terminated Employees],
    [Total Employees],
    0
)
```

`DIVIDE` returns zero for a zero denominator. The active headcount measure uses the same row-count pattern with `Termd = 0`. Average salary uses `AVERAGE(HRDataset_v14[Salary])`. The median card uses Power BI’s median aggregation on the salary field. [All eight original DAX measures and the KPI query](dax/workforce-measures.dax)

## Validation and project files

The saved model definitions, imported data, and rendered report were checked together. Active and terminated employees reconcile to 311, the department departure counts reconcile to 104, and the four performance categories reconcile to 311. The salary cards were checked against the unrounded model values to account for their compact display units.

| Repository content | How to use it |
| --- | --- |
| [Dashboard previews](previews/) | View a selected excerpt from each original report page directly on GitHub. |
| [DAX measures and verification query](dax/workforce-measures.dax) | Inspect the model expressions. With the original model open in Power BI Desktop, run the file in DAX Query View to return the five unfiltered KPIs. |
| [Methodology and validation](docs/methodology.md) | Review the data grain, KPI definitions, reconciliation checks, and publication scope. |
| [Aurora Workforce Intelligence theme](theme/aurora-workforce-intelligence.json) | Inspect the original report’s color palette and visual formatting settings. |

The public portfolio includes static dashboard excerpts and aggregate findings. The source workbook, employee-level model, and full report export are kept private.

**Author** · Muruga Madhukeshwaran · [GitHub profile](https://github.com/murugamadhukeshwaran-lang)
