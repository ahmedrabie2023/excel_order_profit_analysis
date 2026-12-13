# Order and profit analysis (Excel)

![Dashboard preview](preview.png)

An Excel analysis of 3,678 retail orders placed in 2019 and 2020. The workbook answers ten fixed business questions with pivot tables and presents the same answers as a one-page dashboard that can be filtered by month and year.

**File:** `order_sales.xlsx`

## What the project does

The workbook starts from a flat order table and works through ten questions:

1. What is the total number of orders?
2. What is total profit?
3. What is total discount?
4. What is total production cost?
5. What is total profit per year?
6. What is profit per product?
7. What are profit and discount over the months?
8. What are profit and discount over the years?
9. What is production cost per year?
10. What is production cost per product?

Each question has its own pivot table on the `analysis` sheet and its own chart. The `dashboard` sheet assembles six of those charts with four KPI cards and two slicers, so a reader can filter to a month or a year and see every figure update together.

## Dataset

`data_source` holds 3,678 rows and 10 columns, as an Excel table named `Table1`:

| Column | Notes |
| --- | --- |
| Consumer ID | 3,189 distinct consumers across the orders |
| Order ID | One row per order |
| Month, Year | Order month (1-12) and year (2019 or 2020) |
| Total order value | Order value before discount |
| Discount | Discount applied to the order |
| Profit | Order value after discount. Production cost is not subtracted here, so this is gross margin per order, not net profit |
| Product | 10 categories: Apparel, Bags, Mini bags, Fragrances, Accessories, Sandals, Small leather goods, Boots, Sneakers, Shoes |
| Product Code | Category code plus a running number |
| Production Cost | Cost of producing the order |

The data is inside the workbook. No external connection is needed to open it or to read the numbers.

## Tools

- Excel PivotTables (10) for every question, with values shown as totals rather than live formulas
- Excel PivotCharts: pie, bar and line charts, one per question
- Slicers for Month and Year, connected to the dashboard charts
- A `Questions` sheet that records the brief, so the workbook reads as a set of answers rather than a pile of pivots

## Key findings

**Totals over the full two years**

| Metric | Value |
| --- | --- |
| Orders | 3,678 |
| Total order value | 1,425,697 |
| Total profit (after discount) | 1,337,007.05 |
| Total discount | 88,689.95 |
| Total production cost | 428,817.52 |

**Year over year.** 2019 produced 331,787.80 of profit, 2020 produced 1,005,219.25, about three times more. Production cost grew more slowly than profit, from 110,062.58 to 318,754.94, so the margin improved as volume grew.

**Product mix.** Apparel is the strongest category by profit at 259,836, followed by Bags at 221,048.45 and Mini bags at 177,608.25. Shoes is the weakest by a wide margin at 14,258.10, roughly one eighteenth of Apparel. Production cost follows the same order: Apparel 91,975.12 at the top, Shoes 4,086.24 at the bottom.

**Seasonality.** August is the peak month at 194,355 of profit, then September at 174,509 and April at 162,531. February is the weakest at 34,917, less than a fifth of August. The second half of the year carries most of the profit, with October and November as the exception.

**Discounts.** 88,689.95 of discount was given across two years, and it is concentrated: April accounts for 28,681.95 and December for 22,562.80, together 58 percent of all discount. February, June, July, August and September ran with no discount at all, which is why their profit is close to their order value. The April and December campaigns look like the driver of the extra volume in those months, though the workbook does not separate the two effects.

## How to open it

1. Open `order_sales.xlsx` in Excel 2016 or later. Excel for the web shows the sheets but the slicers and charts are limited there.
2. Start on the `dashboard` sheet. Use the Month and Year slicers at the top right to filter every chart on the page.
3. `analysis` holds the ten pivot tables behind the charts. `charts` holds the chart versions used on the dashboard. `data_source` is the raw table.

## Files

| File | Contents |
| --- | --- |
| `order_sales.xlsx` | The workbook: raw table, 10 pivot tables, 6 charts, dashboard, question sheet |
| `order_sales.mp4` | Recorded walkthrough of the workbook, in the shared Drive folder |

---

Part of the [Ahmed Rabie data analysis portfolio](https://github.com/ahmedrabie2023/ahmed-portfolio).
