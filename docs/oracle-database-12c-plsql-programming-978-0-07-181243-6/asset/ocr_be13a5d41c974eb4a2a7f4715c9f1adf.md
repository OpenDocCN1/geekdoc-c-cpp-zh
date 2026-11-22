D. The index value returned by the LAST function
E. All of the above
A, B, and D are correct. The FIRST function returns the lowest boundary element. The LAST function returns the highest boundary element. The COUNT function also returns the highest boundary element (when the index is numeric) because collections use 1-based numbering.

+   15. Which of the following collections work in SQL and PL/SQL contexts? (Multiple answers possible).
+   A. Varray collections of scalar data types
+   B. Varray collections of record data types
+   C. Table collections of scalar data types
+   D. Table collections of object data types
+   E. All of the above
+   A, C, and D are correct. A varray or table collection can work in SQL and PL/SQL contexts when the base data type is a scalar or object data type.

# Chapter 7

# True or False:

+   1. Oracle PL/SQL programming requires you to understand how to capture and analyze both compile-time errors and runtime errors.
+   True. You need to understand how to analyze and capture compile-time errors to make sure you can compile your code. You need to understand how to analyze and trap runtime errors.

+   2. A compile-time error may occur when you try to run an anonymous block program.
+   True. Compile-time means the same thing for both anonymous block and named block programs. It's the time where the program is parsed and compiled into p-code. Any failure during parsing is a compile time error.

+   3. A runtime error may occur when you try to compile a stored procedure.
+   False. A runtime error can only occur after you've successfully compiled a stored procedure. A compile-time error can occur when you try to create or replace a procedure.

+   4. A runtime error may occur when you call a stored procedure.
+   True. A runtime error may occur when you call a stored procedure.

+   5. A THROW command raises a runtime exception.
+   False. A RAISE statement or RAISE_APPLICATION_ERROR function call raises a runtime exception. A THROW command raises an exception in Java, not in PL/SQL.

+   6. It's possible to declare a user-defined exception variable with the same error code as a predefined exception.
+   True. It's possible to declare a user-defined exception variable with the same error code as a predefined exception. You'll want to do so when you don't have a predefined exception to handle the error code.