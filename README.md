# amazon-india-sales-dashboard
Amazon India Sales Data analysis and Dashboard

Student: Pranjali Channe

Tool used: Microsoft Excel

1. Project Overview
This project presents a management dashboard for Amazon India sales data. It helps a non-technical manager understand business performance through KPIs, charts, and summary views.

The dashboard covers:
- Overall Sales & Profit Performance
- Category & Product Performance
- Order Status & Revenue Loss
- Payment, Fulfilment & Geographic Performance
  
2. Dataset
- Dataset file: Amazon_Sales_Data_India.xlsx
- Columns: Order_ID, Order_Date, Category, Product, Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR, Profit_INR, Payment_Method, Fulfillment, Order_Status, and Ship_State.
- Number of data rows: [Enter the verified row count]
- Date range: [Enter the minimum and maximum Order_Date]
Keep the original dataset unchanged in the data/ folder.

3. Data Preparation
Document only the checks and changes actually completed:
- Checked missing values and duplicate records.
- Checked data types for dates, quantities, sales, and profit.
- Created a Month-Year field for monthly trend analysis, if used.
- Saved any cleaned data as a separate copy; the original dataset remains unchanged.
- Cancelled and returned orders: [Explain how these statuses are treated in sales, profit, return-rate, and cancellation-rate calculations.]

  
4. KPI Definitions
Use these definitions only if they match the calculations in the finished workbook:
- Total Sales: Sum of Total_Sales_INR.
- Total Profit: Sum of Profit_INR.
- Total Orders: Count of distinct Order_ID values (not row count if an order can appear on multiple rows).
- Total Units Sold: Sum of Quantity.
- Average Order Value (AOV): Total Sales divided by distinct Order_ID count.
- Profit Margin %: Total Profit divided by Total Sales, multiplied by 100.
- Monthly Sales & Profit Trend: Monthly sum of Total_Sales_INR and Profit_INR, grouped by Month-Year.
- Return Rate %: [Enter the exact numerator and denominator used.]
- Cancellation Rate %: [Enter the exact numerator and denominator used.]

  
5. Dashboard Preview
Save a full-page screenshot at screenshots/dashboard.png.

Also include the dashboard PDF at screenshots/dashboard.pdf.

6. Key Findings
Add 3–5 findings based on actual workbook results. Include real numbers:
1. [Highest-sales month: ; sales: ₹.]
2. [Leading category by sales: ______; share of total sales: ______%.]
3. [Top product by sales: ; sales: ₹.]
4. [Most common order status: ______; share of orders: ______%.]
5. [Highest-sales state: ; sales: ₹.]

   
7. Recommendations
Add 2–3 practical actions supported by your findings:
1. [Recommendation based on a sales/profit trend or high-performing category.]
2. [Recommendation based on returns, cancellations, or order status.]
3. [Recommendation based on payment, fulfilment, or state-wise performance.]

   
8. How to Use the Dashboard
- Use the available slicers/filters: [List only slicers actually included.]
- KPI cards and charts should update when a connected slicer is changed.
- Use chart titles, axes, units, and legends to interpret the filtered results.
9. Limitations
- The analysis is limited to the fields and time period in the supplied dataset.
- [Add any other genuine limitations.]
  
10. Repository Contents
- README.md — project description, KPI definitions, findings, and recommendations.
- data/Amazon_Sales_Data_India.xlsx — original, unedited dataset.
- dashboard/Amazon_India_Dashboard.xlsx — completed Excel workbook/dashboard.
- screenshots/dashboard.png — full-page dashboard screenshot.
