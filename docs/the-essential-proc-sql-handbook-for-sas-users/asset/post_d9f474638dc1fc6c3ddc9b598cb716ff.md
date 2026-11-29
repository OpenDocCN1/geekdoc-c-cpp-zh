
When other operators such as `<, >, GE, and LE` are combined with ANY, the same comparison of values occurs. For example, each value for the column in the outer query would be checked against the value of every row in the subquery result set to determine if there is at least one value greater than or less than the current outer query value.

## ALL operator

If a criterion is built on an ALL operator, the test must evaluate to TRUE for all values in the subquery result set. The value to the left of the operator is compared to the list of values returned by the subquery evaluating to TRUE or FALSE. If every comparison evaluates to TRUE, the row passes to the result set; otherwise processing continues to the next value in the outer query.

The next example shows a query using the ALL quantitative test. In this query, we are seeking the highest total sale value in the *orders* table. Each totalsale value in the *orders* table is checked against all of the totalsale values in the same table retrieved by the subquery. Only the highest total sale value evaluates to TRUE when compared to every value in the *orders* table.

```sas
libname bluesky "C:\mydata\bluesky bookstore";

SELECT clientno, totalsale, quantity
FROM bluesky.orders
WHERE orders.totsale >= ALL (SELECT totalsale
FROM bluesky.orders);
```

| clientNo | totalsale | quantity |
|:---------:|:---------:|:--------:|
| 3007 | 225000 | 5000 |

> **Caution:** If `> ALL` instead of `>= ALL` were used in the above example, no rows would be retrieved. To be greater than the entire list of column values retrieved by the subquery would require a value that is not in the *orders* table. With the `>=` operator, we select the value from the *orders* table that is greater than all of the other values.

The ALL operator can also be used with the NOT keyword. The next example presents a query that seeks to report only those clients who do not have a matching entry in the *orders* table. If you recall, during the processing of the ANY and ALL quantitative tests, each value from the outer query is compared to every value from the inner query and evaluates to TRUE or FALSE. Therefore, if the ALL operator is used, only client 1001 evaluates to TRUE because this client did not place an order during the specified period.

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT client.clientno, address.email
FROM bluesky.address, bluesky.client
WHERE client.clientno NE ALL (SELECT clientno
                              FROM bluesky.orders
                              WHERE ord_date BETWEEN '01JAN2004'D
                                   AND '30APR2004'D)
      AND address.clientno = client.clientno;
```

| clientno | email |
|---|---|
| 1001 | eagleton@usa.com |

**Tip:** I prefer to use a NOT IN operator rather than a NE ALL operator. I find it more intuitive to ask the question “Is it not in the list?” rather than “Is it not equal to any value in the list?”

## Putting it all together

The next example combines many of the concepts covered in this chapter. The query generates a report outlining order details for above-average book quantities ordered by universities located in the United States. Both FROM-ON and WHERE clause joins are used here. The FROM-ON clause join is used in the outer query and a WHERE clause join is used in the third subquery.

The order quantity for each university order is compared against the average order quantity for that client using a correlated subquery. This subquery uses another subquery to generate a list of university clients located in the United States. Client numbers for clients in the United States are compared against those with company names that include “university” using an INTERSECT set operator. The client numbers in the *orders* table are then compared against the list of client numbers returned by the innermost subquery using the =ANY operator.

A second subquery is used to limit the rows reported in the outer query to the appropriate clients. The subquery includes an inner join between the *client* and *address* tables to determine the university clients in the United States.

**Tip:** The INTERSECT and JOIN operations included in the subqueries can be used interchangeably. The same is true for the =ANY and IN operators.

```sas
libname bluesky "C:\mydata\bluesky bookstore";

title1 'Above-average orders by Universities in the United States';

SELECT c.company AS university "University" format=$25.,
     count(invoice) "Number of Invoices",
     count(prodcode) "Book titles ordered",
     max(quantity) "Maximum Quantity" format=comma8.,
     min(quantity) "Minimum Quantity" format=comma8.,
     max(totsale) AS maxsale "Maximum Sale Total" format=dollar10.2,
     min(totsale) "Minimum Sale Total" format=dollar10.2
FROM    bluesky.orders ord1 JOIN bluesky.client c
ON      ord1.clientno = c.clientno
WHERE   quantity GE
        (SELECT avg(round(quantity))
         FROM    bluesky.orders ord2
         WHERE   ord2.clientno =ANY (SELECT clientno
                                     FROM    bluesky.address
                                     WHERE   country = 'USA'
                                     INTERSECT
                                     SELECT clientno
                                     FROM    bluesky.client
                                     WHERE   company LIKE
                                             '%university%'
                                    )
         AND     ord2.clientno = ord1.clientno)
        AND     ord1.clientno IN (SELECT address.clientno
                                  FROM    bluesky.address, bluesky.client
                                  WHERE   country = 'USA'
                                        AND address.clientno = client.clientno
                                        AND company LIKE '%university%'
                                 )
GROUP BY university
ORDER BY maxsale;
```

# Above-average orders by Universities in the United States

| University | Number of invoices | Book titles ordered | Maximum Quantity | Minimum Quantity | Maximum Sale Total | Minimum Sale Total |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| University of Texas | 2 | 2 | 1,000 | 600 | $34,500.00 | $20,700.00 |
| Chicago State University | 2 | 2 | 2,900 | 1,230 | $41,820.00 | $3,390.00 |

# Chapter 6

# Creating and Managing Tables and Views

- Why use tables and views? 266
- Creating tables 271
  - New table definition 272
  - Using an existing table structure 286
  - Using an existing table structure and data 287
- Creating views 292
  - Guidelines 293
  - USING clause 297
  - In-line views 299
- Effective use of indexes 302
  - Creating indexes 302
  - SQL optimizer 307
  - Maintaining indexes 325
- Modifying tables and views 331
  - ALTER statement 332
  - INSERT statement 348
  - UPDATE statement 362
- DELETE statement 368
- DROP statement 371
- Putting it all together 376

## Why use tables and views?

A table’s structure of formatted rows and columns is well-suited to a wide range of reporting needs. Tables are used within relational database systems to store data and can be referenced in SAS/ACCESS and the SQL Pass-Through facility. Within the SAS System, they may be constructed to accommodate data generated through a DATA step or a query in the SQL procedure.

Constraints may be imposed on one or more columns in a table. These constraints can be used to establish relationships between tables within an RDBMS or to check incoming data null values or uniqueness.

As seen in the previous chapters of this book, the SQL procedure can be used to simplify the data merging process through joins and set operations. Summary information is easily generated from data in one or more tables using the various SELECT statement clauses. However, the need for summary information often results in complex queries with many calculations, GROUP BY clauses, joins, and subqueries. Views store queries, eliminating the need to reconstruct the SELECT statement to retrieve up-to-date information.

The problem of merging summary statistics with records in one or more up-to-date sets is not uncommon. Often SAS users attempt to compare statistical measures against a value in a data set. In the next example, the check value is dependent on the total number of orders as well as a comparison of the order quantity against a percentage of the stock. The mean and sum values of the books are necessary because not all books have been ordered more than once.

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore";
PROC SUMMARY data=bluesky.orders nway;
class prodcode;
var quantity;
id quantity;
output out=bluesky.ord_stat n=nqtycnt mean=qtytmean sum=qtytsum;

PROC SORT data=bluesky.stock;
by prodcode;
```
