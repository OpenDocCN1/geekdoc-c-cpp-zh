# SQL Code

```
PROC SQL;
SELECT prodtype,
       prodcost
FROM PRODUCTS
GROUP BY prodtype;
QUIT;
```

# Log Results

```
PROC SQL;
SELECT prodtype,
       prodcost
FROM PRODUCTS
GROUP BY prodtype;
WARNING: A GROUP BY clause has been transformed into an ORDER BY
clause because neither the SELECT clause nor the optional HAVING
clause of the associated table-expression referenced a summary
function.
QUIT;
```

# Results

| Product Type | Product Cost |
| :--- | :--- |
| Laptop | $3,400.00 |
| Phone | $130.00 |
| Phone | $175.00 |
| Phone | $35.00 |
| Software | $299.00 |
| Software | $299.00 |
| Software | $299.00 |
| Software | $399.00 |
| Workstation | $3,200.00 |
| Workstation | $3,300.00 |