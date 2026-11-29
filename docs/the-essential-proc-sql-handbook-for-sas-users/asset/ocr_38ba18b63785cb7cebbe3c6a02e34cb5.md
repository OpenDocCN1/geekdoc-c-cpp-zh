**Tip:** Inner joins, with the exception of cross joins, require the same data type in each of the columns used to construct the join. Use the PUT and INPUT functions to make any necessary data type conversions. The column name, length of character data, and the number of decimal places declared for numeric data do not have to match.

# # Cross-join

![](bbox=[0.04, 0.27, 0.15, 0.41])

```
General form:
```
FROM    <libref>!table <alias>, <libref>!table <alias>
        <...>
```
```

The simplest form of join is a cross join. A cross join is achieved through the inclusion of two or more tables in a FROM clause within a SELECT statement. A result set is created that matches all of the rows in one table with each row in one or more additional tables named in the FROM clause. This type of result is referred to as a Cartesian product because every possible combination of rows contributed from each of the tables is generated.

**Tip:** Not all authors consider a cross join to be an actual join because the cross join produces a Cartesian product. I have elected to treat the cross join as a join because it does function as an inner join in that it matches columns in one table with those of another. However, unlike other joins, a join criterion is not set for a cross join.

A simple example of a cross join is shown in the next example. The SELECT statement retrieves rows from both the client and address tables for addresses located in the United States. If you look closely at the resulting output, you will notice that each record retrieved from the client table is repeated for each record in the address table with a United States address.

```
```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
```

```
SELECT company, address
FROM bluesky.client, bluesky.address
WHERE country = 'USA';
```
```