Line 2 takes a single input parameter. A call to the runtime_error function passes any valid VARCHAR2 string (that's up to 32,768 bytes when the MAX_STRING_SIZE is set to EXTENDED). That's possible because formal parameters of functions or procedures have no physical size limit. Formal VARCHAR2 parameters inherit their size from the calling parameters.

Inside the function, you assign the formal parameter to a one-character lv_input variable. The assignment raises a runtime exception when the input is greater than a one-character string.

You can call this function in SQL by using it as a SELECT-list element of a query, like:

```
SQL> SELECT runtime_error ('AB') FROM dual;
```

It generates the following unhandled exception:

```
SELECT runtime_error ('AB') FROM dual;
*
ERROR at line 1:
ORA-06502: PL/SQL: numeric or value error character string buffer too small
ORA-06512: at "PLSQl.RUNTIME_ERROR", line 3
```

This section has demonstrated that you should make dynamic assignments in execution blocks because PL/SQL doesn't catch dynamic assignment errors in local exception handlers.

> **TIP** Good PL/SQL coding practices avoid dynamic assignments in declaration blocks.

# Review Section

This section has described the following points about exception types and scope:

+   - Compile-time errors typically are typing errors, and they occur during the parsing of PL/SQL programs. They can include errors with lexical units, and they can be the misspelling or misuse of identifiers as variable names. The misspelled or misused identifiers are typically keywords or reserved words in SQL or PL/SQL languages.
+   - A compile-time error may point to one of three locations: the first character of the next line, when the error occurs as the last element of the preceding line; a character immediately following the error on the same line; or the beginning of the declaration block, for a nonparsing error.
+   - Runtime errors occur after the program is parsed and literal values are assigned to local variables.
+   - Runtime errors can occur in the declaration, execution, or exception blocks.
+   - Runtime errors thrown in the execution block are handled by the local exception block.
+   - Runtime errors thrown in the declaration or exception block can't be handled by local exception blocks.