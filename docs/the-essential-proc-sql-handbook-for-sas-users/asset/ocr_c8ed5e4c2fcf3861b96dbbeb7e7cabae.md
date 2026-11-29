Tip: Duplicate values are removed from the final result set for all SET operations except OUTER UNION. The ALL keyword should be added if duplicates are not problematic to prevent extra processing which can adversely affect performance.

# UNION operator

General form:

```
UNION <ALL><CORRESPONDING|CORR>
```

The UNION operator reports the unique results formed by the concatenation of rows retrieved by one SELECT statement with those of a second SELECT statement. The columns to be included in the result set are determined from the first SELECT statement; rows retrieved from the execution of each of the SELECT statements are included in the result set. Common columns are merged, with values contributed by each of the tables. By default, all duplicate rows are eliminated from the result set.

The SELECT clause of each SELECT statement lists the columns from each table that are to be included in the rowset processed by the SET operator. By default, SAS will match each column in the first table with a column in the second table by their position in the SELECT clause. The columns and column names for the result set are derived from the table in the first SELECT statement, where available. If an unnamed expression is included in the first SELECT statement, SAS will attempt to name the column using the second table. However, if a name is not assigned to the expression in the second SELECT statement, a name will not be included in the result set.

Tip: In order to avoid confusion, especially when working with UNION operators between more than two tables include all of your formats, aliases, and labels on the first SELECT clause whenever possible.

In the next example the UNION set operator is used to combine the results from two SELECT statements, each of which contains a table join and CASE expression. A different label has been assigned to the clientno and county columns of each SELECT statement. However, the CASE expression, based on the results of a substring (SUBSTR or SUBSTRN) function applied to the client number (clientno), is named only in the second SELECT statement. Notice that the result set uses the column labels from the first SELECT statement, with the exception of the unnamed CASE expression, which takes the label Client Category from the second statement.

Tip: The LABEL= keyword has been added to the CASE expression to avoid confusion among the character values assigned based on each CASE condition and the label or heading applied to the result. It is good practice to include