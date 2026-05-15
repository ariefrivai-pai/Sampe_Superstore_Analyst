-- SQL READ
Superstore Dashboard

-- Total Penjualan
SELECT
		COUNT (DISTINCT order_id) AS Jumlah_order
		FROM arifrivai.sales;

-- Total Penjualan dan Penjualan Percategory
SELECT 
	category,
	--sub_category,
	TO_CHAR (SUM(sales), '999G999G999D99') AS Total_Sales
	--SUM(sales) AS Total_Penjualan
	FROM arifrivai.sales
	GROUP BY category
	ORDER BY Total_Sales DESC ;

-- Total Penjualan
SELECT 
	TO_CHAR (SUM(sales),'999G999G999D99') AS Total_Sales 
	FROM arifrivai.sales;

-- TOP Sub Category by sales
SELECT
	sub_category,
	TO_CHAR (SUM(sales),'999G999G999D99') AS Total_sales_subcategory
	FROM arifrivai.sales
	GROUP BY sub_category
	ORDER BY Total_sales_subcategory DESC LIMIT 5;

-- Sales By Region serta Persentase Sales per Region
SELECT
	region,
	category,
	TO_CHAR (SUM(sales),'999G999G999D99') AS Total_sales,
	ROUND(SUM(sales) / SUM(SUM(sales)) OVER(PARTITION BY region) * 100, 2) As Persentase_Region
	FROM arifrivai.sales
	GROUP BY region, category
	ORDER BY Total_sales, Persentase_Region DESC;

-- Average sales per category
SELECT
	category,
	/*TO_CHAR*/ AVG(sales) /*'999G999G999D99')*/ AS Rata_rata
	FROM arifrivai.sales
	GROUP BY category
	ORDER BY Rata_rata;

-- TOP CUSTOMER by sales
SELECT 
	customer_name,
	SUM(sales) AS Total_Penjualan
	FROM arifrivai.sales
	GROUP BY customer_name
	ORDER BY Total_Penjualan DESC LIMIT 5;

-- TOP Pembelian Per Segment
SELECT 
	segment,
	SUM(sales) AS Total_Penjualan
	FROM arifrivai.sales
	GROUP BY segment
	ORDER BY Total_Penjualan DESC;

-- Year - Monthly Trend Sales
SELECT 
	TO_CHAR(order_date, 'YYYY-MM') AS Periode,
	TO_CHAR(SUM(sales),'999G999G999D99') AS Total_Penjualan,
	COUNT(order_id) AS Jumlah_transaksi
	FROM arifrivai.sales
	GROUP BY Periode
	ORDER BY Periode DESC;
	
