The LEFT OUTER JOIN phrase is the fully qualified syntax, but the OUTER keyword is optional in Oracle database. If you were to reverse the relative positions of the member and contact tables, only the account_number values that meet the conditions of an INNER JOIN operator would be returned. That’s because you would get the right relative complement of the member table, not the contact table. The right relative complement of the member table returns the data rows in the contact table that have foreign key values that don’t resolve to primary key values in the member table. Naturally, this type of data set is possible only when you’re not maintaining database-level foreign key constraints.

The more frequent use of a LEFT JOIN would be to look for orphaned customers to delete them from the database. In that use case, you’d write the statement like this:

```
SQL> SELECT c.last_name || ', ' || c.first_name AS customer_name
  2  FROM contact c LEFT JOIN member m
  3  ON m.member_id = c.member_id;
```

Notice that the values in the SELECT list should come from the table that holds data, not from the table that may not contain data. Otherwise, you get a bunch of null values. The preceding query returns rows from the contact table that don’t point back to a row in the member table, and such rows would be orphans. They are called orphans because their foreign key column values aren’t found in the list of primary key column values. This can occur when there aren’t foreign key constraints in the database.

# Right Outer Join

Like a right join, a left join in SQL extends an inner join. A right join returns the intersection between two tables, plus the left relative complement of the join. The left relative complement is everything in the table to the right of the join operation that’s not found in the table on the left. This makes a table join a mirror image of the left join, as shown in the following Venn diagram.

![](bbox=[0.43, 0.57, 0.57, 0.62])

∀A|B | A ∨ B + B∀A = (x ∈ A ∧ x ∈ B) + (y ∈ B ∧ y ≬ A)

A right join splices rows into one large row like the inner and left join. It puts null values in the columns from the table on the left when they don’t match columns that exist in the table on the right. Right joins use join conditions like those in the inner and left join operations. That means they adhere to the ANSI SQL-92 syntax rules, and join statements are in the FROM clause, not the WHERE clause. You can choose to use the ON or USING subclause to qualify joining columns.

The first example, shown next, lets you find all customer names in the contact table—those names that have a valid foreign key value that matches a valid primary key value, and those that have an invalid foreign key value. Invalid foreign key values can exist only when you opt not to enforce database-level foreign key constraints. Rows holding invalid foreign key values are known as orphaned rows because the row with a valid primary key didn’t exist. This follows the paradigm that the parent holds the primary key and the child holds the foreign key (copy of the primary key).

This example returns all customer names from the contact table and really doesn’t require a join operation at all:

```
SQL> SELECT c.last_name || ', ' || c.first_name AS customer_name
  2  FROM member m RIGHT JOIN contact c
  3  ON m.member_id = c.member_id;
```