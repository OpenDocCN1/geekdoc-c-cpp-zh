
| State | Description |
| :--- | :--- |
| NULL | The column in a table row contains a null value. |
| Empty | The column contains a LOB locator (or descriptor) that is an empty instance. You can verify an empty LOB by calling the `dbms_lob.getlength` function. The function returns a 0 value for an empty BLOB, CLOB, or NCLOB column. |
| Populated | The column contains a LOB locator, and a call to `dbms_lob.getlength` returns a positive integer value for a BLOB, CLOB, or NCLOB column. |

## TABLE 10-1. Possible CLOB, NCLOB, and BLOB Data States

The CLOB, NCLOB, and BLOB columns differ from columns of scalar data types because they're not limited to NULL or NOT NULL states. CLOB, NCLOB, and BLOB data types are either NULL, empty, or populated, as qualified in Table 10-1.

## LOB Construction for Assignments Greater Than 32,767 Bytes

Inserting a string longer than 32,767 bytes directly into an uninitialized CLOB, NCLOB, or BLOB column isn't supported by the INSERT or UPDATE statement. As discussed, you can insert a very large string into a CLOB or an NCLOB or insert a very large binary stream into a BLOB column (or update the string or the stream). However, you need a PL/SQL function or procedure to insert a very large string or a very large binary stream.

Writing a PL/SQL function is the easiest solution to this type of problem. You could write and use a custom pass-by-value PL/SQL function to create a CLOB or NCLOB. The function would take a table collection of 32,767-byte strings or binary streams and return an appropriate LOB data type. Inside the function, you would use the RETURNING INTO clause with an INSERT or UPDATE statement.

The RETURNING INTO clause has the following prototype (which is illustrated in Figure 10-1):

```
RETURNING call_locator INTO return_locator
```

The call locator identifies the LOB column, and the return locator provides a duplex (two-way) pipe to write a very large string or binary stream in segments (or parts). Initially, you insert or update with the empty_blob function for a BLOB and the empty_clob function for a CLOB or NCLOB. The empty_blob or empty_clob function ensures the initial value is a LOB, and the RETURNING INTO clause gives you a duplex pipe to write and append data to the LOB column.

You can write very long strings directly to CLOB or NCLOB columns with this approach with the INSERT statement or UPDATE statement when the statement is enclosed in a transaction scope. The INSERT or UPDATE statement starts a transaction, and a COMMIT or ROLLBACK statement ends the transaction scope.

The following INSERT and UPDATE statement prototypes demonstrate a specialized approach to managing LOB data types. They work inside PL/SQL functions or external programming languages, like C, C++, C#, and Java. The RETURNING keyword of the RETURNING INTO clause is awkward at first, but it means channeling out the column reference into a local variable.

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_425_0.png)

## FIGURE 10-1. The implicit LOB locator function architecture

## INSERT Statement for CLOBs or NCLOBs

The INSERT statement initializes a CLOB column, and then it returns the locator through the RETURNING INTO clause into a local variable. The local variable is passed by reference and has an OUT mode of operation. You can check Chapter 3 for details on the OUT mode of operation, but essentially it disallows the submission of a value to a formal parameter in a function signature. In the INSERT statement, the assignment inside the VALUES clause acts as part of an IN mode operation. As mentioned, the INSERT statement starts a transaction scope. You can add to or replace the contents pointed to by the locator during the scope of this transaction.

```
Inherits data type
of column_name
INSERT INTO table_name
( column_name1 [, column_name2 [, column_name(n+1)] ] )
VALUES
( empty_clob() [, column_value2 [, column_value(n+1)] ] )
RETURNING column_value1 INTO local_variable;
Sets the initial
column value
Sets the local
variable name
```

## UPDATE Statement for CLOBs or NCLOBs

The UPDATE statement sets a CLOB column value with the empty_clob function, and then it returns the column locator through the RETURNING INTO clause into a local variable. The local variable is passed by reference and has an OUT mode of operation. Like the INSERT statement, the UPDATE statement also starts a transaction scope. You can add to or replace the contents pointed to by the locator during the scope of this transaction. The UPDATE statement prototype is shown here:

```
UPDATE table_name
SET column_name1 = column_value1
[, column_name2 = empty_clob()
[, column_name(n+1) = column_value(n+1)] ]
RETURNING column_value2 INTO local_variable;
Inherits data type
of the referenced column.
Sets the local
variable name
```

The alternative for the BLOB data type is a mirror to what you've just seen with the CLOB and NCLOB data types. The following sections show you prototypes for an INSERT statement and an UPDATE statement.

## INSERT Statement for BLOBs

The INSERT statement initializes a BLOB column and then it returns the locator through the RETURNING INTO clause into a local variable. The local variable is passed by reference and has an OUT mode of operation. You can check Chapter 3 for details on the OUT mode of operation, but essentially it disallows the submission of a value to a formal parameter in a function signature. In the INSERT statement, the assignment inside the VALUES clause acts as part of an IN mode operation. The INSERT statement also starts a transaction scope. You can add to or replace the contents pointed to by the locator during the scope of this transaction. The INSERT statement prototype is shown here:

```
Inherits data type
of the referenced column.
INSERT INTO table_name
( column_name1 [, column_name2 [, column_name(n+1)]] )
VALUES
( empty_blob() [, column_value2 [, column_value(n+1)]] )
RETURNING column_value1 INTO local_variable;
Sets the initial
column value
Sets the local
variable name
```

## UPDATE Statement for BLOBs

The UPDATE statement assumes column_name2 is a BLOB data type. It sets the BLOB column's value, and then it returns the locator through the RETURNING INTO clause to a local variable. The local variable is passed by reference and has an OUT mode of operation. Like the INSERT statement, the UPDATE statement starts a transaction scope. You can add to or replace the contents pointed to by the locator during the scope of this transaction.

The UPDATE statement prototype is shown here:

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_427_0.png)

The initial assignment of an empty_blob or empty_clob function call is generally the most effective way to manage inserting truly large LOB values. It's the suggested approach made in the Oracle Database Large Objects Developer's Guide.

The following SQL INSERT statement inserts an empty_clob constructor in the item_desc column of the item table:

```
SQL> INSERT INTO item VALUES
  2  ( item_seq.nextval
  3  ,'ASIN: B00003CX11'
  4  ..
  5  ..
  6  ..
  7  ,'Harry Potter and the Sorcerer's Stone'
  8  ,'Two-Disc Special Edition'
  9  , empty_clob()  -- item_desc column
 10 , empty_blob()  -- item_blob column
 11 ,'PG'
 12 ,'MPAA'
 13 ..
```

Line 9 inserts an empty CLOB into the item_desc column, and line 10 inserts an empty BLOB into the item_blob column. Once you've inserted an empty CLOB and BLOB, you can update the columns with the dbms_lob package.

A basic UPDATE statement limits you to updating the CLOB or NCLOB column with a string up to 4,000 or 32,767 bytes (depending on the value of the max_string_size parameter). At least, it's the limit if you try to assign the result of a VARCHAR2 or NVARCHAR2. The limit decreases when you update a CLOB column with a LONG variable or a BLOB column with a LONG RAW variable. That's because they both have a limit of 32,760 bytes. You can eliminate the maximum limit by writing a stored function that creates a CLOB, NCLOB, or BLOB variable and returns it as its function result.
