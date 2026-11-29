
| Function | Description | General Form |
|---|---|---|
| INPUT | Character to numeric conversion | INPUT(character variable, informat) |
| PUT | Numeric to character conversion | PUT(numeric variable, format) |

Another potential problem arises when null values are passed to a second function. In many cases, a null value will still allow the function to be evaluated without the generation of error messages. Consider this example that we examined earlier in this chapter.

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT state, length(state) as length
FROM bluesky.address;
```

![](img/7f8c1489153dfbbd285318e55a852e80_158_0.png)

In this case, a value of 1 is returned when the LENGTH function is evaluated for null values contained in the state column of the client table. In other functions such as the AVG, SUM, and MAX, null values are excluded from the calculation.

Without knowledge of the null values in a table, it can be difficult to determine whether the reported results are correct. This is especially true if a complex set of nested functions is incorporated into the SELECT statement. It is not feasible to check each value to ensure it is correct when retrieving a large number of rows from a table. Consider the following suggestions:

- Write a query that checks for null values in table columns that are to be used as arguments before applying the functions.
- Print the contents of each column used as an argument in the nested function query. After you have checked the results, you can rerun the query without the extra columns.
- Determine the range of values that should be returned by the nested function.

## Special single functions

### Coalesce function

The SAS COALESCE function is unique to the SAS SQL procedure. The COALESCE function returns the first nonmissing value found in a column that is included in its argument list. It accepts any number of columns or expressions as arguments, but each must be of the same data type. It has the following general form:

```sql
SELECT COALESCE(<font color="#0000ff">argument1</font>, <font color="#0000ff">argument2</font>...<font color="#0000ff">argument3</font>...)
```

The next example shows a COALESCE function applied to several columns in the *address* table.

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT city "City", state "State", country "Country",
     coalesce(city, state, country) "Coalesce result"
FROM   bluesky.address;
```

| City | State | Country | Coalesce result |
|---|---|---|---|
| Austin | TX | USA | Austin |
| Chicago | IL | USA | Chicago |
| Cambridge | | UK | Cambridge |
| Singapore | | Singapore | Singapore |
| Adelaide | | Australia | Adelaide |
| Berlin | | Germany | Berlin |
| Paris | | France | Paris |
| Vancouver | BC | Canada | Vancouver |

**Tip:** If all of the column or expression values are SAS missing values, the COALESCE function returns a null or missing value.

The COALESCE function can be invaluable when trying to merge nonmissing values collected from a variety of sources into a single column. For example, in a data warehouse your client information may be derived from more than one source or table. The COALESCE function used in conjunction with table joins can be used to retrieve the information from the sources using a priority source condition.

In the next example the COALESCE function is used to retrieve the earliest order date for each client. Orders placed with the Bluesky Publishing Company over a two-year period prior to January 1, 2003, have been stored in a separate table called *order_2001_2002*. The current orders table includes orders placed by both new and existing clients. If we want to report the earliest order date for each client, the tables must be joined. The COALESCE function is used to pull the first nonmissing value from the orders tables. If the client is in both tables, the earlier *order_2001_2002* table takes precedence.

> **Tip:** More information on joins is included in Chapter 5, “Working with Two or More Tables.”

```sql
LIBNAME bluesky "C:/mydata/bluesky bookstore";

SELECT  coalesce(order_2001_2002.clientno, orders.clientno) as
        combine "Clients",
        coalesce(min(order_2001_2002.ord_date),
        min(orders.ord_date)) format=date9. "Earliest order date"
FROM    bluesky.order_2001_2002 FULL JOIN bluesky.orders
ON      orders.clientno = order_2001_2002.clientno
```

| Clients | Earliest order date |
|---|---|
| 1001 | 05JAN2001 |
| 2010 | 20OCT2003 |
| 3007 | 28FEB2002 |
| 4008 | 15MAR2003 |
| 5005 | 13JUL2002 |
| 6090 | 20APR2001 |
| 7008 | 16JAN2001 |
| 8003 | 09MAR2001 |

The COALESCE function allows you to set the priority for a variable that is available from more than one table. The tables are joined and the columns listed as arguments to the COALESCE function are in the order of precedence. This can be an invaluable tool when working with a data warehouse.

## Summary functions

A summary function generates a single value. It uses all of the values retrieved for the argument from rows in the table that meets the selection criteria set out in the WHERE clause. If the DISTINCT keyword is added to the argument, only unique column values from rows meeting the selection criteria are included in the evaluation of the summary function. The SELECT statement in the next example illustrates the use of the DISTINCT keyword with the COUNT function. Notice that the DISTINCT keyword can be applied to different function arguments.

The argument of a summary function can be a single column, expression, or a single function. In addition, the DISTINCT keyword can be added to eliminate duplicate values of the argument.

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT count(distinct category) "Count of unique categories",
       count(distinct auth_lst) "Count of unique author names",
       count(prodcde) "Count of number of products"
FROM   bluesky.stock;
```

| Count of unique categories | Count of unique author names | Count of number of products |
|---|---|---|
| 6 | 30 | 30 |

When a summary function is used together with a GROUP BY clause in an SQL query, a function result is generated for each group defined by the GROUP BY clause. In the next example a MIN and MAX price for each book category is generated using the GROUP BY clause.

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT category "Category",
       min(price) "Minimum Price" format= comma10.2,
       max(price) "Maximum Price" format= comma10.2
FROM   bluesky.stock
GROUP BY category;
```

| Category | Minimum Price | Maximum Price |
|---|---|---|
| arts | 9.50 | 36.00 |
| computer | 22.25 | 34.50 |
| engineering | 45.00 | 74.50 |
| general | 5.50 | 14.30 |
| medicine | 34.00 | 86.00 |
| science | 15.00 | 69.00 |

A summary function cannot be referenced in a WHERE clause; a WHERE clause may only limit the rows used in the calculation of a summary function. PROC SQL will incorporate the argument values from all rows that meet the criteria set out in the WHERE clause before it evaluates the summary function. The code in the next example repeats the previous SQL query in the above output with the addition of a WHERE clause that limits the scope of the query. Notice that the MIN function results are different for the arts and science categories and the general category is excluded.

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT category "Category",
       min(price) "Minimum Price" format =comma10.2,
       max(price) "Maximum Price" format= comma10.2
FROM   bluesky.stock
WHERE  price > 15
GROUP BY category;
```

| Category | Minimum Price | Maximum Price |
|---|---|---|
| arts | 16.95 | 36.00 |
| computer | 22.25 | 34.50 |
| engineering | 45.00 | 74.50 |
| medicine | 34.00 | 86.00 |
| science | 18.00 | 69.00 |

Although summary functions cannot be used in a WHERE clause in a SELECT statement, they can appear in a WHERE clause criterion built on a subquery. The next example shows a simple example of a summary function within a subquery in a WHERE clause. In this example, only those books that are priced higher than the average price for all books sold by Bluesky Publishing are passed to the summary functions.

```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT category "Category",
       min(price) "Minimum Price" format= comma10.2,
       max(price) "Maximum Price" format= comma10.2
FROM bluesky.stock
WHERE price > (SELECT mean(price)
               FROM bluesky.stock)
GROUP BY category;
```

| Category | Minimum Price | Maximum Price |
|---|---|---|
| engineering | 45.00 | 74.50 |
| medicine | 43.75 | 86.00 |
| science | 65.00 | 69.00 |

**Tip:** Subqueries are SELECT statements within other SELECT statements. They are often used to retrieve single or multiple values that become part of WHERE criteria. Subqueries are covered in detail in Chapter 5, “Working with Two or More Tables.”

In order to apply a criterion to a summary function result, you must use a HAVING clause. The full function can be repeated in the HAVING clause, but the use of an alias can simplify the clause. The next example repeats the SQL query that we considered.
