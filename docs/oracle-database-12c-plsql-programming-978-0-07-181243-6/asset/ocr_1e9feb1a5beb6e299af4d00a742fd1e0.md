+   **DML or row-level triggers** These triggers fire when you insert, update, or delete data from a table. You can use these types of triggers to audit, check, save, and replace values before they are changed. Automatic numbering of pseudo-numeric primary keys is frequently done by using a DML trigger.

+   **INSTEAD OF triggers** These triggers enable you to stop performance of a DML statement and redirect the DML statement. INSTEAD OF triggers are often used to manage how you write to views that disable a direct write because they're not updatable views. The INSTEAD OF triggers apply business rules, and directly insert, update, or delete rows in appropriate tables related to these updatable views.

+   **System or database event triggers** These triggers fire when a system activity occurs in the database, like the logon and logoff event triggers described in Chapter 12. These triggers enable you to track system events and map them to users.

All four trigger types are covered in depth in Chapter 12. No review section is necessary here because all four would simply repeat the preceding list.

# Summary

This chapter has reviewed the PL/SQL basics and explained how to jump-start your PL/SQL skills. The coverage should serve to whet your appetite for more exploration of PL/SQL.

# Mastery Check

The mastery check is a series of true-or-false and multiple-choice questions that let you confirm how well you understand the material in the chapter. You may check Appendix I for answers to these questions.

# True or False:

+   1. ___A basic block in PL/SQL must have at least a null statement to compile.
+   2. ___The `elsif` statement lets you branch execution in an `if` statement.
+   3. ___The `DECLARE` block is where you put all variable, cursor, and local function and procedure implementations.
+   4. ___An `EXCEPTION` block is where you put handling for errors raised in the declaration block of the same anonymous or named program unit.
+   5. ___The colon and equal sign (:=) is the only assignment operator in PL/SQL.
+   6. ___You need to provide forward-referencing stubs for local functions or procedures to avoid a procedure or function "not declared in this scope" error.
+   7. ___Oracle supports both simple and searched `case` statements.
+   8. ___Oracle supports SQL and PL/SQL collections as parameter and return value data types.
+   9. ___Packages let you define overloaded functions and procedures.
+   10. ___Database triggers run between the first phase of a DML statement and the `COMMIT` statement.