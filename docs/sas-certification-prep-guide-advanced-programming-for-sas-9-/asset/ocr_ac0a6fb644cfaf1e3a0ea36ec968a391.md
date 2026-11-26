**CAUTION:**
If you create a noncorrelated subquery that returns multiple values, and if the WHERE or HAVING clause in the outer query contains a comparison operator that is not modified by ANY or ALL, the query will fail.

When the outer query contains a comparison operator that is modified by ANY or ALL, the outer query compares each value that it retrieves against the value(s) returned by the subquery. All values for which the comparison is true are then included in the query output. If ANY is specified, then the comparison is true if it is true for any one of the values that are returned by the subquery. If ALL is specified, then the comparison is true only if it is true for all values that are returned by the subquery.

**Note:** The operators ANY and ALL can be used with correlated subqueries, but they are usually used only with noncorrelated subqueries.

Consider how the operators ANY or ALL are used.

# ## Using the ANY Operator

An outer query that specifies the ANY operator selects values that pass the comparison test with *any* of the values that are returned by the subquery.

For example, suppose you have an outer query containing the following WHERE clause:

```
where dateofbirth < any
<subquery>...>
```

This WHERE clause specifies that `DateofBirth` (the operand) should be less than *any* (the comparison operator) of the values returned by the subquery.

The following chart shows the effect of using ANY with these common comparison operators: greater than (>), less than (<) and equal to (=).

| Comparison Operator with ANY | Outer Query Selects... | Example |
|---|---|---|
| > ANY | values that are *greater than any* value returned by the subquery | If the subquery returns the values 20, 30, 40, then the outer query selects all values that are > 20 (the lowest value that was returned by the subquery). |
| < ANY | values that are *less than any* value returned by the subquery | If the subquery returns the values 20, 30, 40, then the outer query selects all values that are < 40 (the highest value that was returned by the subquery). |
| = ANY | values that are *equal to any* value returned by the subquery | If the subquery returns the values 20, 30, 40, the outer query selects all values that are = 20 or = 30 or = 40. |

Instead of using the ANY operator with a subquery, there are some SAS functions that you can use to achieve the same result with greater efficiency. Instead of > ANY, use the MIN function in the subquery. Instead of < ANY, use the MAX function in the subquery.