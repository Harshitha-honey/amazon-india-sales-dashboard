 Amazon India Sales Dashboard
Student: Harshitha Cherukupalli  | Tool used: Power BI
1. Project overview:

Power BI dashboard of Amazon India sales from January 2024 to August 2026. It was designed for Manoj to present to his manager, Ravi, who has a non-technical background. It shows sales and profit trends, top categories and products, returned and cancelled orders, and performance by payment method, fulfilment method and state, so that Ravi can quickly understand the business and make better decisions.

2. Dataset:

dataset has 10,000 rows (orders) and 13 columns, covering
1 January 2024 to 30 August 2026.

Columns: Order_ID, Order_Date, Category, Product, Quantity,
Unit_Price_INR, Discount_Pct, Total_Sales_INR, Profit_INR,
Payment_Method, Fulfillment, Order_Status, Ship_State.

The brief asked for four sections:
1. Overall sales and profit: total sales, profit, orders, units sold,
   average order value, profit margin and monthly trend.
2. Category and product: sales, profit and units by category, and
   the top 10 products.
3. Order status: delivered, shipped, returned and cancelled orders,
   return and cancellation rates, and losses by category.
4. Payment, fulfilment and state: sales and profit by payment and
   fulfilment method, and sales, profit and orders by state.

3. Data preparation:

-Checks done: no missing values, no duplicate rows and every
  Order_ID is unique. Order_Date was stored as text in Excel and
  converted to a date type in Power BI.
- Fields I created: Month_Year (first day of each order's month),
  used for the monthly sales and profit trend.
- How I treated cancelled and returned orders: I kept them in Total
  Sales and Total Orders to show all orders placed (gross sales).
  Their profit is 0 in the data. There are 485 returned and 500
  cancelled orders, worth ₹1.56 Cr, about 10% of sales. Excluding
  them, sales from delivered and shipped orders are ₹14.01 Cr.

4. KPI definitions-

Total Sales = SUM(Sales[Total_Sales_INR])
Total Profit = SUM(Sales[Profit_INR])
Total Orders = DISTINCTCOUNT(Sales[Order_ID])
Units Sold = SUM(Sales[Quantity])
Average Order Value = DIVIDE([Total Sales], [Total Orders])
Profit Margin % = DIVIDE([Total Profit], [Total Sales])
Sales Cr = DIVIDE([Total Sales], 10000000)
Profit Cr = DIVIDE([Total Profit], 10000000)
Month_Year = DATE(YEAR(Sales[Order_Date]), MONTH(Sales[Order_Date]), 1)
Delivered Orders = CALCULATE([Total Orders], Sales[Order_Status] = "Delivered")
Shipped Orders = CALCULATE([Total Orders], Sales[Order_Status] = "Shipped")
Returned Orders = CALCULATE([Total Orders], Sales[Order_Status] = "Returned")
Cancelled Orders = CALCULATE([Total Orders], Sales[Order_Status] = "Cancelled")
Return Rate % = DIVIDE([Returned Orders], [Total Orders])
Cancellation Rate % = DIVIDE([Cancelled Orders], [Total Orders])
 
 5. Dashboard preview
screenshots.png

 6. Key findings

1. Electronics & Mobiles gives about 79% of total sales, so the
   business depends heavily on one category.
2. From January to August, sales grew 7.5% and profit 9.6% in 2026
   compared with 2025, so the business is growing again after a
   slight dip in 2025.
3. About 10% of orders (985 of 10,000) were returned or cancelled,
   worth ₹1.56 Cr in sales.
4. UPI is the most used payment method, bringing about 50% of sales,
   and Amazon (FBA) handles about 69% of sales.
5. Maharashtra is the top state with ₹2.96 Cr in sales, followed by
   Karnataka (₹2.44 Cr) and Delhi (₹2.24 Cr).

 7. Recommendations

1. Reduce returns and cancellations. About 10% of orders are lost,
   worth ₹1.56 Cr. Start recording the reason for each one and fix
   the most common causes first.
2. Grow other categories, such as Home & Kitchen and Apparel &
   Fashion, with offers and product bundles. Electronics & Mobiles
   gives about 79% of sales, so a drop there would hit the whole
   business.

8. How to use the dashboard:

- Click a bar to highlight related data in other visuals on the
  same page. Click it again to reset.
- The Top 10 Products chart is filtered to the ten products with
  the highest sales.
- The yearly comparison table is filtered to January to August.

 9. Limitations.

- The data has no reasons for returns or cancellations, so the
  causes cannot be analysed.
- There is no customer information, so repeat buyers and customer
  groups cannot be studied.
- There are no sales targets or stock levels.
- Data for 2026 ends on 30 August, so it cannot be compared with
  full years.
- Total Sales includes returned and cancelled orders, so it is
  higher than the sales actually completed.