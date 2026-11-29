Tip: Reme rgering occurs automatically if one or more columns in the SELECT clause is neither a summary function nor part of a GROUP BY clause. More information on remerging is included in Chapter 4, "Functions."

# # ON Clause

+   - SELECT
+   - INTO
+   - FROM
+   - ON
+   - WHERE
+   - GROUP BY
+   - HAVING
+   - ORDER BY
+   - USING:

| General form: | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|
| FROM | | | | | <libref>table <alias> | | | | |
| | | | | | <LEFT JOIN\|RIGHT JOIN\|FULL JOIN\|INNER-JOIN> | | | | |
| | | | | | <libref>table <alias> ... | | | | |
| ON | | | | | table.column = table.column | | | | |
| | | | | | <LOGICAL OPERATOR condition> | | | | |

The ON clause is similar to a WHERE or HAVING clause because it includes one or more conditions that a row must meet in order to be included in the output. However, it is only used when a SQL statement requires a join between two or more tables. The joining process matches values in the column of one table with values stored in the column of another. When a match is found, the rows from each of the tables are combined to form a single row. Joins are covered in detail in Chapter 5, "Working with Two or More Tables."

The FROM clause must include a JOIN keyword for an ON clause to be added to the SELECT statement. The ON clause specifies the table columns that are to be compared in order to match or join rows in one table with another table.

Tip: Both a WHERE clause and an ON clause can be used to specify inner join conditions between two or more tables. However, the ON clause is required when specifying outer joins. When an ON clause is included in a SELECT statement, the FROM clause must include a JOIN keyword.

The next example shows an SQL query that uses the values from one table to determine the rows that are reported from another table. Both the stock and the orders tables have a column containing a product code (prodcode). Notice that the SELECT clause contains a JOIN keyword between two different table names. The first line of the ON clause indicates that the join should be made between rows with the same product code in each table. The next line of the ON clause contains a criterion based on the order date from