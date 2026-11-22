
These risks should be managed by your company's release engineering team and should be subject to careful software configuration management of your code repository. You can leverage the CDB_ALL_DBA_, USER_DEPENDENCIES views to check on dependencies in your software.

The prototypes discussed in the next two sections qualify you to make these types of changes in Oracle Database 12c.

## Column Maintenance

The ALTER TABLE statement allows you to add columns or constraints, to modify properties of columns and constraints, and to drop columns or constraints. A number of DBA-type properties are excluded from the ALTER TABLE prototype, and the focus here is on those features that support relational tables.

Here's the basic prototype for the ALTER TABLE statement:

```sql
ALTER TABLE [schema_name.]table_name
{RENAME TO new_schema_name
|[READ ONLY]
|[READ WRITE]
|({NO PARALLEL | PARALLEL n})
|ADD
({column_name data_type [SORT] [DEFAULT value] [ENCRYPT key] |
virtual_column_name data_type [GENERATED] [ALWAYS] AS (expression)}
[,{column_name data_type [SORT] [DEFAULT value] [ENCRYPT key] |
virtual_column_name data_type [GENERATED] [ALWAYS] AS (expression)}
[, ...]]
|MODIFY
({column_name data_type [SORT] [DEFAULT value] [ENCRYPT key] |
virtual_column_name data_type [GENERATED] [ALWAYS] AS (expression)}
[,{column_name data_type [SORT] [DEFAULT value] [ENCRYPT key] |
virtual_column_name data_type [GENERATED] [ALWAYS] AS (expression)}
[, ...]]
|DROP
{column_name {CASCADE CONSTRAINTS | INVALIDATE} [CHECKPOINT n]
|column_name {CASCADE CONSTRAINTS | INVALIDATE} [CHECKPOINT n]
[, ...]]
|ADD CONSTRAINT constraint_name
[PRIMARY KEY (column_name [, column_name [, ...]]) |
UNIQUE (column_name [, column_name [, ...]]) |
CHECK (check_condition) |
FOREIGN KEY (column_name [, column_name [, ...]])
REFERENCES table_name (column_name [, column_name [, ...]])]
|MODIFY data_type [SORT] [DEFAULT value] [ENCRYPT key] |
[, ...]]
|RENAME COLUMN old_column_name TO new_column_name
|RENAME CONSTRAINT old_constraint_name TO new_constraint_name
```

The following sections provide working examples that add, modify, rename, and drop columns and constraints. Notice that you don't add a not null constraint to a column, but you modify the property of an existing column.

### Adding Columns and Constraints

This section shows you how to add columns and constraints. It also provides some guidance on when you can constrain a column as not null. Here's how you add a new column to a table:

```sql
SQL> ALTER TABLE rental_item
2 ADD (rental_item_price NUMBER);
```

If the table contains no data, you could also add the column with a not null constraint, like this:

```sql
SQL> ALTER TABLE rental_item ADD
2 (rental_item_price NUMBER CONSTRAINT nnl_rental_item NOT NULL );
```

Adding a column with a not null constraint fails when rows are included in the table because when you add the column, its values are empty in all the table rows. The attempt would raise the following error message:

```sql
ALTER TABLE * rental_item
        *
ERROR at line 1:
ORA-01758: table must be empty to add mandatory (NOT NULL) column
```

You can disable the constraint until you've entered any missing values and then you can re-enable the constraint. After you've added values to all rows of a nullable column, you can constrain the column to disallow null values. The syntax requires you to modify the column, like so:

```sql
SQL> ALTER TABLE rental_item MODIFY
2 (rental_item_price NUMBER CONSTRAINT nnl_rental_item NOT NULL );
```

You can also add more than one column at a time with the ALTER TABLE statement. The following would add two columns:

```sql
SQL> ALTER TABLE rental_item
2 ADD (rental_item_price NUMBER)
3 ADD (rental_item_type NUMBER) ;
```

Notice that no comma appears between the two ADD clauses. That's it for columns. Now you'll see how to add the four constraints that work with the ADD clause: primary key, check, not null, unique, and foreign key. Note that you can raise errors with these statements when you already have data in a table and it fails to meet the rule of the constraint. All the following examples work when tables are empty or conform to the constraint rules. After all, what would be the point of a database constraint that didn't constraint behaviors? This example adds a primary key constraint to a surrogate key column. A primary key in this case restricts a single column's behavior. Here's the syntax:

```sql
SQL> ALTER TABLE calendar
2 ADD PRIMARY KEY (calendar_id);
```

The alternative would be to add a primary key constraint on the natural key columns, like this:

```sql
SQL> ALTER TABLE calendar
2 ADD PRIMARY KEY (month_name, start_date, end_date);
```

The check constraint is very powerful in Oracle, because it lets you enforce a single rule or a complex set of rules. In the following example, you add the column and then an out-of-line constraint on the new column:

```sql
SQL> ALTER TABLE calendar
   2   ADD (month_type VARCHAR2(1))
   3   ADD CONSTRAINT ck_month_type
   4   CHECK (month_type = 'S' AND month_shortname = 'FEB'
   5       OR month_type = 'M' AND month_shortname IN ('APR','JUN','SEP')
   6       OR month_type = 'L');
```

The check constraint verifies that a month_type value must correspond to a combination of its value and the value of the month_shortname column. Any month with less than 30 days holds an S (short), with 30 days holds an M (medium), and with 31 days holds an L (long).

The following unique constraint guarantees that no start_date and end_date combination can exist twice in a calendar table:

```sql
SQL> ALTER TABLE calendar
   2   ADD CONSTRAINT un_california UNIQUE (start_date, end_date);
```

A foreign key constraint works with surrogate or natural keys by referencing the table and column or columns that are in its primary key. The next example sets the two foreign keys in a translation table between the rental and item tables:

```sql
SQL> ALTER TABLE rental_item
   2   ADD CONSTRAINT fk_rental_id_1
   3   FOREIGN KEY (rental_id) REFERENCES rentals (rental_id)
   4   ADD CONSTRAINT fk_rental_id_2
   5   FOREIGN KEY (item_id) REFERENCES items (item_id);
```

The next example sets a foreign key on the natural key of the contact table, as shown earlier in this chapter. Foreign keys composed of more than one column are composite foreign keys (outside of Oracle documentation, these may also be labeled as compound keys). This references three natural columns and one foreign key column:

```sql
SQL> ALTER TABLE delegate
   2   ADD CONSTRAINT fk_natural_contact
   3   FOREIGN KEY (member_id, first_name, middle_name, last_name )
   4   REFERENCES contact (member_id, first_name, middle_name, last_name);
```

NOTE
Composite foreign keys are limited to no more than 32 columns in Oracle Database 12c.

The key concept is that you can add both column- and table-level (that is, multiple column) constraints with the ALTER TABLE statement. As shown, you can also add the column and then the constraint that goes with it.

## Modifying Columns and Constraints

Oracle lets you change column names, data types, and constraints with the ALTER TABLE statement. Although column names and data types change routinely during major software upgrades, these changes can and do cause problems because existing code can depend on the type or names of columns and encounter failures when they change unexpectedly.

The following examples demonstrate what you’re likely to encounter when working with modifying tables. The first example lets you change the name of a column:

```sql
SQL> ALTER TABLE calendar
2> RENAME COLUMN calendar_name TO full_month_name;
```

It’s also possible to make more than one change with a single ALTER statement, like

```sql
SQL> ALTER TABLE calendar
2> ADD (month_name VARCHAR2(9))
3> ADD (short_name VARCHAR2(3) CONSTRAINT calendar_nn1 NOT NULL);
```

The ALTER statement supports a superuser, or a common user who has been granted the ALTER ANY TABLE privilege to change the column name of another schema’s table to change the column name of another schema’s table when they have the ALTER ANY TABLE privilege. While you can make multiple changes to columns in a single ALTER statement, there’s an exception to that rule when renaming multiple columns.

If you wanted to change the names of two or more columns in one ALTER STATEMENT, you would try something like this:

```sql
SQL> ALTER TABLE calendar
2> RENAME COLUMN calendar_name TO full_month_name
3> RENAME COLUMN calendar_short_name TO short_month_name;
```

but that would fail and raise an ORA-23290 error:

```sql
ALTER TABLE calendar
*
ERROR at line 1:
ORA-23290: This operation may not be combined with any other operation
```

The failure occurs because you can’t combine a RENAME clause with any other clause in an ALTER TABLE statement. It’s simply disallowed, with no further elaboration provided in the Oracle Database Administrator’s Guide 12c Release.

Data type changes are straightforward when the table contains no data, but you can’t change the type when data exists in the column. A quick example attempts to change a start_date column using a DATE data type to using a VARCHAR2 data type. The following syntax works when no data is included in the column but fails when data exists:

```sql
SQL> ALTER TABLE calendar
2> MODIFY (start_date VARCHAR2(9));
```

With data in the column, it raises this error message:

```sql
MODIFY (start_date VARCHAR2(9))
*
ERROR at line 2:
ORA-01439: column to be modified must be empty to change datatype
```
