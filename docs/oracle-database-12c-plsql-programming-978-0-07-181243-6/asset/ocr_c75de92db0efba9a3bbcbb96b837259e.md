```
34 dbms_sql.close_cursor(c);
35 dbms_output.put_line('Rows Inserted [' || fdbk || ']');
36 END;
37 /
```

Unless you set the CLIENT_INFO column value, this script should insert one row with a –1 in the last_updated_by column. As you tell from the statement, typing SQL statements into a variable is tedious and a bookkeeping feat when successful. You raise an ORA–01756 error, which says ‘quoted string not properly terminated,’ when you fail to get all the single quotes matched.

Colons inside dynamic SQL statements are indicators of placeholders. When dbms_sql.parse parses a statement string, it marks placeholders as bind value targets. If you fail to call either the bind_array or bind_variable procedure before you execute the parsed statement, it would fail due to the missing bind variable. You bind scalar variables by calling the bind_variable procedure, and you bind nested tables by calling the bind_array procedure.

You should use CHAR (58) in lieu of the colon when you want to insert a colon as text, because the parser doesn’t interpret it as a bind variable. That’s what I’ve done on line 12. While the parsed output string contains a colon, the parsing process didn’t trigger a substitution.

All the dbms_sql command syntax mirrors the syntax in the DDL example in the preceding section. You have now seen how to create and implement dynamic SQL statements by creating and executing conditionally constructed strings.

# ## Dynamic Statements with Input Variables

The prior section demonstrated how you dynamically piece strings together to build a statement. That is a cumbersome process, and as you might guess, there is a better way. This section discusses dbms_sql Method 2, which allows you to bind variables into statements.

You generally know the statement structure of your DML statements when you write a PL/SQL block. You can actually write your dynamic statements like a function, with input values. You call these input variables placeholders instead of formal parameters. Inside the statements they act as bind variables, and you may find many people calling them that.

Writing a DDL or DML statement that uses placeholders is much easier than gluing strings together through concatenation. dbms_sql Method 2 from Table 13-1 provides this feature. Table 13-2 lists some errors that can occur when using placeholders and bind variables.

You should also note that you can implement a PL/SQL block with dbms_sql. The only caveat is that you terminate the string with a semicolon. This is a departure from how ordinary SQL statements work. The difference occurs because the closing semicolon terminates the PL/SQL block. A semicolon acts as an execution instruction for a SQL statement. You will see an example of this approach in the next section, “Dynamic Statements with Input and Output Variables.”

The following example re-implements the INSERT statement from the prior section. This time it uses replacement variables. The anonymous block is rewritten as a stand-alone procedure. After creating the procedure, you can insert new items into the item table through the procedure.

The following is the stand-alone procedure that implements IN mode placeholders or bind variables:

```
SQL> CREATE OR REPLACE PROCEDURE insert_item
 2 ( pv_asin VARCHAR2
 3 , pv_title VARCHAR2
 4 , pv_subtitle VARCHAR2 := NULL
 5 , pv_itype VARCHAR2 := 'DVD_WIDE_SCREEN'
```