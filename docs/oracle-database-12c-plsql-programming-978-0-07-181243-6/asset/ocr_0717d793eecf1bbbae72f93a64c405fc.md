# Prototype 2

```
column_value( cursor_number NUMBER
, position NUMBER
, collection_value <datatype_list> )
```

# Prototype 3

```
column_value( cursor_number NUMBER
, position NUMBER
, collection_value <datatype_list>
, column_error NUMBER
, actual_length NUMBER )
```

The data type can be an ADT (scalar collection) or UDT (associative array) variable of any of these SQL data types: BFILE, BLOB, CLOB, DATE, NUMBER, ROWID, TIME, TIMESTAMP, TIME WITH TIME ZONE, or VARCHAR2.

The prototype signature five parameters are restricted to an associative array of a DATE, NUMBER, or VARCHAR2 scalar data type. This function also supports associative arrays, table collections, varray collections, and user-defined object types through the OCI libraries.

# COLUMN_VALUE_CHAR Procedure

The column_value_char procedure supports row-by-row SELECT statements. The function binds the output from a SELECT statement for a CHAR column into an OUT mode variable. It is an overloaded procedure, and it has two signatures.

# Prototype 1

```
column_value_char( cursor_number NUMBER
, position NUMBER
, variable_value CHAR )
```

# Prototype 2

```
column_value_char( cursor_number NUMBER
, position NUMBER
, variable_value CHAR
, column_error NUMBER
, actual_length NUMBER )
```

# COLUMN_VALUE_LONG Procedure

The column_value_long procedure supports row-by-row queries. The function binds the output from a SELECT statement for a LONG column into an OUT mode variable. It is not an overloaded procedure, and it has one signature.

# Prototype

```
column_value_long( cursor_number IN NUMBER
, position IN NUMBER
, variable_value IN LONG
, value OUT VARCHAR2
, value_length OUT NUMBER )
```