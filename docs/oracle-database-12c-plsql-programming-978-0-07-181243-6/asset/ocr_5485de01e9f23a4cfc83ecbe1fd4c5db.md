| Exception Name | Error Code | Definition |
| :--- | :--- | :--- |
| ACCESS_ERROR | ORA-22925 | Occurs when you attempt to write more than the maximum size allowed for a LOB column. |
| INVALID_ARGVAL | ORA-21560 | Occurs when you pass a null value or a value outside of the 1-4G range. |
| INVALID_LOCATOR | ORA-22275 | Occurs when you pass an invalid LOB locator value. |
| INVALID_DIRECTORY | ORA-22287 | Occurs when you attempt to read or write to a virtual database directory that no longer translates to a valid file system directory. |
| NOEXIST_DIRECTORY | ORA-22285 | Occurs when you attempt to read or write to a virtual database directory that doesn't exist. |
| NOPRIV_DIRECTORY | ORA-22286 | Occurs when you attempt to read or write to a virtual database directory and you have not been granted the appropriate access privilege. |
| OPEN_TOOMANY | ORA-22290 | Occurs when you attempt to open more files than are allowed for the instance. |
| OPERATION_FAILED | ORA-22288 | Occurs when you attempt to access a file that doesn't exist, or a file to which the Oracle user doesn't have read or write privileges. |
| UNOPENED_FILE | ORA-22289 | Occurs when you try to perform operations on an external file before you've opened it. |

TABLE 10-7. DBMS_LOB Package Exceptions

# Opening and Closing Methods

The opening and closing methods apply to all LOB data types. You have a function to check whether a file is already open, and procedures to open and close LOB data types.

# CLOSE Procedure

You call the CLOSE procedure to close a LOB. This is a pass-by-reference procedure for the LOB locator parameter. It requires that you define an appropriate LOB variable in the block where you call the procedure. You can't close a LOB unless it is already opened without raising an ORA-22289 exception.

The overloaded procedure has the following prototypes:

```
CLOSE(file_loc => bfile_locator)
CLOSE(lob_loc => blob_locator)
CLOSE(lob_loc => clob_locator)
```

You can find examples of the close function in the load_clob_from_file.sql and load_blob_from_file.sql files, which are available on the publisher's website.