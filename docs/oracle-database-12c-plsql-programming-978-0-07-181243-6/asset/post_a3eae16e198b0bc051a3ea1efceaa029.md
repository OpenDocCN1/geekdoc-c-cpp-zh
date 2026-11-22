
## Database Constraints

Assuming you are building a table for the first time as a structure where you will hold information, you need to determine whether the table will have database constraints. Database constraints are rules that define how you will allow users to insert and update rows or records in the table. Five database constraints are available in an Oracle database: check, foreign key, not null, primary key, and unique. Constraints restrict DML commands as follows:

- Check constraints check whether a column value meets criteria before allowing a value to be inserted or updated into a column. They check whether a value is between two numbers, a value is greater than two numbers, or a combination of logically related compound rules is met. Also, not null and unique constraints are specialized types of check constraints.
- Foreign key constraints check whether a column value is found in a list of values in a column designated as a primary key column in the same or a different table. Foreign key constraints are typically managed in the application programs, rather than as database constraints, because of their adverse impact on throughput.
- Not null constraints check whether a column value contains a value other than null.
- Primary key constraints identify a column as the primary key for a table and impose both a not null constraint and a unique constraint on the column. A foreign key can only reference a valid primary key column.
- Unique constraints check whether a column value will be unique among all rows in a table.

Database constraints are assigned during the creation of a table or by using the ALTER command after a table is created. You can include constraints in the CREATE statement by using inline or out-of-line constraints. While some maintain that this is a matter of preference, it is more often a matter of finding working examples. You should consider using out-of-line constraints because they're organized at the end of your table creation and can be grouped for increased readability. Unfortunately, only inline not null constraints are visible when you describe a table.

A not null constraint is always a column constraint. The ANSI SQL standard requires that all columns in tables be unconstrained by default. An unconstrained or nullable column is an optional column when you insert or update a row. A not null column is a mandatory column when you insert or update a row. The Oracle database adheres to this ANSI standard use. Note that Microsoft SQL Server doesn't adhere to the standard, because it makes all columns mandatory by default.

RDBMS implementations comprise five basic groups of data types: numbers, characters, date-time intervals, large objects, and Boolean data types. The Boolean data type was added in ANSI SQL:1999, and it includes three-valued logic: true, not true, and null. It adds three-valued logic because the ANSI SQL-89 standard and later accept that any column can be a null allowed—or, simply put, a column can contain no value or be empty.

Although RDBMSs determine which data types they'll support, they also determine how they'll implement them. Some data types are scalar or primitive data types, and others are built on those primitive data types. Only Oracle (and PostgreSQL) supports building composite data types that can be implemented as nested tables.

Like previous versions of Oracle, Oracle Database 12c does not support a Boolean data type.

The lack of a Boolean data type does sometimes cause problems, because standard comparison operators don’t work with null values. Null values require the IS or IS NOT comparison operator, which is a reference operator rather than a value comparison operator. Table design and management should take into consideration the processing requirements to handle three-valued logic of pseudo-Boolean data types effectively.

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_747_0.png)

### NOTE

> Oracle SQL does not support calling of functions with Boolean parameters or returns. Therefore, you must design them to return numbers (0 or 1) or character strings (“TRUE” or “FALSE”) when creating user-defined functions for use in SQL statements (see Chapter 7 of the Oracle Database SQL Language Reference 12c Release).

Oracle also supports cloning relational tables through a CREATE statement. The syntax to create a relational table from existing data is

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_747_1.png)

```
CREATE TABLE target_table_name AS SELECT * FROM source_table_name;
```

This syntax replicates the structure of an existing table in a new table. It also clones, or copies, all the data from the source table to the target table. You can remove the cloned data if it’s of no use by truncating the contents with this command:

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_747_2.png)

```
TRUNCATE TABLE target_table_name;
```

You should know that the TRUNCATE statement doesn’t work when an enabled foreign key constraint exists that references a column in the table. You must first disable or remove the foreign key constraint before performing table maintenance with the TRUNCATE statement.

While you can create a relational database table from existing data, as just shown in an example, you can’t create an object table that way. You can only create an object table by using this type of definition:

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_747_3.png)

```
CREATE TABLE target_table_name OF source_object_type;
```

Object tables appear like relational tables when you describe them. Object tables also let you insert data like you would with an INSERT statement into a relational table, while letting you insert object signatures of the base type or any subtype derived from the base type. More details on this can be found later in the “Object Data Type” subsection of this section.

When you incorporate a storage clause in a CREATE statement, this process allows you to disable constraints, move the table contents, drop the table, and re-create it with contiguous space. Naturally, you should drop the extra copy after re-creating the table.

Oracle Database 12c provides the ability to create tables with invisible columns. Invisible columns aren’t displayed when you describe a table from the command line, but their definition can easily be found by querying the CDB_, DBA_, ALL_, or USER_TAB_COLUMNS views.

Oracle Database 12c provides two options when creating tables: create ordinary tables that persist from session to session, or create temporary tables that exist only during the duration of the session. As a rule, temporary tables are not liked by DBAs because they inherently fragment disks.

### Can't Clone, Migrate the Data

While you can't clone object data into a new object table, you have two options that let you migrate the object data. One moves the data from an object table or object column into a standard relational structure, and the other moves the data into an existing object table using the same object type or a generalized object type. A generalized object type is a supertype of another type, and sometimes is referred to as a parent, grandparent, or antecedent node in a class hierarchy. Class hierarchies are simply inverted tree structures.

### Migrate from Objects to a Relational Table

The subsequent example code migrates an object type into a relational table by a pseudo-cloning operation, which is more or less what you might use in an ETL (Extract, Transform, and Load) process. We use a pseudocloning operation because we're cloning the data but not the exact structure, which is why we should call it migrating data. The example leverages object type examples from this appendix and Chapter 3. For reference, without reprinting the code examples, the `hobbit_t` data type is a subtype of the `base_object` and contains information about hobbits (a make-believe people taken from Tolkien's _The Hobbit_ or _The Lord of the Rings_). The statement migrates the data from an object type column into a relational table:

```
SQL> CREATE TABLE hobbit AS
  2  SELECT *
  3  FROM TABLE (
  4      SELECT CAST(
  5          COLLECT(
  6              TREAT(log_object AS hobbit_t)) AS hobbit_c)
  7      FROM log_base
  8      WHERE log_object IS OF (hobbit_t) t;
```

The foregoing statement is a fanciful (or more appropriately, a _very complex_) approach that uses the power of SQL to accomplish a task that might too often be written in PL/SQL when it's inappropriate to do so. SQL is a better solution because this statement can be parallelized and run more efficiently than in a PL/SQL block. Check Appendix C for explanations of how to use the TABLE, CAST, COLLECT, and TREAT functions.

### Migrate a Subtype Set into a Table of That Subtype

The other alternative lets you migrate a `hobbit_t` subtype from a generalized `base_type` composite table (a table with scalar and object type columns). The syntax is simpler than the previous example:

```
SQL> CREATE TABLE hobbit AS
  2  SELECT b.log_object AS little_folk
  3  FROM log_base b
  4  WHERE b.log_object IS OF (hobbit_t);
```

It creates a table of an object type, which differs substantially from an object table. The `hobbit` table has an object type structure rather than ordinary columns like an object table. You could rewrite line 2 like this,

```
2  SELECT TREAT(log_object AS hobbit_t) AS little_folk
```
