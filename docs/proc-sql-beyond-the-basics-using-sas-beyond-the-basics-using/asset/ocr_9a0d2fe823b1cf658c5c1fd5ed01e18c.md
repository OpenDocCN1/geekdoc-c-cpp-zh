(using the product cost column and the fixed sales tax percentage) computation assigns a column alias to the result column as well as a format and label to enhance the readability of the results.

# SQL Code

```
PROC SQL;
SELECT prodname, prodtype, prodcost,
   prodcost * .0775 AS SalesTax
FORMAT=dollar10.2 LABEL='California Sales Tax'
FROM Products P, Manufacturers M
WHERE P.manumid = M.manumid AND
   M.manustat = 'CA';
QUIT;
```

The ability to perform basic arithmetic operations in a SELECT statement as well as assign a column alias to the result is part of the SQL ANSI standard.

# Results

| Product Name | Product Type | Product Cost | California Sales Tax |
|---|---|---|---|
| Business Machine | Workstation | $3,300.00 | $255.75 |
| Analog Cell Phone | Phone | $35.00 | $2.71 |
| Digital Cell Phone | Phone | $175.00 | $13.56 |
| Spreadsheet Software | Software | $299.00 | $23.17 |
| Database Software | Software | $399.00 | $30.92 |
| Wordprocessor Software | Software | $299.00 | $23.17 |
| Graphics Software | Software | $299.00 | $23.17 |

# Joins with Three Tables

Up to this point, our examples have been limited to two-table joins. But what if more information is needed than the two tables can provide? To extract the required information, access to a third table might be necessary. A join with three tables is a fairly simple extension of a two-table join.

As before, each joinable column must possess the same column attributes and contain the same type of information. In addition to listing all of the required tables in the FROM clause, the WHERE clause would need to include any and all restrictions in order to subset only the rows desired. For example, suppose that you want to display only those products along with their invoice quantity that appear in the INVOICE table for the manufacturer KPL Enterprises (manumid=500).