# SQL Code

```
PROC SQL;
SELECT manuname,
       SUM(invoiceprice) AS Total_Invoice_Amt  ①
       FORMAT=DOLLAR10.2
FROM MANUFACTURERS LEFT JOIN INVOICE
ON manufacturers.manunum =
       invoice.manunum
GROUP BY manuname;  ②
QUIT;
```

+   The SUM function computes the total invoice amount for each manufacturer.

+   The GROUP BY clause groups all of the rows associated with a manufacturer into a single row.

The results show that manufacturers with no activity have a null or missing value in the aggregated Total_Invoice_Amt column.

# Results

| Manufacturer Name | Total_Invoice_Amt |
|---|---|
| Cupid Computer | $9,600.00 |
| Global Comm Corp | $245.00 |
| KPL Enterprises | $25,789.00 |
| San Diego PC Planet | . |
| Storage Devices Inc | . |
| World Internet Corp | $1,598.00 |

# Right Outer Joins

Right joins are similar to left joins, except that the rows in the right (second) table are preserved. Consequently, the results contain the rows of the symmetric join plus a row for each unmatched row in the right table. Nulls are automatically substituted for values from the left table. Suppose that you want to see all manufacturers and their respective products. In the next example, a simple report that contains products, product type, manufacturer number, and manufacturer name is produced from the PRODUCTS and MANUFACTURERS tables using a right outer join construct.