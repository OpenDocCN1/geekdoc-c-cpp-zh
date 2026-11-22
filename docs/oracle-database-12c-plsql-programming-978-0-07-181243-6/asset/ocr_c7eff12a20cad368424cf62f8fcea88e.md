# Update by Correlated Queries

A correlated query is a specialized subquery that contains a join to an outer query. An UPDATE statement can contain a correlated in the SET clause, which allows the UPDATE statement to change multiple rows with potentially different values.

```
SQL> UPDATE rental_item ri
2   SET    rental_item_type =
3          (SELECT   cl.common_lookup_id
4           FROM     common_lookup cl
5           WHERE    cl.common_lookup_code =
6                    (SELECT   TO_CHAR(r.return_date - r.check_out_date)
7                     FROM     rental r
8                     WHERE    r.rental_id = ri.rental_id));
```

Line 1 designates the rental_item table as the target of the UPDATE statement, and line 1 assigns a ri table alias to the rental_item table. Line 2 assigns the result of a correlated subquery to the rental_item_type column. Line 8 matches the rows to update in the rental_item table with the rental table based on matching the primary key value to the foreign key value. The rental_id column is the surrogate and primary key column of the rental table, while the rental_item_id column in the rental_item table is a foreign key column.

# DELETE Statement

The DELETE statement lets you remove data from tables and views. There are two types of DELETE statements: one uses literal values or subquery comparisons in a WHERE clause; the other uses correlated results from a subquery. It is also possible to combine values or subquery results with correlated results in the WHERE clause. This section covers how you use both statements.

Like the UPDATE statement, a DELETE statement removes all rows found in a table unless you filter what you want to remove in a WHERE clause. A DELETE statement also writes redo logs, similar to INSERT and UPDATE statements, and supports bulk processing options inside Oracle's PL/SQL blocks.

The DELETE statement has a closely related cousin, the DDL TRUNCATE statement. DBAs often disable constraints, copy a table's contents to a temporary table, TRUNCATE or DROP the table, re-create the table with a new storage clause, and then INSERT the old records from the temporary table. The TRUNCATE statement doesn't log deletions; it simply removes the allocated storage space in a tablespace, which makes it much faster for routine DBA maintenance tasks.

> **NOTE**
> Earlier in this appendix you learned how to use the CREATE TABLE statement to clone a table.

The DELETE statement also works on nested tables in the Oracle database. Deleting nested tables without removing the row from the table is the exception rather than the rule for a DELETE statement, as you'll see in the next section.

The following two sections demonstrate the syntax for deleting rows by value matches and by correlation between two or more tables. Value matches can be literal values or ordinary subqueries. Correlation between two or more tables requires joins between tables.