# True or False:

+   1. Package specifications can define only functions and procedures.
+   2. Package bodies can define variables, data types, functions, and procedures.
+   3. You define functions or procedures in package specifications and implement them in package bodies.
+   4. You define function stubs and provide their implementations in package bodies.
+   5. A forward reference is required for any function or procedure to avoid inadvertent use before its implementation in the package body.
+   6. A grant of EXECUTE on a package lets a user in another schema run a definer rights package against the definer's local data.
+   7. A SYNONYM provides an alias for a privilege.
+   8. A package must contain all autonomous and non-autonomous functions and procedures.
+   9. A package maintains a variable's value until it's aged out of the SGA or you issue a FLUSH VARIABLE variable_name statement.
+   10. You query a serially reusable package from a SELECT statement.

# Multiple Choice:

+   11. Which of the following is a PRAGMA (precompiler directive) reserved to packages? (Multiple answers possible)
+   A. AUTONOMOUS_TRANSACTION
+   B. AUTO_TRANSACTION
+   C. SERIALLY_REUSABLE
+   D. EXCEPTION_INIT
+   E. ACCESSIBLE_BY
+   
+   12. Which of the following can be defined in a package specification? (Multiple answers possible)
+   A. An object type
+   B. A record type
+   C. A function
+   D. A procedure
+   E. An autonomous function
+   
+   13. Which of the following is a publically accessible variable? (Multiple answers possible)
+   A. A variable declared in a function of a package
+   B. A variable declared in a procedure of a package
+   C. A variable declared in a package specification
+   D. A variable declared in a package body outside of a function or procedure
+   E. All of the above