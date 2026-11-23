```
FROM PURCHASES
ORDER BY TOTAL;
QUIT;
```

# Corrective Action

Correct the problem that is associated with the assigned column-alias name by adhering to valid SAS naming conventions. For example, replace the hyphen “-” in Total-Cost with an underscore, as in Total_Cost.

# ERROR 202-322: The option or parameter is not recognized and will be ignored

# Problem Description

Sometimes problems occur because of unfamiliarity with the SQL procedure language syntax. In the syntax error below, an unrecognized option or parameter is encountered, which results in the procedure stopping before any processing occurs.

# Code and Error

```
PROC SQL;
SELECT prodtype,
       MIN(prodcost) AS Cheapest
       Format=dollar9.2 Label='Least Expensive'
FROM Purchases
ORDER BY cheapest
GROUP BY prodtype;
--------
22       202
ERROR 22-322: Syntax error, expecting one of the following: ;, !, !!,
&, (, *, **, +, ',', -, ., /, /*, <, <=, <>, =, >, >=, ?, AND, ASC,
AVG, BETWEEN, CONTAINS, DESC, DESCENDING, EQ, EQT, GE, GET, GT,
GTT, IN, IS, IS LE, LEFT, LIKE, LT, LTT, NE, NET, NOT, NOTIN, OR, ^, ^=,
|, ||, ~=.
ERROR 202-322: The option or parameter is not recognized and will be
ignored.
QUIT;
```

# Corrective Action

This problem is the result of the SELECT statement clauses not being specified in the correct order. It can be corrected by specifying the SELECT statement’s GROUP BY clause before the ORDER BY clause.