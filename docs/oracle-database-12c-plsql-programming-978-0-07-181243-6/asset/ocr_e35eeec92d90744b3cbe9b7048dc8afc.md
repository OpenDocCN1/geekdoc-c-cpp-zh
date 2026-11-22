The object types and collections of object types are defined by these SQL statements:

```
SQL> /* Base Object Type for Surrogate Keys. */
SQL> CREATE OR REPLACE
  2  TYPE who_audit_key IS OBJECT
  3  ( row_id    CHAR(18)  -- Convert to character string.
  4  , row_value NUMBER );
  5  /
SQL> /* Collection of Base Object Type for Surrogate Keys. */
SQL> CREATE OR REPLACE
  2  TYPE who_audit_key_table IS TABLE OF who_audit_key;
  3  /
SQL> /* Base Object Type for Surrogate Keys. */
SQL> CREATE OR REPLACE
  2  TYPE who_audit_value IS OBJECT
  3  ( row_id    CHAR(18)  -- Convert to character string.
  4  , row_value DATE );
  5  /
SQL> /* Collection of Base Object Type for Surrogate Keys. */
SQL> CREATE OR REPLACE
  2  TYPE who_audit_value_table IS TABLE OF who_audit_value;
  3  /
```

The row_id field value in the who_audit_key and who_audit_value collections must be explicitly converted to a character string because you can't put a ROWID data type in an object type. The who_audit_key_table and who_audit_value_table collections are table collections. Table collections are effective when you don't know how many rows might exist when you drop or alter a column in a table, which is always.

The following creates the logging table to hold information from our database trigger example.

```
SQL> CREATE TABLE logging
  2  ( logging_id    NUMBER GENERATED ALWAYS AS IDENTITY
  3  , message       VARCHAR2(266)
  4  , user_ids      WHO_AUDIT_KEY_TABLE
  5  , user_timestamps WHO_AUDIT_VALUE_TABLE
  6  , CONSTRAINT logging_pk PRIMARY KEY (logging_id))
  7  NESTED TABLE user_ids STORE AS who_audit_id
  8  , NESTED TABLE user_timestamps STORE AS who_audit_timestamp;
```

The logging table implements an identity column on line 2 as a surrogate key. The identity column's name is the table name plus an _id suffix. The message column stores the trigger's raised error message in the logging table. The user_ids column and user_timestamps columns are nested tables that would hold any data dropped or altered by a DDL statement. Lines 7 and 8 designate two parallel nested tables, which you should know based on the comma delimiting them on line 8.

You would embed a Native Dynamic SQL (NDS) or dbms_sql operation to capture the data from a table name discovered at runtime. You could then query the data before altering or dropping a table's column. Both NDS and dbms_sql are covered in Chapter 13.