
The mysql_config utility provides an easy way to determine the proper header file directories for compiling or library flags for linking. Invoke it as follows to find out which flags are appropriate for your system.

- Compilation flags:
- mysql_config --include
- -I'/usr/local/mysql/include/mysql'

- Flags for linking a client program:
- mysql_config --libs
- -L'/usr/local/mysql/lib/mysql' -lmysqlclient -lz -lcrypt -lnsl -lm

- Flags for linking the embedded server:
- mysql_config --libmysqld-libs
- -L'/usr/local/mysql/lib/mysql' -lmysqld -lz -lcrypt -lnsl -lm

The output shown is illustrative, but likely will be different on your system.

## G.2 C API Data Types

Data types for the MySQL client library are designed to represent the kinds of information you deal with in the course of a session with the server. There are types for the connection itself, for results from a query, for a row within a result, and for metadata (descriptive information about the columns making up a result). The terms “column” and “field” are synonymous in the following discussion.

### G.2.1 Scalar Data Types

MySQL's scalar data types represent values such as very large integers, boolean values, and field or row offsets.

- my_bool

A boolean type, used for the return value of mysql_change_user() and mysql_thread_init().

- my_ulonglong

A long integer type, used for the return value of functions that return row counts or other potentially large numbers, such as mysql_affected_rows(), mysql_num_rows(), and mysql_insert_id(). To print a my_ulonglong value, cast it to unsigned long and use a format of %lu. For example:

```
printf ("Row count = %lu\n", (unsigned long) mysql_affected_rows(conn));
```

The value will not print correctly on some systems if you don't do this, because there is no standard for printing long long values with printf(). However, if the value to be printed might actually exceed the maximum allowed by unsigned long (2^32-1), %lu won't work, either. You'll need to check your printf() documentation to see whether there is some implementation-specific means of printing the value. For example, a %llu format specifier might be available.

- MYSQL_FIELD_OFFSET
  This data type is used by functions such as mysql_field_seek() and mysql_field_tell() to represent offsets within the set of MYSQL_FIELD structures for the current result set.

- MYSQL_ROW_OFFSET
  This data type is used by functions such as mysql_row_seek() and mysql_row_tell() to represent offsets within the set of rows for the current result set.

### G.2.2 Non-Scalar Data Types

MySQL's non-scalar types represent structures or arrays. Any instance of a MYSQL, MYSQL_RES, or MYSQL_STMT structure should be considered a "black box." That is, you should refer only to the structure itself, not to members within the structure. The MYSQL_ROW, MYSQL_FIELD, MYSQL_BIND, and MYSQL_TIME types do not have the same restriction. Each of these structures has members that you can access freely to obtain data and metadata returned as a result of a query. The MYSQL_BIND and MYSQL_TIME structures also are used both for transmitting data to the server and receiving results from the server.

- MYSQL
  The primary client library type is the MYSQL structure, which is used for connection handlers. A handler contains information about the state of a connection with a server. To open a session with the server, initialize a MYSQL structure with mysql_init() and then pass it to mysql_real_connect(). After you've established the connection, use the handler to issue SQL statements, generate result sets, get error information, and so forth. When you're done with the connection, pass the handler to mysql_close(), after which you should no longer use it.

- MYSQL_FIELD
  The client library uses MYSQL_FIELD structures to represent metadata about the columns in the result set, one structure per column. The number of MYSQL_FIELD structures in the set may be determined by calling mysql_num_fields(). You can access successive field structures by calling mysql_fetch_field() or move back and forth among structures with mysql_field_tell() and mysql_field_seek().
  The MYSQL_FIELD structure is useful for presenting or interpreting the contents of data rows. It looks like this:

```
typedef struct st_mysql_field {
char *name;
char *org_name;
char *table;
char *org_table;
char *db;
char *catalog;
char *def;
unsigned long length;
unsigned long max_length;
unsigned int name_length;
unsigned int org_name_length;
unsigned int table_length;
unsigned int org_table_length;
unsigned int db_length;
unsigned int catalog_length;
unsigned int def_length;
unsigned int flags;
unsigned int decimals;
unsigned int charsetnr;
enum enum_field_types type;
} MYSQL_FIELD;
```

MYSQL_FIELD structure members have the following meanings:

- **char *name**
  The column name, as a null-terminated string. For a column that is calculated as the result of an expression, name is that expression in string form. If a column or expression is given an alias, name is the alias name. For example, the following query results in column values of "mycol", "4*(mycol+1)", "mc", and "myexpr":
  SELECT mycol, 4*(mycol+1), mycol AS mc, 4*(mycol+1) AS myexpr ...

- **char *org_name**
  This member is like name, except that column aliases are ignored. That is, org_name represents the original column name. For a column that is calculated as the result of an expression, org_name is an empty string.

- **char *table**
  The name of the table that the column comes from, as a null-terminated string. For a column selected from a view, table is the view name. If the table or view was given an alias, table is the alias name. For a column that is calculated as the result of an expression, table is an empty string. For example, if you issue a query like the following, the table name for the first column is mytbl, whereas the table name for the second column is the empty string:
  SELECT mycol, mycol+0 FROM mytbl ...

- **char *org_table**
  This member is similar to table, except that table aliases are ignored. That is, org_table represents the original table name. For a column selected from a view, table is the underlying table name. For a column that is calculated as the result of an expression, org_table is an empty string.

- **char *db**
  The database in which the table containing the column is located, as a null-terminated string. For a column that is calculated as the result of an expression, db is an empty string.

- **char *catalog**
  The catalog name. Currently, this value is always "def".

- **char *def**
  The default value for the column, as a null-terminated string. This member of the MYSQL_FIELD structure is set only for result sets obtained by calling mysql_list_fields() (a deprecated function), and is NULL otherwise. Default values for table columns also can be obtained by executing a DESCRIBE tbl_name or SHOW COLUMNS FROM tbl_name statement and examining the result set.

- **unsigned long length**
  The length of the column, as specified in the CREATE TABLE statement used to create the table. For a column that is calculated as the result of an expression, the length is determined from the elements in the expression.

- **unsigned long max_length**
  The length of the longest column value actually present in the result set. For example, if a string column in a result set contains the values "Bill", "Jack", and "Beverly", the value of max_length for the column will be 9. Result set values are returned as strings, so this length refers to the longest string representation of the values in the result, even for non-string columns. Because the max_length value can be determined only after all the rows have been seen, it is meaningful only for result sets created with mysql_store_result() (max_length is 0 for result sets created with mysql_use_result()).

- **unsigned int name_length, org_name_length, table_length, org_table_length, db_length, catalog_length, def_length**
  The lengths of the name, org_name, table, org_table, db, catalog, and def members, respectively.

- **unsigned int flags**
  The flags member specifies attributes for the columns. Within the flags value, attributes are represented by individual bits, which may be tested via
