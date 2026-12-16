# Pizza Place Sales Analysis (Excel)

An end-to-end Excel analysis of one year of sales (2015) from a fictional pizza place: **48,620 order lines across 21,350 orders**. I imported four CSV tables with Power Query, joined them into one sales table, and built pivot tables, charts, a heatmap and an interactive dashboard to answer four business questions.

![Dashboard top](Screenshots/01%20Dashboard%201.png)
![Dashboard bottom](Screenshots/02%20Dashboard%202.png)

## Business questions

1. When are the peak hours, and which days are busiest?
2. Which pizzas are the bestsellers, and how many pizzas are in a typical order?
3. How much revenue did the shop make, and is there any seasonality?
4. Which pizzas should be taken off the menu, and what could be promoted?

## Dataset

**Source:** Pizza Place Sales, Maven Analytics Data Playground (public domain, credited to Vincent Arel-Bundock, Rdatasets). Downloaded directly from Maven Analytics.

| File | What it holds | Rows |
|---|---|---|
| orders.csv | order_id, date, time | 21,350 orders |
| order_details.csv | order_details_id, order_id, pizza_id, quantity | 48,620 |
| pizzas.csv | pizza_id, pizza_type_id, size, price | 96 |
| pizza_types.csv | pizza_type_id, name, category, ingredients | 32 |

The dataset does not state a currency, so all money figures are shown without a currency symbol.

## Tools and skills used

- **Power Query:** imported the four CSVs, removed duplicates on each table's ID column, joined the tables with left outer merges, and added calculated columns
- **Pivot tables and pivot charts** for revenue, bestsellers, category and size, and peak hours
- **Conditional formatting** (colour scale) to build an hour-by-weekday heatmap
- **Slicers and a timeline** (category, size, month, date) on the dashboard
- **Formulas** (`SUM`, `COUNTA` with `UNIQUE`) for the KPI cards

## Data preparation

1. Imported `orders`, `order_details`, `pizzas` and `pizza_types` into Power Query and promoted the first row to headers.
2. Removed duplicates on the ID column of each table (`order_id`, `order_details_id`, `pizza_id`, `pizza_type_id`) and left date, time and other columns untouched, since many orders legitimately share a date or time.
3. Merged `order_details` with `orders` (on `order_id`), then `pizzas` (on `pizza_id`), then `pizza_types` (on `pizza_type_id`) using left outer joins. Each merge matched 48,620 of 48,620 rows, so no order line was left without its order or pizza details.
4. Added a `revenue` column (`quantity × price`) and three time columns: month name, weekday and hour.
5. Loaded the result as one table of **48,620 rows and 16 columns**, the same row count as the source order lines, which confirms the joins did not duplicate any rows.

## Key metrics

| Metric | Value |
|---|---|
| Total revenue | 817,860.05 |
| Pizzas sold | 49,574 |
| Orders | 21,350 |
| Average order value | 38.31 |
| Pizzas per order | about 2.3 |

![KPIs](Screenshots/08%20KPIs.png)

## Findings

### 1. Peak hours and busiest days

- The **lunch rush** is the biggest peak. Noon (6,776 pizzas) and 1 pm (6,413) are the two busiest hours.
- A second, smaller peak runs from **5 to 7 pm** (5,211 at 5 pm and 5,417 at 6 pm).
- Those four hours alone account for about **48% of all pizzas sold**.
- Mid-afternoon is quiet: 2 pm (3,613) and 3 pm (3,216). Almost nothing sells before 11 am or after 10 pm.
- **Friday is the busiest day** (8,242 pizzas) and **Sunday the slowest** (6,035). Friday sells about 37% more than Sunday.

![Peak hours heatmap](Screenshots/07%20Peak%20Hours.png)

### 2. Bestsellers

- The top six pizzas are tightly bunched at 2,370 to 2,453 pizzas each: Classic Deluxe (2,453), Barbecue Chicken (2,432), Hawaiian (2,422), Pepperoni (2,418), Thai Chicken (2,371) and California Chicken (2,370). Together they make up about 29% of all pizzas sold.
- By **revenue**, the ranking changes. Thai Chicken (43,434.25), Barbecue Chicken (42,768.00) and California Chicken (41,409.50) lead, while Classic Deluxe falls to fourth (38,180.50). Higher prices push the chicken pizzas ahead.
- By category, **Classic** earns the most (220,053.10), followed by Supreme (208,197.00), Chicken (195,919.50) and Veggie (193,690.45).
- A typical order contains about 2.3 pizzas.

![Bestsellers by quantity and revenue](Screenshots/04%20Bestsellers%201.png)
![Bestsellers, full ranking](Screenshots/05%20Bestsellers%202.png)

### 3. Revenue and seasonality

- Monthly revenue ranges from **64,027.60 (October)** to **72,557.90 (July)**, so July is about 13% above October.
- Sales are steady across the year, with no strong seasonal swings. Softer months are September to October and December, and the stronger months are May, July and November.
- **Large pizzas drive the revenue**: 375,318.70 (45.9%), against Medium 249,382.25 (30.5%) and Small 178,076.50 (21.8%).
- **XL and XXL are marginal**: only the Classic category sells them, and together they bring in 15,082.60, about 1.8% of revenue.

![Monthly revenue](Screenshots/03%20Monthly%20Revenue.png)
![Revenue by category and size](Screenshots/06%20Category%20%26%20Size.png)

### 4. Menu: what to drop or promote

- **The Brie Carré Pizza is the weakest item.** It is last by quantity (490, roughly half of the next-lowest pizza, Mediterranean at 934) and last by revenue (11,588.50, about 1.4% of the total).
- Ten of the 32 pizzas sold fewer than 1,000 units each. The lowest by revenue after Brie Carré are the Green Garden (13,955.75) and the Spinach Supreme (15,277.75).

## Recommendations

1. **Remove or rework the Brie Carré Pizza**, and review the other pizzas that sold under 1,000 units, starting with the Mediterranean and Calabrese.
2. **Staff and prepare for 12 to 2 pm and 5 to 7 pm**, which carry almost half of all pizzas sold.
3. **Run a promotion in the 2 to 3 pm lull and on Sundays**, the quietest periods, to lift sales when the shop has spare capacity.
4. **Feature the chicken pizzas** (Thai, Barbecue and California), which lead on revenue, and keep the large size prominent, since it earns almost half of revenue.
5. **Review the XL and XXL sizes**, which bring in under 2% of revenue and exist only in one category.

## Limitations

- The data covers one year and has no cost or margin figures, so a pizza that sells poorly could still be worth keeping if its margin is high. Check ingredient costs before removing anything.
- The KPI cards show full-year totals. The slicers filter the pivot-based charts.

## Project structure

```
pizza-sales-analysis-excel/
├── README.md
├── Pizza Sales Analysis.xlsx
├── Data/
│   ├── orders.csv
│   ├── order_details.csv
│   ├── pizzas.csv
│   └── pizza_types.csv
└── Screenshots/
    ├── 01 Dashboard 1.png
    ├── 02 Dashboard 2.png
    ├── 03 Monthly Revenue.png
    ├── 04 Bestsellers 1.png
    ├── 05 Bestsellers 2.png
    ├── 06 Category & Size.png
    ├── 07 Peak Hours.png
    └── 08 KPIs.png
```

To refresh the data after downloading the project, open the workbook in Excel, go to **Data > Get Data > Data Source Settings**, and use **Change Source** to point each of the four CSV files to your local `Data` folder.

## About the Analyst

I hold a Bachelor of Business Management in Finance and Banking (Second Class Upper Division) from Moi University.

My professional experience includes:

- Finance Assistant, Dectors Triple G Security Ltd (December 2024 to present).
- Direct Sales Representative, SBM Bank Kenya (August 2023 to October 2024).
- Customer Service Representative, Bridging Gaps Microfinance (June 2020 to July 2023).

My background in finance and banking has shaped my interest in using data to understand business performance, assess financial risk, and support better decisions. I am developing my skills in Excel, Power BI, Python and SQL as I work towards becoming a business analyst.

Connect with me: [LinkedIn](https://www.linkedin.com/in/lonah-kishia/)

**Other portfolio projects:**

- [Loan and Credit Risk Analysis (Power BI)](https://github.com/lonahkisanga-stack/credit-risk-analysis)
- [Supermarket Sales Analysis (Excel)](https://github.com/lonahkisanga-stack/supermarket-sales-analysis)
