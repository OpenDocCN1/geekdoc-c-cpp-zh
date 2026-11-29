When other operators such as `<, >, GE, and LE` are combined with ANY, the same comparison of values occurs. For example, each value for the column in the outer query would be checked against the value of every row in the subquery result set to determine if there is at least one value greater than or less than the current outer query value.

# ## ALL operator

If a criterion is built on an ALL operator, the test must evaluate to TRUE for all values in the subquery result set. The value to the left of the operator is compared to the list of values returned by the subquery evaluating to TRUE or FALSE. If every comparison evaluates to TRUE, the row passes to the result set; otherwise processing continues to the next value in the outer query.

The next example shows a query using the ALL quantitative test. In this query, we are seeking the highest total sale value in the *orders* table. Each totalsale value in the *orders* table is checked against all of the totalsale values in the same table retrieved by the subquery. Only the highest total sale value evaluates to TRUE when compared to every value in the *orders* table.

```
```
LITENAME bluesky "C:\mydata\bluesky bookstore";

SELECT clientno, totalsale,quantity
FROM bluesky.orders
WHERE orders.totsale >= ALL (SELECT totalsale
FROM bluesky.orders);
```
```

| clientNo | totalsale | quantity |
|:---------:|:---------:|:--------:|
| 3007 | 225000 | 5000 |

> **Caution:** If `> ALL` instead of `>= ALL` were used in the above example, no rows would be retrieved. To be greater than the entire list of column values retrieved by the subquery would require a value that is not in the *orders* table. With the `>=` operator, we select the value from the *orders* table that is greater than all of the other values.

The ALL operator can also be used with the NOT keyword. The next example presents a query that seeks to report only those clients who do not have a matching entry in the *orders* table. If you recall, during the processing of the ANY and ALL quantitative tests, each value from the outer query is compared to every value from the inner query and evaluates to TRUE or FALSE. Therefore, if the ALL operator is used, only client 1001 evaluates to TRUE because this client did not place an order during the specified period.