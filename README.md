Description:
The retail chain faces challenges in managing inventory, promotions, and regional sales performance. While some product categories consistently generate strong revenue, others underperform or fluctuate seasonally. Certain regions also contribute more to overall sales than others. Management wants to understand sales trends, category and regional performance, discount impacts, and seasonal patterns to design better inventory strategies, marketing campaigns, and pricing policies.

1. Data Cleaning
Remove duplicates and handle missing values (Product, Category, Region).
Standardize text formatting (Category, Product, Region names).
Verify date fields and numeric columns (Quantity, UnitPrice, TotalSales, Discount, NetSales).
2. Data Preprocessing
Create time-based columns: Month-Year, Quarter-Year.
Add calculated fields:
NetSales = TotalSales − Discount
TotalSales per row = Quantity × UnitPrice
Build helper columns for category or region codes if needed.
3. Sales Trend Analysis
Pivot by Month-Year → Orders, TotalSales, NetSales.
Identify peak and low sales months.
Compare category-wise performance over time.
4. Category & Regional Analysis
Pivot by Category → Orders, TotalSales, NetSales.
Pivot by Region → Orders, TotalSales, NetSales.
Identify top and underperforming categories and regions.
5. Discount & Revenue Analysis
Analyze discount patterns by month, category, and region.
Evaluate how discounts affect net sales.
6. Visualization
Line chart → monthly sales trends.
Bar chart → category-wise performance.
Stacked bar → region-wise revenue contribution.
KPI tiles → total orders, total sales, net sales, average discount.
Add slicers for Region, Category, Month-Year for interactive analysis.
7. Deliverables
Cleaned data sheet.
Pivot tables and summarized tables.
Charts and final interactive dashboard.
One-page summary insights and recommendations.
