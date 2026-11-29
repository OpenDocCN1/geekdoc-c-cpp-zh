SalesDate and Channel fields in the rows area of the crosstab. The columns area still has the state, with each state listed in a separate column.

Notice that we see a NULL value for retail sales for VT on 4/1/2017. This explicitly tells us that we had no such sales. This is a vast improvement over the traditional display of data, where it is more difficult to determine that fact.

Also note that the order of fields in the mainquery SELECT is significant. In the query, we have SalesDate listed before Channel. This caused the SalesDate column to appear to the left of the Channel column. We could have easily switched the order of those two columns, as in the following:

```
```sql
SELECT * FROM
[SELECT Channel, SalesDate, State, SalesAmount FROM SalesSummary] AS mainquery
PIVOT (SUM(SalesAmount) FOR State IN ([NY], [VT])) AS pivotquery
ORDER BY Channel
```
```

We also modified the column specified in the ORDER BY clause. The resulting output is:

| Channel | SalesDate | NY | VT |
|---|---|---|---|
| Internet | 2017-04-01 | 50 | 120 |
| Internet | 2017-04-02 | 520 | 130 |
| Retail | 2017-04-01 | 30 | NULL |
| Retail | 2017-04-02 | 380 | 90 |

As you can see, the resulting output is somewhat different but has the same information.

Once you have more than two data elements in a crosstab query, there are many ways to arrange the data. For example, we could have chosen to put the Channel in the columns area rather than the State. This would look like:

| SalesDate | State | Internet | Retail |
|---|---|---|---|
| 2017-04-01 | NY | 50 | 30 |
| 2017-04-01 | VT | 120 | NULL |
| 2017-04-02 | NY | 520 | 380 |
| 2017-04-02 | VT | 130 | 90 |

The statement that produces this layout is:

```
```sql
SELECT * FROM
[SELECT SalesDate, State, Channel, SalesAmount FROM SalesSummary] AS mainquery
PIVOT (SUM(SalesAmount) FOR Channel IN ([Internet], [Retail])) AS pivotquery
ORDER BY SalesDate
```
```

The main change in this query is that we've specified Channel values in the pivotquery portion of the statement. This causes the Channel values, Internet and Retail, to be broken out as separate columns in the display.