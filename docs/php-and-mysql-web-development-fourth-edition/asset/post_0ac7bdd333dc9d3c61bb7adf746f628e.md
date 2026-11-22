
```
if (mysql_stmt_errno(stmt) == 0)
    printf("Everything is okay\n");
else
    printf("Something is wrong\n");
```

### const char *mysql_stmt_error(MYSQL_STMT *stmt)

Returns a null-terminated string that contains an error message for the most recently invoked prepared statement routine that returned a status. The return value is the empty string if no error occurred (this is the zero-length string '', not a NULL pointer). Although normally you call mysql_stmt_error() after you already know an error occurred, the return value itself can be used to detect the occurrence of an error:

```
const char *err = mysql_stmt_error(stmt);
if (err[0] == '\0')
    /* empty string? */
    printf("Everything is okay\n");
else
    printf("Something is wrong\n");
```

### const char *mysql_stmt_sqlstate(MYSQL_STMT *stmt)

Returns a null-terminated string that contains an SQLSTATE error code for the most recently invoked prepared statement routine that returned a status. This code is a five-character string. SQLSTATE values are taken from the ANSI SQL and ODBC standards. A value of '00000' means 'no error.' A value of 'HY000' means 'general error.' This value is used for those MySQL errors that have not yet been assigned more-specific SQLSTATE codes.

```
if (strncmp(mysql_stmt_sqlstate(stmt), "00000", 5) == 0)
    printf("Everything is okay\n");
else
    printf("Something is wrong\n");
```

## G.3.9.2 Prepared Statement Construction and Execution Routines

The functions in this section enable you to send prepared SQL statements to the server. Each string must consist of a single SQL statement, and should not end with a semicolon character (';') or a \g sequence. ';' and \g are conventions of the mysql client program, not of the C client library.

For an example program that demonstrates how to use many of these functions, see Section 7.9, "Using Server-Side Prepared Statements."

### my_bool mysql_stmt_bind_param(MYSQL_STMT *stmt, MYSQL_BIND *bind_array)

Given a prepared statement handler, stmt, the mysql_stmt_bind_param() function binds a set of data values to the ? placeholders in the statement. bind_array is the address of an array of MYSQL_BIND structures. There must be one structure in the array for each placeholder in the prepared statement. mysql_stmt_bind_param() returns zero if the bind operation was successful and non-zero otherwise.

### my_bool mysql_stmt_close(MYSQL_STMT *stmt)

Closes the prepared statement handler and deallocates any resources associated with it. This includes canceling any results that might be pending for the handler. mysql_stmt_close() returns zero for success and non-zero otherwise. After closing a statement handler, do not attempt to use it for further operations. If the server still has prepared statements that are associated with a given client connection when the connection closes, it discards those statements.

### MYSQL_STMT *mysql_stmt_init(MYSQL *conn)

Allocates and initializes a MYSQL_STMT handler. Returns a pointer to the handler, or NULL if the handler could not be allocated. You should release the handler with mysql_stmt_close() when you are done with it.

### int mysql_stmt_execute(MYSQL_STMT *stmt)

Executes the prepared statement associated with the given statement handler. Returns zero if the statement was executed successfully and non-zero otherwise. Before executing the statement, you must bind data values to it by calling mysql_stmt_bind_param() if the statement contains any ? placeholders. After a successful execution, determine the result of the statement according to whether it returns a result set. For statements that return no result set, call mysql_stmt_affected_rows() to determine the number of rows inserted, deleted, or updated. For statements that return a result set, metadata becomes available and can be retrieved with mysql_stmt_result_metadata(). To fetch the results, use mysql_stmt_bind_result() to bind result buffers to columns, mysql_stmt_fetch() to retrieve rows, and mysql_stmt_free_result() to free the result set.

### int mysql_stmt_prepare(MYSQL_STMT *stmt, const char *stmt_str, unsigned long length)

Given an SQL statement specified as a counted string, mysql_stmt_prepare() sends the statement to the server to be prepared for later execution and associates the statement handler, stmt, with the prepared statement. The statement text is given by stmt_str, and its length is indicated by length. The string may contain binary data (including null bytes).

mysql_stmt_prepare() returns zero for success and non-zero for failure.

The statement can contain '?' characters as parameter markers to indicate where data values should be bound to the statement when it is executed later.

- my_bool mysql_stmt_reset(MYSQL_STMT *stmt)

Reset the prepared statement handler to the state that it has after calling mysql_stmt_prepare().

- MYSQL_RES *mysql_stmt_result_metadata(MYSQL_STMT *stmt)

After a successful call to mysql_stmt_execute(), mysql_stmt_result_metadata() returns metadata about the columns that result from the statement if it is one that returns a result set. The return value is a pointer to a MYSQL_RES structure. The result set structure is similar to that for a non-prepared statement that you obtain after invoking mysql_store_result(), except that it does not contain any data. You can obtain information about the columns by passing the structure pointer to functions that take a MYSQL_RES argument such as mysql_fetch_field(), mysql_fetch_fields(), and mysql_num_fields(). When you are done with the structure, pass it to mysql_free_result() to dispose of it.

If the prepared statement is not one that returns a result set, mysql_stmt_result_metadata() returns NULL to indicate that no metadata information is available.

- my_bool mysql_stmt_send_long_data(MYSQL_STMT *stmt, unsigned int param_num, const char *data, unsigned long length)

This function can be used to send long BLOB or TEXT values a piece at a time. param_num indicates which parameter the call applies to. It can range from 0 to mysql_stmt_param_count(stmt)-1. data is a pointer to the buffer containing the data to send, and length indicates how many bytes to send.

## G.3.9.3 Prepared Statement Result Set Processing Routines

When executing a prepared statement produces a result set, the functions in this section enable you to retrieve the set and access its contents.

For an example program that demonstrates how to use many of these functions, see Section 7.9, "Using Server-Side Prepared Statements."

- my_ulonglong mysql_stmt_affected_rows(MYSQL_STMT *stmt)

This function is the prepared statement equivalent of mysql_affected_rows(), except that you call it after invoking mysql_stmt_execute(). For statements that return a result set, mysql_stmt_affected_rows() returns the number of rows inserted, deleted, or updated by executing the statement. For statements that return a result set, this function acts like mysql_num_rows().

mysql_stmt_affected_rows() returns a my_ulonglong value; see the note about printing values of this type in Section G.2.1, "Scalar Data Types."

- my_bool mysql_stmt_attr_get(MYSQL_STMT *stmt, enum enum_stmt_attr_type attr_type, void *attr)

Gets a prepared statement handler attribute. attr_type indicates which attribute to set. See the description of mysql_stmt_attr_set() for a description of the allowable attr_type attribute values. attr is a pointer to a variable into which the attribute value should be written. (Exception: Before MySQL 5.1.7, pass a pointer to an unsigned int rather than to a my_bool when getting the STMT_ATTR_UPDATE_MAX_LENGTH attribute).

```
my_bool attr;
if (mysql_stmt_attr_get(stmt, STMT_ATTR_UPDATE_MAX_LENGTH, &attr) == 0)
    printf("Attribute gotten successfully\n");
else
    printf("Could not get attribute\n");
```

mysql_stmt_attr_get() returns zero if the attribute was obtained successfully, non-zero if the attribute return is unknown.

- my_bool mysql_stmt_attr_set(MYSQL_STMT *stmt, enum enum_stmt_attr_type attr_type, const void *attr)

Sets a prepared statement handler attribute. attr_type indicates which attribute to set, and attr is a pointer to a variable that contains the value of the attribute.

attr_type may be any of the following values:

- STMT_ATTR_UPDATE_MAX_LENGTH controls whether mysql_stmt_store_result() calculates the max_length metadata value for result set columns. To enable or disable this attribute, pass an attr value that points to a my_bool that is set to true or false. By default, max_length calculation is disabled.
