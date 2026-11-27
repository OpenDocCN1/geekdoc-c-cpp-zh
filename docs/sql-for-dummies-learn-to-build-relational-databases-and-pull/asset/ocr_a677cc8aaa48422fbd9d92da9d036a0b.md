+   - The TRANSACTIONS_COMMITTED field holds the number of transactions that have been committed.
+   - The TRANSACTIONS_ROLLED_BACK field holds the number of transactions that have been rolled back.
+   - The TRANSACTION_ACTIVE field holds a '1' if a transaction is currently active and a '0' otherwise. A transaction is deemed to be active if a cursor is open or if the DBMS is waiting for a deferred parameter.

# Diagnostics detail area

The detail areas contain data on each individual error, warning, or success condition. Each detail area contains 28 items, as Table 21-2 shows.

| Fields | Data Type |
| :--- | :--- |
| CONDITION_NUMBER | Exact numeric with no fractional part |
| RETURNED_SQLSTATE | CHAR (6) |
| MESSAGE_TEXT | VARCHAR (implementation defined max length) |
| MESSAGE_LENGTH | Exact numeric with no fractional part |
| MESSAGE_OCTET_LENGTH | Exact numeric with no fractional part |
| CLASS_ORIGIN | VARCHAR (implementation defined max length) |
| SUBCLASS_ORIGIN | VARCHAR (implementation defined max length) |
| CONNECTION_NAME | VARCHAR (implementation defined max length) |
| SERVER_NAME | VARCHAR (implementation defined max length) |
| CONSTRAINT_CATALOG | VARCHAR (implementation defined max length) |
| CONSTRAINT_SCHEMA | VARCHAR (implementation defined max length) |
| CONSTRAINT_NAME | VARCHAR (implementation defined max length) |
| CATALOG_NAME | VARCHAR (implementation defined max length) |
| SCHEMA_NAME | VARCHAR (implementation defined max length) |
| TABLE_NAME | VARCHAR (implementation defined max length) |
| COLUMN_NAME | VARCHAR (implementation defined max length) |
| CURSOR_NAME | VARCHAR (implementation defined max length) |
| CONDITION_IDENTIFIER | VARCHAR (implementation defined max length) |
| PARAMETER_NAME | VARCHAR (implementation defined max length) |
| PARAMETER_ORDINAL_POSITION | Exact numeric with no fractional part |