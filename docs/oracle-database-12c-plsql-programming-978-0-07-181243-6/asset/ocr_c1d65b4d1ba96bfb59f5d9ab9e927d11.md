Adding Columns and Constraints—This section shows you how to add columns and constraints. It also provides some guidance on when you can constrain a column as not null. Here's how you add a new column to a table:

```
SQL> ALTER TABLE rental_item
2 ADD (rental_item_price NUMBER);
```

If the table contains no data, you could also add the column with a not null constraint, like this:

```
SQL> ALTER TABLE rental_item ADD
2 (rental_item_price NUMBER CONSTRAINT nnl_rental_item NOT NULL );
```

Adding a column with a not null constraint fails when rows are included in the table because when you add the column, its values are empty in all the table rows. The attempt would raise the following error message:

```
ALTER TABLE * rental_item
        *
ERROR at line 1:
ORA-01758: table must be empty to add mandatory (NOT NULL.) column
```

You can disable the constraint until you've entered any missing values and then you can re-enable the constraint. After you've added values to all rows of a nullable column, you can constrain the column to disallow null values. The syntax requires you to modify the column, like so:

```
SQL> ALTER TABLE rental_item MODIFY
2 (rental_item_price NUMBER CONSTRAINT nnl_rental_item NOT NULL );
```

You can also add more than one column at a time with the ALTER TABLE statement. The following would add two columns:

```
SQL> ALTER TABLE rental_item
2 ADD (rental_item_price NUMBER)
3 ADD (rental_item_type NUMBER) ;
```

Notice that no comma appears between the two ADD clauses. That's it for columns. Now you'll see how to add the four constraints that work with the ADD clause: primary key, check, not null, unique, and foreign key. Note that you can raise errors with these statements when you already have data in a table and it fails to meet the rule of the constraint. All the following examples work when tables are empty or conform to the constraint rules. After all, what would be the point of a database constraint that didn't constraint behaviors? This example adds a primary key constraint to a surrogate key column. A primary key in this case restricts a single column's behavior. Here's the syntax:

```
SQL> ALTER TABLE calendar
2 ADD PRIMARY KEY (calendar_id);
```

The alternative would be to add a primary key constraint on the natural key columns, like this:

```
SQL> ALTER TABLE calendar
2 ADD PRIMARY KEY (month_name, start_date, end_date);
```