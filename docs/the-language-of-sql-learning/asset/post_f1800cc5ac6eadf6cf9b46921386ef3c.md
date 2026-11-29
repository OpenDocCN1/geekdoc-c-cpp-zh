
## Partitions

A useful variation on how the ranking functions discussed in the previous section can be used is the ability to divide data into *partitions* prior to the application of the ranking function. We indicated previously that the general format for a *columnlist* element that includes a ranking function is:

```sql
Rank_Function() OVER (ORDER BY expression [[ASC]|DESC])
```

The partitioning of data involves the PARTITION BY keyword. With partitioning, the general format for a *columnlist* element that includes a ranking function is:

```sql
Rank_Function() OVER (PARTITION BY expression_1
ORDER BY expression_2 [[ASC]|DESC])
```

In the previous examples, we had ignored the value of the Exchange column. With partitioning, we have the ability to separate, or *partition*, our data into two separate groups, based on the value of the Exchange column, which is either NYSE or NASDAQ. After the data is separated, the ranking functions are applied as seen previously.

To illustrate, let's revise the first query of the previous section that used the ROW_NUMBER function to rank the data, assigning a row number to each row based on the PE ratio. The original SQL statement was:

```sql
SELECT
ROW_NUMBER() OVER (ORDER BY PriceEarningsRatio) AS 'Row',
StockSymbol AS 'Symbol',
StockName AS 'Name',
Exchange AS 'Exchange',
PriceEarningsRatio AS 'PE Ratio'
FROM Stocks
ORDER BY PriceEarningsRatio
```

In our revision, we'll add the PARTITION BY keyword to the *columnlist* element with the ROW_NUMBER function. We'll also rearrange the order of the columns and the ORDER BY clause so that the data appears in a more comprehensible layout. The new statement is:

```sql
SELECT
Exchange AS 'Exchange',
ROW_NUMBER() OVER (PARTITION BY Exchange ORDER BY PriceEarningsRatio)
AS 'Exchange Rank',
StockSymbol AS 'Symbol',
StockName AS 'Name',
PriceEarningsRatio AS 'PE Ratio'
FROM Stocks
ORDER BY Exchange, PriceEarningsRatio
```

The result is:

| Exchange | Exchange Rank | Symbol | PE Ratio |
| :--- | :--- | :--- | :--- |
| NASDAQ | 1 | AAPL | 14 |
| NASDAQ | 2 | MSFT | 15 |
| NASDAQ | 3 | ORCL | 17 |
| NASDAQ | 4 | GOOG | 30 |
| NASDAQ | 5 | SBUX | 357 |
| NASDAQ | 6 | AMZN | 489 |
| NYSE | 1 | KRFT | 12 |
| NYSE | 2 | WMT | 15 |
| NYSE | 3 | GE | 18 |
| NYSE | 4 | MCD | 18 |
| NYSE | 5 | MMM | 20 |
| NYSE | 6 | DIS | 21 |
| NYSE | 7 | KO | 21 |
| NYSE | 8 | WBA | 24 |
| NYSE | 9 | HSY | 26 |

Notice that we changed the column alias for the ROW_NUMBER function from “Row” to “Exchange Rank”. This was done because we now have two sets of data. It wouldn’t make sense to refer to this column as a row number, because we have two sequential sets of numbers. Note that the ORDER BY clause must correspond to the PARTITION BY and RANKING BY expressions in the ranking function. If the data is partitioned and ranked in one way and sorted in another way, the results might be difficult to comprehend.

Remember that partitions are not the same as the GROUP BY clause seen earlier in this chapter. The usual purpose of a GROUP BY clause is to group data and then to apply aggregation functions to each of the groups. For example, one might wish to group by the Exchange column and then obtain the average PE for each of the groups. This would provide the average PE for both the NASDAQ and NYSE exchanges. In contrast, the concept of partitioning keeps the detailed data intact. Partitions are created merely to apply a ranking to individual rows within each partition. Although data is divided into groups for purposes of ranking, the details are maintained, and there is no aggregation involved.

The preceding example illustrated the use of partitions with the ROW_NUMBER ranking function. The application of partitions to the other three ranking functions working in an identical manner. For example, if we wanted to partition the data based on the Exchange, and then show the quartile for each partition, the statement would be:

```sql
SELECT
Exchange AS 'Exchange',
NTILE(4) OVER (PARTITION BY Exchange ORDER BY PriceEarningsRatio)
AS 'Quartile',
StockSymbol AS 'Symbol',
PriceEarningsRatio AS 'PE Ratio'
FROM StockRankings
ORDER BY Exchange, PriceEarningsRatio
```

The output for this statement is:

| Exchange | Quartile | Symbol | PE Ratio |
|---|---|---|---|
| NASDAQ | 1 | AAPL | 14 |
| NASDAQ | 1 | MSFT | 15 |
| NASDAQ | 2 | ORCL | 17 |
| NASDAQ | 2 | GOOG | 30 |
| NASDAQ | 3 | SBUX | 357 |
| NASDAQ | 4 | AMZN | 489 |
| NYSE | 1 | KRFT | 12 |
| NYSE | 1 | WMT | 15 |
| NYSE | 1 | GE | 18 |
| NYSE | 2 | MCD | 18 |
| NYSE | 2 | MMM | 20 |
| NYSE | 3 | DIS | 21 |
| NYSE | 3 | KO | 21 |
| NYSE | 4 | WBA | 24 |
| NYSE | 4 | HSY | 26 |

As expected, the data now shows a ranking of rows by quartile, for both NASDAQ and NYSE stocks.

The examples of ranking functions and partitions given thus far are interesting, but a much more useful application of these techniques will be seen in Chapter 14, “Subqueries.” The ability to divide data into partitions and then apply a ranking to each partition means that we can specify a top n type of selection for each partition in a data set. For example, say that we want to select the largest order for each customer. We can partition the data by customer number, and then rank each row by the order amount. Ultimately, we want to select only one order per customer. This can be done by including a line such as the following in the query:

```sql
ROW_NUMBER() OVER
(PARTITION BY CustomerNumber ORDER BY OrderAmount) AS TheRow
```

This would have the effect of creating a calculated field named TheRow that ranks the orders for each customer by OrderAmount. The order with the highest value would be assigned a value of 1. As you’ll see in Chapter 14, it is then possible to select from the results of the initial query, selecting only those rows where TheRow equals 1. This would give us the largest order for each customer. This technique can be applied in many similar situations. For example, we might want to see the most recent order for each customer or perhaps the most profitable customer in each city.

## Looking Ahead

In this chapter, we covered several forms of aggregation, beginning with the simplest—that of eliminating duplicates. We then introduced a number of aggregate functions, which are a different class of functions from the scalar functions seen in Chapter 4. The real power of aggregate functions becomes apparent when they are used in conjunction with the GROUP BY keyword, which allows for the separation of data into groups. We also looked at the use of the HAVING clause, which allows you to apply group-level selection criteria to values in aggregate functions.

We closed this chapter with two additional topics related to summation. The use of CASE expressions in the GROUP BY and HAVING clauses allows you to apply conditional logic grouping and group selection criteria. Finally, we covered ranking functions and partitioning, which are useful ways of organizing detailed data. Through the use of the PARTITION BY keyword, data can be separated into groups in conjunction with the ranking functions.

Our next chapter, on subtotals and crosstabs, offers additional formatting options for aggregated values. Subtotals allow you to add summarized information to a presentation of detailed data. Crosstabs offer a new method of laying out data in a format that is more conducive to a clear display of aggregated data.

## 10 Subtotals and Crosstabs

### Keywords Introduced

- ROLLUP · GROUPING · CUBE · PIVOT · FOR

The previous chapter provided numerous ways to add aggregation to a query. We now want to extend that discussion to cover the additional option of providing subtotals. When we aggregate data, we’re also removing the detailed data that lies below the summarized totals. The whole point of aggregation is to replace detailed data with a summarization. However, users sometimes want to see the detailed data, along with an occasional summary. This is where subtotals come in. Subtotals are typically provided via extra rows added in with the detailed data that summarize key columns.

A second topic we’ll cover in this chapter has to do with how summarized data is displayed to the user. In the previous chapter, data was grouped together and then displayed to the user. Each row of data indicates the values being grouped, along with the summarized values. This is usually an adequate way of displaying data. But sometimes users prefer data in a crosstab format. The crosstab format is one in which groups are broken out into multiple columns. This has the effect of reducing the number of rows a user needs to look through. Crosstab layouts are typically employed by many reporting tools. A prime example of a crosstab layout is the Excel pivot table, which allows you to lay out data in both rows and columns. In this chapter, we’ll show how to create this effect with a SQL command.
