The dbms_sql.desc_tab3 data type is an associative array of the dbms_sql.desc_rec3 record data type. The desc_rec3 record data type contains the same metadata about the column values as desc_rec2, plus it adds the data type name and name length to the record structure. The information is a broader subset of what you would find in the USER_TABLES view.

**EXECUTE Function** The execute function runs the statement associated with an open dbms_sql cursor. It returns the number of rows touched by DML statements. You should ignore the return value when it runs a DDL statement because it is a meaningless value (technically, an undefined value). This function is not overloaded, and it has one signature. The parameter uses an IN mode of operation.

# Prototype

![](bbox=[0.1, 0.315, 0.14, 0.335])

```
`execute( cursor_number NUMBER ) RETURN NUMBER`
```

**EXECUTE_AND_FETCH Function** The execute_and_fetch function runs the statement associated with an open dbms_sql cursor and fetches one or more rows from a cursor. The function is more or less like running the execute and fetch_rows functions in tandem. The function returns the number of rows touched by DML statements. You should ignore the return value when it runs a DDL statement because it is a meaningless value (technically, an undefined value).

The optional exact_fetch parameter is false by default, which lets you return more than one row. You can return only one row when you override the default value of the exact_fetch parameter. Oracle 7 forward does not support an exact_fetch option for LONG data type columns.

The function is not overloaded. It also has one signature. The parameter uses an IN mode of operation.

# Prototype

![](bbox=[0.1, 0.55, 0.14, 0.57])

```
```
execute_and_fetch( cursor_number NUMBER ,
 exact_fetch BOOLEAN DEFAULT FALSE ) RETURN NUMBER
```
```

**FETCH_ROWS Function** The fetch_rows function fetches a row or set of rows from a given cursor. You can run the fetch_rows function until all rows are read. The column_value function reads the fetched row or set of rows into a local variable. The local variable can be a scalar or nested table data type. The cursor number is passed by using an IN mode of operation. The fetch_rows function returns the number of rows fetched, or a -1. The latter means that all rows have been read.

# Prototype

![](bbox=[0.1, 0.74, 0.14, 0.76])

```
`fetch_rows( cursor_number NUMBER ) RETURN NUMBER`
```

**IS_OPEN Function** The is_open function checks whether a cursor is open. It returns true when the cursor is open and false when it's not. The function is not overloaded. It also has one signature. The parameter uses an IN mode of operation.

# Prototype

![](bbox=[0.1, 0.87, 0.14, 0.89])

```
`is_open( cursor_number NUMBER ) RETURN BOOLEAN`
```