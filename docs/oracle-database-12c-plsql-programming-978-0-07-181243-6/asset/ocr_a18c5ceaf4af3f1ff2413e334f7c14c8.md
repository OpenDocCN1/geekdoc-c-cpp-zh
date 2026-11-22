Lines 16 and 17 would be on a single line normally but they're split across two lines here to accommodate the formatting of the book's text. The internal connection syntax on line 17 for Java 5 forward, and you would replace it with the following for an Oracle Database 10g database (technically no longer supported with the production release of Oracle Database 12c). When you migrate Java libraries from an Oracle Database 10g database forward to an Oracle Database 11g or 12c database, you need to change internal Oracle connection syntax.

```
15 // Create an Oracle 10g JDBC connection.
16 Connection conn = new OracleDriver().defaultConnection();
```

The PL/SQL wrapper for this library is

```
SQL> CREATE OR REPLACE FUNCTION two_signers
2 ( pv_member_id NUMBER) RETURN NUMBER IS
3 LANGUAGE JAVA
4 NAME 'TwoSingersJava.contactTrigger(java.lang.Integer) return int';
5 /
```

Line 3 designates that you have implemented the function body in Java for the two_signers function. Line 4 maps the Java data types to the native Oracle types.

The following shows you how to test all the moving parts:

```
SQL> SELECT CASE
2 WHEN two_signers(member_id) = 0 THEN 'Only one signer.'
3 ELSE 'Already two signers.'
4 END AS "Available for Assignment"
5 FROM contact c JOIN member m USING (member_id)
6 WHERE c.last_name = 'Sweeney'
7 OFFSET 1 ROWS FETCH FIRST 1 ROWS ONLY;
```

Although, you'd probably call the two_signers function from a WHERE clause. For example, you'd do so if you wanted your production code to insert data from the contact and member tables, with a WHERE clause checking for a zero value from the two_signers function.

The function on lines 2 through 9 simply concatenates two strings with a single-character white space between them. Assuming that you disable the SQLTERMINATOR in SQL*Plus, the semicolons are treated as ordinary characters in the query. You should also note that the SQL statement is run by the SQL*Plus forward slash and that the complete statement doesn't have a terminating semicolon on line 11.

Unfortunately, you can't suppress the SQLTERMINATOR value when you make calls from other programming languages. The means you need to wrap any query with an embedded function in a WITH clause as a view.