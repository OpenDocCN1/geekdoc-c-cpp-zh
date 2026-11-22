You can use it like this:

```
DECLARE
error VARCHAR2(64);
BEGIN
FOR i IN 1..ora_server_error_depth LOOP
error := ORA_SERVER_ERROR_MSG(i);
END LOOP;
END;
```

# ORA_SERVER_ERROR_NUM_PARAMS

The ORA_SERVER_ERROR_NUM_PARAMS function takes no formal parameters. The function returns the count of any unsubstitutable strings from error messages as a PLS_INTEGER data type. For example, an error format could be "Expected %s, found %s." The code sample for the ORA_SERVER_ERROR_PARAM function shows how you can use it.

# ORA_SERVER_ERROR_PARAM

The ORA_SERVER_ERROR_PARAM function takes one formal parameter, which is the position in an error message, where 1 is the first occurrence of a string in the error message. It returns an error message text as a VARCHAR2 data type. You can use it like this:

```
DECLARE
param VARCHAR2(32);
BEGIN
FOR i IN 1..ora_server_error_depth LOOP
FOR j IN 1..ora_server_error_num_params(i) LOOP
param := ORA_SERVER_ERROR_PARAM(j);
END LOOP;
END LOOP;
END;
```

# ORA_SQL_TXT

The ORA_SQL_TXT function takes one formal parameter. The formal parameter is also returned because it is passed by reference as an OUT mode list of VARCHAR2 variables. The formal parameter data type is defined in the dbms_standard package as ora_name_list_t. The ora_name_list_t is a table of VARCHAR2 (64) data types. The function returns the number of elements in the list indexed by a PLS_INTEGER data type. The list contains the substrings of the processed SQL statement that triggered the event. The coding example is shown with the ORA_PARTITION_POS function.

# ORA_SYSEVENT

The ORA_SYSEVENT function takes no formal parameters. The function returns the system event that was responsible for firing the trigger as a VARCHAR2 data type. You can use it like this:

```
BEGIN
INSERT INTO logging_table
VALUES (ORA_SYSEVENT||' fired the trigger.');
END;
```