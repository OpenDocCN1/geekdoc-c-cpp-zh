```
```sql
SELECT
State,
Channel,
SUM(SalesAmount) AS 'Sales Amount'
FROM SalesSummary
GROUP BY State, Channel
ORDER BY State, Channel
```
```

The resulting output is:

| State | Channel | Sales Amount |
| --- | --- | --- |
| NY | Internet | 570 |
| NY | Retail | 410 |
| VT | Internet | 250 |
| VT | Retail | 90 |

So far, we've applied only a simple GROUP BY to obtain the aggregated sales amounts for each combination of state and channel. Now, let's say that we want to see subtotal and total rows, similar to what we did previously with the furniture inventory data. The problem we face is that there isn't a natural hierarchy between state and channel, as there was between category and subcategory. If we're using subtotals, there's no obvious way to indicate how the subtotals are to be calculated. In effect, we want to see subtotals for both state and channel, independent of each other.

To accomplish this, we'll use a new keyword, CUBE, similar to how we previously used ROLLUP. The following statement produces the desired result:

```
```sql
SELECT
State,
Channel,
SUM(SalesAmount) AS 'Sales Amount'
FROM SalesSummary
GROUP BY CUBE(State, Channel)
ORDER BY State, Channel
```
```

The output is:

| State | Channel | Sales Amount |
| --- | --- | --- |
| NULL | NULL | 1320 |
| NULL | Internet | 820 |
| NULL | Retail | 500 |
| NY | NULL | 980 |
| NY | Internet | 570 |
| NY | Retail | 410 |
| VT | NULL | 340 |
| VT | Internet | 250 |
| VT | Retail | 90 |