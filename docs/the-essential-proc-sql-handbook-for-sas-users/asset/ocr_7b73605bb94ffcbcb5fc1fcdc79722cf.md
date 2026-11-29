The conditions joined by an AND operator are evaluated before those conditions that are joined by an OR operator. When parentheses are used, the expression(s) or condition(s) within the parentheses are evaluated first.

The use of logical operators joining more than two conditions can result in a very complex set of conditions. Especially when using an OR or NOT operator in a complex set of conditions, the query can be difficult to write correctly and the results can be hard to interpret. The use of parentheses is highly recommended in these situations in order to ensure the correct processing order of the conditions.

Tip: If you are checking a column against several values, the IN operator described in the next section is a better choice than the OR operator.

The next two examples show how the SQL query results may differ with the use of parentheses. In the following example, rows must meet one of the following criteria to be included in the report:

+   1. Quantity is greater than 1000 and the order date is March 10, 2004.
+   2. Order date is July 23, 2004.

```
```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT    prodcode 'Product Code' ,
          ord_date 'Date Ordered' format=date9.,
          quantity 'Quantity' format=comma8.0,
          totsale 'Order Total' format= comma10.2
FROM      bluesky.orders
WHERE     quantity > 1000 and ord_date = '10MAR2004'd
          or ord_date = '23JUL2004'd;
```
```

| Product Code | Date Ordered | Quantity | Order Total |
|---|---|---|---|
| 100601 | 23JUL2004 | 590 | 15,487.50 |
| 400102 | 23JUL2004 | 1,500 | 82,500.00 |
| 400178 | 23JUL2004 | 10 | 657.50 |
| 500116 | 23JUL2004 | 400 | 13,600.00 |

With the addition of parentheses around the ord_date criteria, the processing order of the operators is overridden. In the next example, rows must meet BOTH of the following criteria to be included in the report: