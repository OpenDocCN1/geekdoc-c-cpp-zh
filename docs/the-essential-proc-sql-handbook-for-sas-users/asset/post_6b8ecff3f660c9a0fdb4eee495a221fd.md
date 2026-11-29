
### Above-average orders for US Customers

Based on average for all US customers

| Client | Invoice# | Date | Quantity | Sale Total |
|:-------|:---------|:-----|:---------|:-----------|
| 2010 | 031020-01 | 20OCT03 | 2,900 | $3,390.00 |
| 1001 | 030906-01 | 06SEP03 | 1,000 | $34,500.00 |
| 2010 | 040412-01 | 12APR04 | 1,230 | $41,820.00 |

## Existence tests

![](img/7f8c1489153dfbbd285318e55a852e80_260_0.png)

**General form:**

**WHERE** `<table|.alias>.<column|expression EXISTS | NOT EXISTS (SUBQUERY EXPRESSION)` <LOGICAL OPERATOR condition...>

**HAVING** `<table|.alias>.<expression EXISTS | NOT EXISTS (SUBQUERY EXPRESSION)` <LOGICAL OPERATOR condition...>

A special operator, EXISTS is available for use with subqueries. The EXISTS operator evaluates the subquery to its right as **TRUE** or **FALSE** based on whether any rows are retrieved by the subquery. The subquery itself does not return any values to the outer query. Instead, the retrieval of a single by the subquery causes the subquery to evaluate to TRUE and allows the outer query to be processed.

**Tip**: An EXISTS or NOT EXISTS test can only evaluate to TRUE or FALSE. It is not possible for a result of NULL to occur.

The next example shows an example of a simple subquery using an EXISTS operator. Notice that the EXISTS operator is not preceded by a column or expression. The WHERE clause evaluates to TRUE if results are returned by the subquery. In this example, the title, ISBN, and prodcode for all rows in the *stock* table would be reported if a single order of more than 300 copies of a book priced at less than $50 was received.

```
LIBNAME bluesky "C:\mdata\bluesky bookstore";
SELECT title, isbn, prodcode
FROM bluesky.stock
WHERE exists (SELECT *
FROM bluesky.orders
WHERE totalsale le 15000 and quantity > 300);
```

**Tip**: If a subquery appears to the right of an EXISTS operator, a column of values is not returned by the subquery. Rather, the retrieval of at least one row by the subquery causes the existence test to evaluate to TRUE. As a result, the choice of column name(s) in the SELECT statement is arbitrary and an asterisk may be included instead.

A correlated subquery operates in a similar fashion when coupled with an EXISTS operator; however, there is one distinction. The product code (prodcode) from each row of the stock table is checked to determine whether a row with a corresponding product code exists or was retrieved from the inner query. Only those rows with product codes that exist in the subquery result set are reported.

The next example shows a correlated subquery and an EXISTS operator. The query is the same as the one presented in the previous example except that an additional WHERE clause criterion linking the outer and inner queries has been added. This correlation or link causes the existence test to be evaluated for each product code in the stock table. Only the four rows with corresponding product code values that meet the criteria set out in the subquery evaluate to TRUE and are included in the report.

```
LIBNAME bluesky "C:\mdata\bluesky bookstore";
TITLE1 'Books less than $50 that sold more than 100 copies';
SELECT title, isbn, prodcode
FROM bluesky.stock
WHERE exists (SELECT *
FROM bluesky.orders
WHERE totalsale le 5000 and quantity > 100
and orders.prodcode = stock.prodcode);
```

Books less than $50 that sold more than 100 copies

| title | isbn | prod<br>code |
|---|---|---|
| Decorative Arts | 1-7890-1072-1 | 300678 |
| The Ultimate Philosophy | 1-7890-2878-7 | 300456 |
| The Underground Economy | 1-7890-5477-x | 300680 |
| Start a Business Using a Computer | 1-7890-5634-9 | 500238 |
| Women Writers | 1-7890-3468-x | 600780 |
| The Maestro | 1-7890-3007-2 | 600125 |

An alternative to the existence test is a nonexistence test which is achieved through the addition of a NOT keyword. The outer query can only retrieve rows if the subquery evaluates to FALSE.

The next example includes the same subquery as presented in the previous example, except that the NOT keyword has been added. This query does not retrieve any rows from the stock table because the subquery evaluates to TRUE. Put another way, there are rows in the orders table for which the WHERE clause criterion is TRUE. The existence of rows means that the test for nonexistence fails, and so none of the rows in the stock table can be retrieved by the outer query.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT  title, isbn, prodcode
FROM    bluesky.stock
WHERE   not exists (SELECT *
        FROM    bluesky.orders
        WHERE   sale le 15000 and quantity > 100);
```

## SAS log:

> NOTE: No rows were selected.

If a correlated subquery is used instead, the results are very different. In the next example a WHERE clause has been added to the subquery, linking or correlating the inner and outer queries. As a result, each row in the stock table is checked to determine if a row with corresponding product code exists in the subquery. Only the lack of a corresponding row in the subquery causes the test for nonexistence to pass. In this example, all rows from the *stock* table except the four shown in the example will pass the nonexistence test.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT   title, isbn, prodcode
FROM     bluesky.stock
WHERE    not exists (SELECT    *
                    FROM         bluesky.orders
                    WHERE    totalsale le 15000 and quantity > 100
                    AND      stock.prodcode = orders.prodcode);
```

| title | ISBN | prod Code |
|---|---|---|
| Democracy in America | 1-7890-1256-2 | 300289 |
| The Art of Computer Programming | 1-7890-1209-0 | 500120 |
| Introduction to Computer Science | 1-7890-3473-6 | 500890 |
| Computer: Beginners Guide | 1-7890-2829-9 | 500500 |
| Engineering Infrastructure Modeling | 1-7890-3245-8 | 200345 |
| Space Sciences | 1-7890-1290-2 | 200145 |
| Managing Water Resources | 1-7890-5698-5 | 200678 |
| Materials Science | 1-7890-1267-8 | 200507 |
| Risks in Life - & Gain or Loss? | 1-7890-4578-9 | 600123 |
| Greece and Beyond | 1-7890-2390-4 | 600451 |
| Mountaineering Skills | 1-7890-3278-4 | 600489 |
| The 10% Solution | 1-7890-4578-9 | 400457 |
| Medications and Maintenance | 1-7890-3467-1 | 400345 |
| Unconventional Treatments | 1-7890-7893-8 | 400102 |
| National Library of Medicine | 1-7890-3479-5 | 400178 |
| Book of Science and Nature | 1-7890-4567-3 | 100890 |
| Free Thinking in Mathematics | 1-7890-3478-7 | 100601 |
| Science and Technology | 1-7890-1280-5 | 100406 |

**Tip**: An asterisk can also be used in the SELECT clause of a subquery that is combined with the NOT EXISTS operator.

The next example shows a SELECT statement that uses the NOT EXISTS operator to determine if there are any customers who have not placed an order between the dates shown. The inner and outer subqueries are related or correlated by the client number criteria in the WHERE clause of the subquery. The subquery still checks for the existence of orders in the orders table between the two dates. However, now the test for nonexistence is checked for each client number. As a result, each client who does not place an order between the indicated dates is assigned a FALSE result and passes the nonexistence test.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
TITLE1 'Clients who did not order books';
TITLE2 'Between January 1, 2004 and April 30, 2004';
SELECT    client.clientno, address.email
FROM      bluesky.address, bluesky.client
WHERE     not exists (SELECT *
                      FROM   bluesky.orders
                      WHERE  ord_date between '01JAN2004'D and
                             '30APR2004'D
                      AND  orders.clientno = client.clientno)
          AND address.clientno = client.clientno;
```

Clients who did not order books
Between January 1, 2004 and April 30, 2004

| clientno | email              |
|----------|--------------------|
| 1001     | eagleton@usa.com   |

**Tip**: Criteria built on either the EXISTS and NOT EXISTS operator can be part of a WHERE clause that includes other criteria.

The next figure gives a graphical representation of the processing of an EXISTS or NOT EXISTS test when a correlated subquery is used. The correlated subquery is processed first and retrieves a set of values. Next the outer query checks for the existence/nonexistence of a row in the subquery result set for each client number.
