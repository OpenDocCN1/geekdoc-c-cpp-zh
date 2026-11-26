# Subsetting Data by Using Correlated Subqueries

Correlated subqueries cannot be evaluated independently because their results are dependent on the values returned by the outer query. In the WHERE or the HAVING clause of an outer query, you can use the EXISTS and NOT EXISTS conditional operators to test for the existence or non-existence of a set of values returned by the subquery.

# Validating Query Syntax

To check the validity of the query syntax without actually executing the query, use the NOEXEC option or the VALIDATE keyword.

# Additional Features

PROC SQL supports many statements in addition to the SELECT statement.

# Syntax

```
PROC SQL OUTOBS=n;
SELECT column-I<,... column-n>
FROM table-I | view-I<, ... table-n | view-n>
<WHEREexpression>
<GROUP BYcolumn-I<, ... column-n>>
<HAVINGexpression>
<ORDER BYcolumn-I<, ... column-n>>;
```

```
QUIT;
sql-expression <NOT> BETWEEN sql-expression AND sql-expression
sql-expression <NOT> CONTAINS sql-expression
sql-expression <NOT> IN (query-expression | constant-I<,...constant-n> )
sql-expression IS MISSING
sql-expression IS NULL
sql-expression <NOT> LIKE sql-expression
sql-expression =* sql-expression
```

# Sample Programs

# Displaying All Columns in Output and an Expanded Column List in the SAS Log

```
proc sql feedback;
select *
from sasuser.staffchanges;
quit;
```

# Eliminating Duplicate Rows from Output

```
proc sql;
select distinct flightnumber, destination
from sasuser.internationalflights
order by 1;
quit;
```