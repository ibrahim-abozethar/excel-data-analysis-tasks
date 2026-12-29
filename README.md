# Excel data analysis tasks

Three Excel workbooks completed for the R26_7 data analysis tasks, one folder per task. Tasks 2 and 3 also include the requirements PDF that came with the task.

## Task 1 - Orders analysis

The task asked for statistics on a set of order data (order dates, sales, quantity, discount and profit).

The workbook `Ibrahim_ashraf_task_1.xlsx` keeps the orders on the `Task_01` sheet and adds a summary block next to the data that uses SUM, AVERAGE, MIN and MAX on the sales, quantity, discount and profit columns.

## Task 2 - Excel functions

The task asked for a set of calculations, functions and formatting, answered question by question.

The workbook `Task2_sol_R26_7.xlsx` covers:

- Revenue, cost and profit columns, with cost also calculated a second time using an absolute reference
- The data converted to a table named `Sales_Data`, with a named range for every column
- Statistical functions: total and average revenue, maximum revenue, minimum quantity, count of orders, count of non-empty cells and count of blank cells
- A logical `IF` column that rates performance as High, Medium or Low from revenue
- SUMIF and SUMIFS on revenue by category and region, COUNTIF and COUNTIFS on orders, and AVERAGEIF on profit by category
- A category drop-down built with data validation
- Cell formatting: revenue as currency, discount as percentage
- Fill series for dates, months and a custom Junior to Mid to Senior list

The answers are split over four sheets by question group.

## Task 3 - Sales call report

The task asked for a formatted sales call performance report.

The workbook `Task3_Ibrahim_Ashraf_abozethar_R26_7.xlsx` covers:

- Formatting: bold and centred headers, borders on all cells, deal value as currency and the conversion and drop rates as percentages
- The dataset converted to a table named `Call_Report`
- A `Summary` sheet built with SUM, AVERAGE, MAX and MIN for totals, averages and extremes of the call data
- A pivot report on its own `Pivot_Report` sheet, with names on rows and total calls, deals closed and deal value summed
