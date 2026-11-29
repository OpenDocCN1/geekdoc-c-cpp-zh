
## IDXWHERE=YES

Setting the option IDXWHERE=YES directs the SQL optimizer to use indexes in the processing of a WHERE clause without evaluating whether they are cost-efficient. In the next example a simple query directs the SQL optimizer to use the newly created category index when processing the WHERE clause of the query. Notice that the index is not named, but rather the direction to use an index is given. The choice of index is based on the standard guidelines discussed later in this section.

Tip: If you are using SAS 8.2 and the IDXWHERE option does not appear to be working, check the SAS Web site for the appropriate hotfix.

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

PROC SQL;
OPTIONS msglevel=I;

CREATE index category on bluesky.stock(category);

SELECT *
FROM bluesky.stock (idxwhere=yes)
WHERE category = 'arts';
```

SAS log:

```
INFO: Data set option (IDXWHERE=YES) forced an index to be used rather
      than a sequential pass for where-clause processing.
INFO: Index category selected for WHERE clause optimization.
```

Tip: If you specify IDXWHERE=YES and an index that can be used to optimize the WHERE clause does not exist, the SAS log will report the following message:

```
ERROR: IDXWHERE=YES but no index exists for optimizing a where clause.
```

## IDXNAME=

The IDXNAME= option directs the SQL optimizer to use the named index in the optimization of the WHERE clause of a query. A specific single or composite index can be indicated for use with a PROC SQL statement with the IDXNAME= option. This is helpful if you have more than one index defined for a table column and you would like to direct the optimizer to use a specific index.

Tip: A simple or composite index may be specified with the IDXNAME option for optimizing the WHERE clause condition of a query. Choose carefully if you have a WHERE clause with a number of criteria as only a single index may be named with this option.

In the next example two indexes are associated with the category column of the *stock* table; a simple index named *category* and a composite index named *catprod*. The optimizer selects the simple index to optimize the *WHERE* clause of the *SELECT* statement. However, the IDXNAME=*catprod* option in the second *SELECT* statement forces the optimizer to instead use the composite index.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\"; 
PROC SQL; 
OPTIONS msglevel=1; 
CREATE INDEX category on bluesky.stock(category); 
CREATE INDEX catprod on bluesky.stock(category, prodcode); 
SELECT * 
FROM bluesky.stock 
WHERE category = 'arts'; 
SELECT * 
FROM bluesky.stock (idxname=catprod) 
WHERE category='arts';
```

SAS log:

3162 SELECT *
3163 FROM bluesky.stock
3164 WHERE category = 'arts';
INFO: Index category selected for WHERE clause optimization.
3165 SELECT *
3166 FROM bluesky.stock (idxname=catprod)
3167 WHERE category='arts';
INFO: Index catprod selected for WHERE clause optimization.

The SQL optimizer will check the *WHERE* clause condition to ensure that it can be optimized through the named index. If the *WHERE* clause condition includes an expression or function, the index cannot be used. In addition, the condition must reference the first column upon which the index was built if a composite index is named.

In the next example the IDXNAME= option directs the optimizer to use a composite index called *prodcat* built on the product code and category columns of the *stock* table. However, the *WHERE* clause criteria include the *category* column, which is the second column in the composite index. An error message is generated because the named index cannot be used to optimize the query.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

CREATE index prodcat on bluesky.stock(procode,category);
SELECT *
FROM bluesky.stock (idxname=prodcat)
WHERE category = 'arts';
```

SAS log:

```
ERROR: IDXNAME=procode, but first or only index variable does not
       match any optimizable WHERE clause condition
```

**Tip:** You cannot use IDXNAME= to override the rules associated with index usage. The named index will only be used if it is appropriate for the WHERE clause.

If the WHERE clause of a SELECT statement includes comparative criteria, an index can improve performance. If for example we wanted to find all entries in the *orders* table on May 6, 2003, we would use a query similar to that shown in the following example.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT *
FROM bluesky.orders
WHERE ord_date = '06MAY03'D;
```

If the order dates are not indexed, every row in the table must be checked because a date of May 6, 2003, may occur anywhere within the table. This full-table scan processing can take a long time if the table is very large.

**Warning:** Full-table scans that involve checking every row in a table are conducted even if the values in the column are stored in sorted order.

However, if the order date column is indexed, the index rather than the table is searched for the required date. When the value is found in the index, the row pointer indicates exactly which row or range of rows within the table must be retrieved. There is no need to check every row in the table because SAS knows exactly where the value is located. The next example shows the same query as above; however, an index is created for the ord_date column of the *orders* table prior to the execution of the query.

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';
OPTIONS msglevel=I;
PROC SQL;

CREATE INDEX ord_date ON bluesky.orders(ord_date);

SELECT *
FROM bluesky.orders
WHERE ord_date = '06MAY03'D;
```

**SAS log:**

```
113  CREATE INDEX ord_date ON bluesky.orders(ord_date);
NOTE: Simple index ORD_DATE has been defined.

114
115  SELECT *
116  FROM bluesky.orders
117  WHERE ord_date = '06MAY03'D;
INFO: Index ORD_DATE selected for WHERE clause optimization.
```

**Tip:** Set the system option MSGLEVEL=I to have index usage information reported in the SAS log.

Indexes may also be used to optimize the performance of WHERE clauses comparing column values to patterns using LIKE and NOT LIKE operators. They can also be used when the IN or BETWEEN operator is used to construct WHERE clause criteria. The next example shows the query that limits the returned rows from the *orders* table to those with specific product codes. The procdate index is used to optimize this query.

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

CREATE INDEX PROCDATE ON BLUESKY.ORDERS(PROCDATE);

TITLE1 'Orders of product 300456 and 400345';

SELECT procdate, ord_date, quantity
FROM bluesky.orders
WHERE procdate in ('300456','400345');
```

**SAS log:**

```
101  CREATE INDEX PROCDATE ON bluesky.orders(PROCDATE);
NOTE: Simple index PROCDATE has been defined.

102  TITLE1 'Orders of product 300456 and 400345';
103
104  SELECT PROCDATE, ord_date, quantity
105  FROM   bluesky.orders
106  WHERE PROCDATE in ('300456','400345');
INFO: Index PROCDATE selected for WHERE clause optimization.
```

**Tip:** Notice that the index is not referenced in the query. The SAS System will use available indexes automatically if it determines that an index would provide more efficient processing of the query. There are two options, IDXNAME and IDXWHERE, that allow you to direct the SQL optimizer index usage. These options were discussed earlier in this section.

## Table joins

The SQL optimizer has four join processing methods available: index look-up joins, hash joins, sort-and-merge joins, and step-loop joins. The optimizer first considers whether a hash or index look-up join is possible. Hash joins do not require sorting or indexes; instead the rows from the smaller of two tables are loaded into memory and a hash algorithm is used to process the join. The existence of one or more indexes allows the optimizer to evaluate index look-up joins. If neither of these options is possible, a sort-and-merge join that generates a cross-product between the join tables is evaluated. Finally the least efficient option, the step-loop join that generates a Cartesian product is considered.

The optimizer evaluates the use of indexes in the join process when at least one of the columns involved in the join expression is indexed. If several columns in one table are used to construct the join, indexes for all of the columns should exist. The SQL query optimizer will access the nonindexed table sequentially and find the matching row values in the second table using an index.
