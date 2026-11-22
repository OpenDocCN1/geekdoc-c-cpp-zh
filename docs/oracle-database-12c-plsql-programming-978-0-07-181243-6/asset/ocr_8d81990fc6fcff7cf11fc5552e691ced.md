# UPDATE Statement for CLOBs or NCLOBs

The UPDATE statement sets a CLOB column value with the empty_clob function, and then it returns the column locator through the RETURNING INTO clause into a local variable. The local variable is passed by reference and has an OUT mode of operation. Like the INSERT statement, the UPDATE statement also starts a transaction scope. You can add to or replace the contents pointed to by the locator during the scope of this transaction. The UPDATE statement prototype is shown here:

```
UPDATE table_name
SET column_name1 = column_value1
Sets the initial column value
..., column_name2 = empty_clob()
{, column_name(n+1) = column_value(n+1)] }
RETURNING column_value2 INTO local_variable;
Inherits data type
of the referenced column.
Sets the local
variable name
```

The alternative for the BLOB data type is a mirror to what you've just seen with the CLOB and NCLOB data types. The following sections show you prototypes for an INSERT statement and an UPDATE statement.

# INSERT Statement for BLOBs

The INSERT statement initializes a BLOB column and then it returns the locator through the RETURNING INTO clause into a local variable. The local variable is passed by reference and has an OUT mode of operation. You can check Chapter 3 for details on the OUT mode of operation, but essentially it disallows the submission of a value to a formal parameter in a function signature. In the INSERT statement, the assignment inside the VALUES clause acts as part of an IN mode operation. The INSERT statement also starts a transaction scope. You can add to or replace the contents pointed to by the locator during the scope of this transaction. The INSERT statement prototype is shown here:

```
Inherits data type
of the referenced column.
INSERT INTO table_name
( column_name1 [, column_name2 [, column_name(n+1)]] )
VALUES
* empty_blob() [, column_value2 [, column_value(n+1)]] )
RETURNING column_value1 INTO local_variable;
Sets the initial
column value
Sets the local
variable name
```