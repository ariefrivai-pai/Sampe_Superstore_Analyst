# Superstore Sales Analysis SQL Project


### Data Analysis & Findings

The following SQL queries were developed to answer specific business questions:

1. **Berapakah Total Penjualan dari seluruh kategory**:
```sql
SELECT 
	TO_CHAR (SUM(sales),'999G999G999D99') AS Total_Sales 
	FROM arifrivai.sales;

```

2. **Berapakah Total Penjualan dari setiap Category**:
```sql
SELECT 
	category,
	--sub_category,
	TO_CHAR (SUM(sales), '999G999G999D99') AS Total_Sales
	--SUM(sales) AS Total_Penjualan
	FROM arifrivai.sales
	GROUP BY category
	ORDER BY Total_Sales DESC ;
```

3. **Berapakah total penjualan dari setiap sub-category.**:
```sql
SELECT
	sub_category,
	TO_CHAR (SUM(sales),'999G999G999D99') AS Total_sales_subcategory
	FROM arifrivai.sales
	GROUP BY sub_category
	ORDER BY Total_sales_subcategory DESC LIMIT 5;
```

4. **Berapakah Total Penjualan dari setiap region beserta berapakah persentase dari setiap penjualan**:
```sql
SELECT
	region,
	category,
	TO_CHAR (SUM(sales),'999G999G999D99') AS Total_sales,
	ROUND(SUM(sales) / SUM(SUM(sales)) OVER(PARTITION BY region) * 100, 2) As Persentase_Region
	FROM arifrivai.sales
	GROUP BY region, category
	ORDER BY Total_sales, Persentase_Region DESC;
```

5. **Berapakah rata-rata total penjualan dari setiap penjualan **:
```sql
SELECT
	category,
	/*TO_CHAR*/ AVG(sales) /*'999G999G999D99')*/ AS Rata_rata
	FROM arifrivai.sales
	GROUP BY category
	ORDER BY Rata_rata;
```

6. **Siapa customer yang sering melakukan pembelian**:
```sql
SELECT 
	customer_name,
	SUM(sales) AS Total_Penjualan
	FROM arifrivai.sales
	GROUP BY customer_name
	ORDER BY Total_Penjualan DESC LIMIT 5;
```

7. **Berapakah total penjualan dari setiap segment**:
```sql
SELECT 
	segment,
	SUM(sales) AS Total_Penjualan
	FROM arifrivai.sales
	GROUP BY segment
	ORDER BY Total_Penjualan DESC;

```

8. **Write a SQL query to find the top 5 customers based on the highest total sales **:
```sql
SELECT 
    customer_id,
    SUM(total_sale) as total_sales
FROM retail_sales
GROUP BY 1
ORDER BY 2 DESC
LIMIT 5
```

9. **Tampilkan penjualan tren dari tahun ke tahun**:
```sql
SELECT 
	TO_CHAR(order_date, 'YYYY-MM') AS Periode,
	TO_CHAR(SUM(sales),'999G999G999D99') AS Total_Penjualan,
	COUNT(order_id) AS Jumlah_transaksi
	FROM arifrivai.sales
	GROUP BY Periode
	ORDER BY Periode DESC;
```

## Reports

- **Sales Summary**: A detailed report summarizing total sales, customer demographics, and category performance.
- **Trend Analysis**: Insights into sales trends across different months.
- **Customer Insights**: Reports on top customers and unique customer counts per category.


Thank you 
