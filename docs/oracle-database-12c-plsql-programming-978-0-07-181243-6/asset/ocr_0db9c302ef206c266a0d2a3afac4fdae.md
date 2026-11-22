You use the ON subclause when the column name or column names aren't the same. Here is an example of the ON subclause syntax:

```
SQL> SELECT m.account_number
  2 , c.last_name || ', ' || c.first_name AS customer_name
  3 FROM member m INNER JOIN contact c ON m.member_id = c.member_id;
```

Both of these queries return the number of rows where the values in the two member_id columns match exactly. Like the outer syntax, that means they return the intersection between the two tables and a result set that potentially includes data from both tables.

# Natural Join

A natural join doesn't exist in the ANSI SQL-89 standard. It exists only in ANSI SQL-92 forward. The intent of a natural join is to provide the intersection between two sets. It's called a natural join because you don't have to provide the names of the primary or foreign key columns. The natural join checks the data catalog for matching column names with the same data type and then it creates the join condition implicitly for you:

```
SQL> SELECT m.account_number
  2 , c.last_name || ', ' || c.first_name AS customer_name
  3 FROM member m NATURAL JOIN contact c;
```

The only problem with a natural join occurs when columns share the same column name and data type but aren't the primary or foreign key rules. A natural join will include them in the join condition. Attempting to match non-key columns that make up the who-audit columns excludes rows that should be returned. The who-audit is composed of the created_by, creation_date, last_updated_by, and last_update_date columns.

# Outer Join

Outer joins allow you to return result sets that are found in the intersection and outside the intersection. Applying the paradigm of a parent table that holds a primary key and a child table that holds a foreign key, three relationships are possible when foreign key integrity is enforced by the API rather than database constraints:

+   - Scenario 1 A row in the parent table matches one or more rows in the child table.
+   - Scenario 2 A row in the parent table doesn't match any row in the child table.
+   - Scenario 3 A row in the child table doesn't match any row in the parent table, which makes the row in the child table an orphan.

Any or all of the three scenarios can occur. Inner joins help us find the results for scenario 2, but outer joins help us find rows that meet the criteria of scenarios 1 and 3.

> **NOTE**
> The ANSI SQL-89 syntax has no provision for outer joins.

Oracle provided outer join syntax before it was defined by the ANSI SQL-92 definition. Oracle's syntax works with joins in the WHERE clause. You append a (+) on the column of a table in the join, and it indicates that you want the relative complement of that table. A relative complement contains everything not found in the original set.