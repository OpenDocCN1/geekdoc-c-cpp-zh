
## Ranking Functions

In addition to the grouping techniques discussed previously in this chapter, SQL provides a number of special ranking functions that allow for the classification of rows by a method of sequential classification. There are four basic ranking functions:

- ROW_NUMBER
- RANK
- DENSE_RANK
- NTILE

The ROW_NUMBER function creates row numbers based on a specified order of another column or expression associated with the function. After the rows have been placed in the specified order, the generated row numbers will start with 1 and increase sequentially to 2, 3, 4, and so on. The ROW_NUMBER function requires no parameters.

The RANK function is the same as ROW_NUMBER except that if two or more rows have the same value for the specified column or expression, they are both given the same number. For example, if the second and third rows have the same value, the generated ranks will be 1, 2, 2, 4, and so on. Because the two rows with a value of 2 have the same value, SQL skips the number 3.

The DENSE_RANK function is the same as the RANK function except that it does not skip any numbers, even when there are duplicate values. In the preceding example, the dense rank would be 1, 2, 2, 3, and so on. The number 3 is not skipped.

Finally, the NTILE function allows for the generation of a percentile or any other ntile, based on the specified order of another column or expression. Unlike RANK, ROW_NUMBER, and DENSE_RANK, NTILE requires a parameter. For example, the function NTILE(100) will assign percentiles. Percentiles are a number from 1 to 100 that represents the relative rank of the value. However, any other number can be used as the argument for the function. Thus, the function NTILE(10) will create deciles, and NTILE(4) will produce quartiles.

Let’s illustrate ranking with a few examples, all based on the following table:

| StockSymbol | StockName | Exchange | PriceEarningsRatio |
|---|---|---|---|
| AAPL | Apple Inc | NASDAQ | 14 |
| AMZN | Amazon.com Inc | NASDAQ | 489 |
| DIS | The Walt Disney Company | NYSE | 21 |
| GE | General Electric Company | NYSE | 18 |
| GOOG | Alphabet Inc | NASDAQ | 30 |
| HSY | The Hershey Company | NYSE | 26 |
| KRFT | Kraft Foods Inc | NYSE | 12 |
| KO | The Coca-Cola Company | NYSE | 21 |
| MCD | McDonald's Corporation | NYSE | 18 |
| MMM | 3M Company | NYSE | 20 |
| MSFT | Microsoft Corporation | NASDAQ | 15 |
| ORCL | Oracle Corporation | NASDAQ | 17 |
| SBUX | Starbucks Corporation | NASDAQ | 357 |
| WBA | Walgreens Boots Alliance Inc | NYSE | 24 |
| WMT | Wal-Mart Stores Inc | NYSE | 15 |

This table lists some stocks, showing their symbol, their name, the exchange they trade on, and their price-earnings (PE) ratio. For example, Apple (AAPL) is traded on the NASDAQ and has a PE ratio of 14.

In this first example, we’ll sort all the rows by PE ratio and use the `ROW_NUMBER` function to generate a row number for each row. We want to sort the rows by PE from lowest to highest. We’re displaying low PE’s first, since a low PE is generally better than a high PE. A statement that accomplishes this is:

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

The output of this statement is:

| Row | Symbol | Name | Exchange | PE Ratio |
| --- | --- | --- | --- | --- |
| 1 | KRAFT | Kraft Foods Inc | NYSE | 12 |
| 2 | AAPL | Apple Inc | NASDAQ | 14 |
| 3 | MSFT | Microsoft Corporation | NASDAQ | 15 |
| 4 | WMT | Wal-Mart Stores Inc | NYSE | 15 |
| 5 | ORCL | Oracle Corporation | NASDAQ | 17 |
| 6 | GE | General Electric Company | NYSE | 18 |
| 7 | MCD | McDonald's Corporation | NYSE | 18 |
| 8 | MMM | 3M Company | NYSE | 20 |
| 9 | DIS | The Walt Disney Company | NYSE | 21 |
| 10 | KO | The Coca-Cola Company | NYSE | 21 |
| 11 | WBA | Walgreens Boots Alliance Inc | NYSE | 24 |
| 12 | HSY | The Hershey Company | NYSE | 26 |
| 13 | GOOG | Alphabet Inc | NASDAQ | 30 |
| 14 | SBUX | Starbucks Corporation | NASDAQ | 357 |
| 15 | AMZN | Amazon.com Inc | NASDAQ | 489 |

Let’s examine how this works. First, note that there are no selection criteria or grouping in this statement. Besides the `columnlist`, there is only a `FROM` clause and an `ORDER BY` clause. The `ORDER BY` clause (the last line of the statement) is necessary to list the rows in the desired order, by PE ratio. The main bit of complexity in this statement is the first item in the `columnlist`, which uses the `ROW_NUMBER` ranking function. Note that this value includes an `OVER` keyword as well as another `ORDER BY` in parentheses. The general format for a `columnlist` element that includes a ranking function is:

`Rank_Function() OVER (ORDER BY expression [ASC|DESC])`

The *Rank_Function* can be any of the four functions mentioned previously. The keyword OVER is required. Its purpose is to designate how the rank function is to be applied. The *expression* in the parentheses indicates the column or expression on which the ranking is to be applied. The ORDER BY keyword indicates that this expression is to be evaluated, in either an ascending or descending order. If the order is to be ascending, then the ASC keyword isn't necessary.

In our example, we're assigning a row number based on an evaluation of the PriceEarningsRatio column. The values of PriceEarningsRatio are evaluated in an ascending order. The first row, for Kraft Foods, is given a row number of 1 because it is first in the sequence. Note that the ROW_NUMBER function only assigns the row number. We still need the ORDER BY clause in the SELECT statement to actually display the output in the desired sequence.

To illustrate the use of the RANK and DENSE_RANK functions, we'll add them as columns to the previous statement. We won't bother to display the stock name or exchange. The new statement is:

```sql
SELECT
ROW_NUMBER() OVER (ORDER BY PriceEarningsRatio) AS 'Row',
RANK() OVER (ORDER BY PriceEarningsRatio) AS 'Rank',
DENSE_RANK() OVER (ORDER BY PriceEarningsRatio) AS 'Dense Rank',
StockSymbol AS 'Symbol',
PriceEarningsRatio AS 'PE Ratio'
FROM Stocks
ORDER BY PriceEarningsRatio
```

The output is:

| Row | Rank | Dense Rank | Symbol | PE Ratio |
|---:|---:|---:|---|---:|
| 1 | 1 | 1 | KRAFT | 12 |
| 2 | 2 | 2 | AAPL | 14 |
| 3 | 3 | 3 | MSFT | 15 |
| 4 | 3 | 3 | WMT | 15 |
| 5 | 5 | 4 | ORCL | 17 |
| 6 | 6 | 5 | GE | 18 |
| 7 | 6 | 5 | MCD | 18 |
| 8 | 8 | 6 | MMM | 20 |
| 9 | 9 | 7 | DIS | 21 |
| 10 | 9 | 7 | KO | 21 |
| 11 | 11 | 8 | WBA | 24 |
| 12 | 12 | 9 | HSY | 26 |
| 13 | 13 | 10 | GOOG | 30 |
| 14 | 14 | 11 | SBUX | 357 |
| 15 | 15 | 12 | AMZN | 489 |

In this example, MSFT and WMT have the same PE. As a result, they are given the same value for RANK and for DENSE_RANK. The difference is in the values assigned to subsequent rows. For RANK, the next row after MSFT and WMT, ORCL, skips a number and is given a value of 5. For DENSE_RANK, no numbers are skipped, and ORCL is given a value of 4.

Moving on to the NTILE function, we'll offer examples of NTILE(4) and NTILE(10). As mentioned, the NTILE ranks the rows in a specified sequence, and then assigns them to a group. In the case of NTILE(4), the data is divided into four groups. This is commonly referred to as *quartiles*. NTILE(10) divides the data into ten groups, otherwise known as *deciles*. To illustrate, the following statement ranks the stocks by PE ratio and displays NTILE(4) and NTILE(10):

```sql
SELECT
NTILE(4) OVER (ORDER BY PriceEarningsRatio) AS 'Quartile',
NTILE(10) OVER (ORDER BY PriceEarningsRatio) AS 'Decile',
StockSymbol AS 'Symbol',
PriceEarningsRatio AS 'PE Ratio'
FROM Stocks
ORDER BY PriceEarningsRatio
```

The resulting output is:

| Quartile | Decile | Symbol | PE Ratio |
|---|---|---|---|
| 1 | 1 | KRAFT | 12 |
| 1 | 1 | AAPL | 14 |
| 1 | 2 | MSFT | 15 |
| 1 | 2 | WMT | 15 |
| 2 | 3 | ORCL | 17 |
| 2 | 3 | GE | 18 |
| 2 | 4 | MCD | 18 |
| 2 | 4 | MMM | 20 |
| 3 | 5 | DIS | 21 |
| 3 | 5 | KO | 21 |
| 3 | 6 | WBA | 24 |
| 3 | 7 | HSY | 26 |
| 4 | 8 | GOOG | 30 |
| 4 | 9 | SBUX | 357 |
| 4 | 10 | AMZN | 489 |

The Quartile column divides the data into four groups, based on a ranking of the PE ratio. As seen, rows 1 to 4 fall in the top quartile, rows 5 to 8 in the second quartile, and so on. The Decile column divides the data into ten groups in a similar manner. With larger data sets, it would be common to include an NTILE(100) function to divide the data into 100 groups. Each of these 100 groups is commonly referred to as a *percentile*.

> > **Database Differences: MySQL**
> >
> > Unlike Microsoft SQL Server and Oracle, MySQL doesn't provide the OVER keyword or the ranking functions discussed in this section. Likewise, it doesn't provide the PARTITION BY keyword discussed in the following section.
