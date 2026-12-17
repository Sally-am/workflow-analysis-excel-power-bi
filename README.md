# workflow-analysis-excel-power-bi
Practice project analyzing task processing time and errors on a sample dataset I created, in Excel and Power BI
# Workflow Analysis: Processing Time and Errors (Excel and Power BI)

A practice project where I analyze how long three tasks take and how many errors each one produces. The data is a small sample dataset that I created myself. It is not real company data.

![Dashboard](Workflow_Dashboard.png)

## The question

Which task takes the most time and causes the most errors, and where should a team look first to improve the process?

## The data

- 12 rows: three tasks (A, B and C) over four days
- Columns: Task, Processing Time (minutes), Errors, Date
- Sample data I created for practice

## What I did

1. Organized the data and calculated totals per task in Excel.
2. Loaded the same data into Power BI Desktop and cleaned it in Power Query: removed one blank row and set the correct data types.
3. Built a one-page dashboard: two summary cards (total processing time and total errors) and a column chart comparing time and errors by task.

## What the data shows

| Task | Processing time (min) | Errors |
|------|----------------------|--------|
| A | 18 | 2 |
| B | 36 | 10 |
| C | 22 | 4 |
| Total | 76 | 16 |

Task B takes about 47% of the total processing time and produces about 63% of the errors, so it is the first task I would investigate.

## Limits

This is a small sample of 12 rows, so it shows how I approach the analysis, not a conclusion about a real process. The next step would be to find out why Task B produces so many errors, for example by checking its steps and adding validation checks.

## Files

- `Workflow-Analysis_Project.xlsx`: the sample data and the Excel analysis
- `Workflow_Analysis_Dashboard.pbix`: the Power BI dashboard (opens in Power BI Desktop)
- `Workflow_Dashboard.png`: a picture of the dashboard

## Tools

Excel, Power BI Desktop, Power Query
