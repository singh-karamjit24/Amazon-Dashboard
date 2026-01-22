📊 Amazon Sales Analysis Dashboard — Power BI
📌 Project Overview

This project focuses on analyzing Amazon sales transaction data to understand sales performance, customer behavior, product demand, fulfillment efficiency, and geographical distribution of sales.
An interactive Power BI dashboard is created to visualize key metrics and support business decision-making.

📁 Dataset Description

The dataset contains the following key fields:

Order ID

Date

Order Status

Fulfilment Method (Amazon / Merchant)

Sales Channel

Product Category

Size

Quantity

Amount (INR)

Shipping City

Shipping State

B2B Indicator

The dataset represents real-world e-commerce transaction records.

🎯 Objectives of the Analysis

Analyze overall sales performance and trends over time

Identify top-performing product categories and sizes

Evaluate fulfillment methods and order status distribution

Understand geographical sales distribution by state and city

Provide actionable business insights for improving sales and operations

📈 Dashboard Features
🔹 KPI Cards

Total Sales

Total Orders

Total Quantity Sold

Average Order Value

🔹 Sales Analysis

Sales Trend Over Time (Line Chart)

Category-wise Sales (Bar Chart)

Size-wise Demand (Column Chart)

🔹 Order & Fulfillment Analysis

Order Status Distribution (Donut Chart)

Fulfilment Method Performance (Stacked Column Chart)

🔹 Geographical Analysis

State-wise Sales Heat Map

City-wise Order Distribution (Optional)

🔹 Filters / Slicers

Date

Category

Fulfilment Method

Order Status

State

These filters allow dynamic exploration of the data.

🧮 DAX Measures Used

Total Sales = SUM(Amount)

Total Orders = COUNTROWS(Table)

Total Quantity = SUM(Qty)

Average Order Value = Total Sales / Total Orders

Additional measures can be added for delivered orders and cancellation rates.

🔍 Key Insights

Certain product categories and sizes contribute significantly to revenue

Amazon-fulfilled orders show better delivery success

High sales concentration observed in metro states and cities

Cancelled orders are higher in standard shipping compared to expedited shipping

Specific sizes show consistently high demand, useful for inventory planning

✅ Business Recommendations

Maintain higher inventory for top-selling sizes and categories

Promote Amazon fulfillment to reduce delivery failures

Focus marketing campaigns in high-performing states and cities

Improve logistics for locations with higher cancellations

Introduce targeted discounts for slow-moving products

🛠 Tools Used

Power BI Desktop

Microsoft Excel

DAX (Data Analysis Expressions)

📌 Conclusion

This Power BI dashboard provides a comprehensive overview of Amazon sales data and helps identify trends, customer preferences, and operational gaps.
The insights generated can assist businesses in improving sales strategy, inventory management, and customer satisfaction.
