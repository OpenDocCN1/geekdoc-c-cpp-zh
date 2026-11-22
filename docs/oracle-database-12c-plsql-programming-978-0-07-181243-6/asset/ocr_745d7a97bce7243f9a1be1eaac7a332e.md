```
/* Convert a LONG return type to a CLOB. */
lv_input_view := long_to_clob(pv_view_name, LENGTH(lv_long_view));

/* Send in the view text and receive the complete text. */
dbms_utility.expand_sql_text(lv_input_view, lv_output_view);

/* Return the output CLOB value. */
RETURN lv_output_view;
END;
/
```

While it pains me to use LONG data types (true dinosaurs in the Oracle database), doing so is necessary to show you how to use this cool feature. Line 9 declares a lv_long_view variable that uses the LONG data type. Although the parameterized cursor is overkill, good practices should be consistently reinforced. A SELECT-INTO statement can't replace it because you can't use a SELECT-INTO statement with a LONG data type. The FETCH INTO clause does support the assignment of a LONG data type, and that's why we make left-to-right assignment on line 20.

Next, we call our long_to_clob function with a view_name and the length of the view's text column. Although this is a double query to the catalog, because our long_to_clob remakes the query, the double query is necessary to avoid a character-by-character assignment from the LONG data type to a CLOB data type. Oracle doesn't provide many options when working with LONG data types. For example, the to_clob function doesn't accept a LONG data type as a call parameter.

Check the full details of the long_to_clob function in Chapter 10. The short version is that it leverages the dbms_sql and dbms_lob packages to convert a LONG to a CLOB data type. You can find more about the dbms_sql package in Chapter 13. Chapter 10 covers the dbms_lob package and how you work with large objects.

Line 27 calls the expand_sql_text procedure, and line 30 returns an outbound CLOB from the expand_sql_text procedure. The result of the function gives you a CLOB, which contains the full query based on tables. Once you have it, you need to analyze its performance.

# DBMS_SQL Adds a New Formal Schema to the PARSE Procedure

The dbms_sql package adds a new formal schema to the parse procedure. The parse procedure now resolves unqualified object names. This lets a definer rights program unit control the name resolution of dynamic SQL statements that it runs. For example, it now lets you issue a DROP TABLE statement from within a stored procedure when you use the dbms_sql.parse procedure.

# PL/SQL Functions in SQL WITH Clause

Oracle Database 12c introduces PL/SQL functions inside the WITH clause. The only catch comes when you try to run them, because they have embedded semicolons. Let's say you run the command from inside SQL*Plus. You would first disable the default SQL terminator, a semicolon (;), with this SQL*Plus command:

```
SET SQLTERMINATOR OFF
```