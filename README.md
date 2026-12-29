# Excel data analysis tasks

Nine Excel tasks from the R26_7 data analysis course, one folder per task. Each folder holds the finished workbook, the task's source data and, where the task came with one, the requirements PDF. Tasks 8 and 9 are Power Query tasks: task 8 includes screenshots of the query steps and of the final table, and task 9 includes the three quarterly files its final table was built from and `Sales_Folder_Large.zip`, the folder of sales workbooks the task appended.

The workbooks are the files as submitted. Nothing inside them has been edited.

```
task1-orders-analysis/Ibrahim_ashraf_task_1.xlsx
task2-excel-functions/Task2_sol_R26_7.xlsx
task2-excel-functions/Task_02 Excel.xlsx
task2-excel-functions/Task_2_Requirements.pdf
task3-sales-call-report/Task3_Ibrahim_Ashraf_abozethar_R26_7.xlsx
task3-sales-call-report/DataSet.xlsx
task3-sales-call-report/Task_3_Requirements.pdf
task4-dataset-preparation/Task4_solution.xlsx
task4-dataset-preparation/Task_4 Dataset.xlsx
task4-dataset-preparation/Task_4_Requirements.pdf
task5-pivot-analysis/Task5_solution.xlsx
task5-pivot-analysis/social_media_viral_content_datasett.xlsx
task5-pivot-analysis/Task_5_Requirements.pdf
task6-data-cleaning/Task6_solution.xlsx
task6-data-cleaning/Data_Cleaning_Challenge.xlsx
task6-data-cleaning/Task_6_Requirements.pdf
task7-lookup-functions/Task7_solution.xlsx
task7-lookup-functions/Task_7.xlsx
task7-lookup-functions/Task_7_Requirements.pdf
task8-power-query-cleaning/Task8_solution.xlsx
task8-power-query-cleaning/Task_8.xlsx
task8-power-query-cleaning/Task_8_Requirements.pdf
task8-power-query-cleaning/power-query-steps.png
task8-power-query-cleaning/final-table.png
task9-power-query-transform/Task9_solution.xlsx
task9-power-query-transform/Sales_Folder_Large.zip
task9-power-query-transform/Task_9_Requirements.pdf
task9-power-query-transform/Sales_Q1.xlsx
task9-power-query-transform/Sales_Q2.csv
task9-power-query-transform/Sales_Q3.xlsx
```

## Task 1 - Orders analysis

Folder `task1-orders-analysis`, workbook `Ibrahim_ashraf_task_1.xlsx`. No requirements PDF came with this task.

The task asked for statistics on a set of order data. The workbook keeps the orders on the `Task_01` sheet (Row ID, Order ID, Order Date, Ship Date, Sales, Quantity, Discount, Profit) and puts a summary block beside the data with SUM, AVERAGE, MIN and MAX for sales, quantity, discount and profit.

## Task 2 - Excel functions

Folder `task2-excel-functions`, workbook `Task2_sol_R26_7.xlsx`, with the source data in `Task_02 Excel.xlsx`.

The task was a set of eight question groups: revenue, cost and profit columns; a table named `Sales_Data` with a named range for every column; statistical functions; a logical performance column; SUMIF, SUMIFS, COUNTIF, COUNTIFS and AVERAGEIF; a category drop-down; cell formatting; and fill series.

The answers sit on four sheets, grouped by question:

- Revenue as Quantity x Unit Price x (1 - Discount), cost with a relative reference, the same cost again using the absolute cost rate, profit, and an IF column that rates revenue High, Medium or Low
- The data range named `Sales_Data` with a named range for each column (Order_ID, Date, Region, Category, Product, Sales_Rep, Quantity, Unit_Price, Revenue, Cost, Profit), which the later formulas read by name
- SUM, AVERAGE, MAX, MIN, COUNT, COUNTA and COUNTBLANK over those ranges
- SUMIF and SUMIFS on revenue by category and region, COUNTIF and COUNTIFS on orders, AVERAGEIF on profit by category
- A category drop-down built with data validation
- Currency for revenue and percentage for discount
- Fill series for 30 days of dates, for months and for a custom Junior, Mid, Senior list

## Task 3 - Sales call report

Folder `task3-sales-call-report`, workbook `Task3_Ibrahim_Ashraf_abozethar_R26_7.xlsx`, with the source data in `DataSet.xlsx`.

The task asked for a formatted sales call performance report: bold centred headers, borders, currency and percentage formats, the dataset as a table named `Call_Report`, a `Summary` sheet built from basic functions, and a first pivot table.

The workbook has three sheets. `Data` holds the call data as the table `Call_Report`, with a named range for each column and calculated columns for dropped calls and for the conversion and drop rates. `Summary` totals and averages those named ranges with SUM, AVERAGE, MAX and MIN. `Pivot_Report` holds a pivot table with names on rows and total calls, deals closed and deal value summed.

## Task 4 - Dataset preparation

Folder `task4-dataset-preparation`, workbook `Task4_solution.xlsx`, with the source data in `Task_4 Dataset.xlsx`.

The task asked for the dataset as a table named `Call_Report`, a KPI section, six pivot tables in a `Pivot_Report` sheet (sales agent performance with data bars and icon sets, monthly calls and deals, monthly deal value with a top 3 filter, average call duration, call drop rate), and a year slicer connected to every pivot table.

The workbook has `Data` with the table `Call_Report` and calculated conversion and drop rate columns, and `Pivot_Report` with a total KPI table, a per-agent KPI table and the monthly pivot tables, each named for what it shows. Conditional formatting marks the deal value and deals closed columns, and Year and Quarter slicers sit on the Date field with connections to the pivot tables.

## Task 5 - Pivot analysis

Folder `task5-pivot-analysis`, workbook `Task5_solution.xlsx`, with the source data in `social_media_viral_content_datasett.xlsx`.

The task asked for fourteen pivot analyses of a social media viral content dataset: views, likes and shares by platform; monthly view trends with date grouping; engagement rate grouped into Low, Medium and High; a top 5 topics filter and a bottom 3 regions filter; average sentiment score by content type; posts by language with average engagement rate; a Platform, Content Type, Topic hierarchy with drill-down; a combo chart; a map chart of views by region; KPI cards; connected slicers; and a viral versus non-viral comparison.

The workbook has the dataset as `Table1` with an added `Engagement Category` column built with IF on the engagement rate, a `PivotTables` sheet with thirteen named pivot tables covering those analyses, platform and topic slicers, a combo chart with total views as columns and average engagement rate as a line, and a map chart of views by region.

## Task 6 - Data cleaning

Folder `task6-data-cleaning`, workbook `Task6_solution.xlsx`, with the source data in `Data_Cleaning_Challenge.xlsx`.

The task asked for a messy dataset to be cleaned by hand in Excel with formulas and tools only, no Power Query: duplicates, extra spaces, spelling, mixed date formats, blanks and wrong data types, using the text functions LEFT, RIGHT, MID, LOWER, UPPER, PROPER, CONCAT and LEN and the date functions DATE, YEAR, MONTH, DAY and TODAY, with the work documented and the fixes summarised.

The workbook has `Raw_Data` as received, `Cleaned_Data` as a table with the cleaned columns and their formulas (PROPER, TRIM, LEFT, RIGHT, LOWER, SUBSTITUTE, VALUE, ISNUMBER, IFERROR, DAY, MONTH, YEAR and DATE), a `Work_Steps` sheet listing each step with the function or tool used, and a `Summary` sheet counting the records before and after cleaning and the fixes by type.

## Task 7 - Lookup functions

Folder `task7-lookup-functions`, workbook `Task7_solution.xlsx`, with the source data in `Task_7.xlsx`.

The task asked for logic and lookup columns on an employee list: a `Passed?` column, an `Evaluation` grade, a `Bonus Category` percentage, a `Promotion Eligible?` test, a manager name pulled from a `Departments` sheet with VLOOKUP, and completed formulas in a `Lookups test` sheet.

The workbook has `Employee_Data` as a table using IF, nested IF, IFS, AND, OR and a VLOOKUP into the `Departments` table, and `Lookups test` with the same lookup written three ways: VLOOKUP, XLOOKUP and INDEX with MATCH.

## Task 8 - Power Query: data cleansing (Power Query task)

Folder `task8-power-query-cleaning`, workbook `Task8_solution.xlsx`, with the source data in `Task_8.xlsx`, `power-query-steps.png` (the applied steps) and `final-table.png` (the loaded table).

The task asked for a raw file to be cleaned in Power Query and loaded back into Excel: fill the nulls in LineName and ProductName, deal with the NA values in Sales Amount, fix the Production Date type, split Address into street and country, merge first and last name into one column, and drop the rows with no note or an expired note.

The workbook holds the query and the table it loaded into `Cleaned_Data`. The query fills LineName and ProductName down, replaces the NA in Sales Amount and sets the column to currency, converts Production Date to a date with the en-GB locale, splits Address into `Street` and `Country`, merges First Name and Last Name into `Full Name`, trims the text columns, and keeps only the Active and Needs Review rows in Notes.

## Task 9 - Power Query: append and transform (Power Query task)

Folder `task9-power-query-transform`, workbook `Task9_solution.xlsx`, with the source files `Sales_Q1.xlsx`, `Sales_Q2.csv` and `Sales_Q3.xlsx`, and `Sales_Folder_Large.zip` holding the Sales_F1, Sales_F2 and Sales_F3 workbooks.

The task asked for the quarterly files to be appended in Power Query, the dates fixed and set with a locale, the data types set, a `Category` conditional column, a `Discount` custom column and `Total_Sales`, all loaded to a `Final_Data` sheet.

The workbook holds the queries and the loaded `Final_Data` table. The queries read the two workbooks and the CSV, plus a folder query, append them into `Final Data`, replace the dots and dashes in Date with slashes and convert the column to a date with the en-GB locale, set Unit_Price to a decimal number, add `Category` (a quantity of 10 or more is Bulk, otherwise Regular), add `Discount` (Bulk uses Unit_Price x 0.9, otherwise Unit_Price) and add `Total_Sales` as Quantity x Discount.
