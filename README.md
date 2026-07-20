# Advanced Power BI Filter Assignment

A follow-up Power BI exercise covering three advanced filtering techniques — **Top N**, **Relative Date**, and **Drill-through** — using an extended sales dataset.

## Dataset

**Source:** `Sales_Data` sheet (`Advanced_PowerBI_Filter_Assignment.xlsx`)

| Column | Description |
|---|---|
| Order_ID | Unique order identifier |
| Order_Date | Date of the order |
| Year / Month | Order year and month (for date-based filtering) |
| Region | Sales region (West, North, South, East) |
| City | City of the order |
| Sales_Person | Salesperson who made the sale |
| Product | Product sold |
| Category | Product category (Electronics, Furniture) |
| Quantity | Units sold |
| Unit_Price | Price per unit |
| Sales_Amount | Total sale value |

A second sheet, `Advanced_Filter_Assignment`, contains the task instructions.

## Objective

Build on the basic filter assignment by practicing three more advanced Power BI filtering features: ranking data with Top N, working with dynamic date ranges, and navigating between report pages with Drill-through.

## Steps Performed

### Top N Filter
1. Created a bar chart of Total `Sales_Amount` by `Product`.
2. Applied a **Top N filter** to show only the Top 5 products by `Sales_Amount`.
3. Changed the Top N value to Top 3 and compared the change in the chart.

### Relative Date Filter
4. Created a table visual with `Order_ID`, `Order_Date`, `Product`, and `Sales_Amount`.
5. Applied a **Relative Date filter** for "Last 3 Months".
6. Changed the filter to "This Month" and then "Last 6 Months" and compared the results.

### Drill-through Filter
7. Created a new page named **Product Details**.
8. Added `Product` as the Drill-through field.
9. Added visuals showing `Sales_Amount` and `Quantity` by `City` on the Product Details page.
10. From the main report page, drilled through on a selected product to view its detailed breakdown.

## Observations / Interview Questions

**11. Difference between Top N and basic filters**
A basic filter lets you include or exclude specific values from a field (e.g., show marks for all students, or only for selected students). A Top N filter instead ranks the data by a measure and shows only the highest (or lowest) N items — e.g., the Top 5 students by marks, or the Top 10 products by sales.

**12. Where Relative Date filters are mostly used in real-time dashboards**
Instead of manually picking dates, a Relative Date filter automatically shows data for a rolling period — last 7 days, last 3 or 6 months, this month, next year, and so on — so the dashboard stays current without manual updates. Common uses include sales dashboards (e.g., last 30 days' revenue) and performance tracking (e.g., this month's figures).

**13. Drill-through explained with a business example**
Drill-through works like a page-level filter targeted at a single selected value — it opens a dedicated detail page for whatever you clicked on. For example, on a dashboard showing total sales by product category, a manager who notices Laptops selling well can right-click and drill through to a "Product Details" page showing sales by city, quantity by region, and the top-selling laptop models.

## Summary

| Technique | Scope | Typical Use |
|---|---|---|
| Top N Filter | Ranks and limits results by a measure | Highlighting best/worst performers (top products, top salespeople) |
| Relative Date Filter | Dynamic, rolling date window | Keeping dashboards current automatically (last N days/months) |
| Drill-through Filter | Navigates to a detail page filtered on a selected value | Investigating one item in depth without cluttering the main page |
