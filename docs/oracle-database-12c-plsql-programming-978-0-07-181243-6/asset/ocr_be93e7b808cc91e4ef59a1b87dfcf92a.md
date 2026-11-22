15. Which of the following guarantees variables are fresh each time you call a package?
(Multiple answers possible)
A. A declaring variables in an autonomous function
B. A declaring variables in a local procedure
C. A declaring variables in a local function
D. A declaring variables outside a function or procedure in a package body
E. A declaring variables outside a function or procedure in a package specification

A, B, and C are correct. Only variables defined as local variables are truly private. They are refreshed each time the function or procedure is called. Package specification and package body variables have values that persist until they age out of the SGA.

# Chapter 10

True or False:

+   1. CLOB and NCLOB data types are object types and require explicit construction in a SQL context.
+   True. CLOB and NCLOB data types are object types and require explicit construction in a SQL context.
+   
+   2. CLOB and NCLOB data types are subclasses to a generic LOB class.
+   False. CLOB and NCLOB data types are not subclasses to a generic LOB class.
+   
+   3. The BLOB data type holds binary streams.
+   True. The BLOB data type may hold binary streams but may also hold character streams. As a rule, BLOB data types hold only binary streams.
+   
+   4. You can assign a string literal to a CLOB inside a VALUES clause of an INSERT statement.
+   False. You can't assign a string literal to a CLOB or NCLOB inside a VALUES clause of an INSERT statement. You must push the string through a stored function that creates a temporary CLOB and returns a CLOB data type.
+   
+   5. A stored function can convert a LONG data type to a CLOB data type.
+   True. A stored function can convert a LONG data type to a CLOB data type, an example of which is provided in the sidebar “Converting a LONG to a CLOB.”
+   
+   6. The empty_blob function supports the CLOB, NCLOB, and BLOB data types.
+   False. The empty_clob function supports the CLOB and NCLOB data types but not the BLOB data type. You must use the empty_blob function when you work with BLOB data types.
+   
+   7. You can assign strings of hexadecimal values to BLOB variables in a PL/SQL context.
+   True. You can assign hexadecimal values to a BLOB variable in either a SQL or PL/SQL context.