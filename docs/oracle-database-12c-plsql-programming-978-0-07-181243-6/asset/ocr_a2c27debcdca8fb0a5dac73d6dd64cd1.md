C, D, and E are correct. While not an Oracle Database 12c feature, you need to convert views from their native LONG data type to a CLOB before you can use the new expand_sql_text procedure in the dbms_utility package. You can convert a LONG to a CLOB through a three-step process unless you like to read all the characters one-by-one in a loop. If you read character by character in your LONG to CLOB procedure, you don't need to fetch the LONG data type into a local variable to size it before calling the conversion procedure. The first step gets the size of the LONG data value with the LENGTH built-in, which means you query the administrative view twice. The second step requires to convert LONG to a VARCHAR2 by using the result of the LENGTH built-in and the define_column_long procedure from the dbms_sql package. The third step uses the VARCHAR2 as a call parameter to the dbms_lob.write procedure from the dbms_lob package to create a CLOB from the VARCHAR2.

+   14. Which of the following is true about which PL/SQL data types you can access in an embedded SQL statement? (Multiple answers possible)
+   A. The PL/SQL data type must be declared in a package.
+   B. The SQL statement needs to be embedded in the PL/SQL block where the type is defined.
+   C. The PL/SQL data type must be locally defined.
+   D. The PL/SQL data type may be a return from a PL/SQL function.
+   E. All of the above.

A, B, and C are correct. Oracle Database 12c lets you consume a PL/SQL associative array in a SQL statement when you meet three conditions. First, the data type must be defined in a PL/SQL package. Second, there must be a local variable that uses that data type. Third, the SQL statement must be embedded within the PL/SQL block.

+   15. Which of the following lets you access a surrogate primary key from an identity column for use in a subsequent INSERT statement as a foreign key value?
+   A. RETURN INTO
+   B. RETURNING INTO
+   C. .nextval
+   D. .currval
+   E. None of the above

B is correct. The RETURNING INTO clause lets you capture the value from an identity column.

# Chapter 3

# True or False:

+   1. A basic block in PL/SQL must have at least a null statement to compile.
+   True. Any PL/SQL block must include at least one statement, like a NULL; statement. The NULL; statement is advantageous for testing whether the blocks of code are organized correctly before embedding logic.