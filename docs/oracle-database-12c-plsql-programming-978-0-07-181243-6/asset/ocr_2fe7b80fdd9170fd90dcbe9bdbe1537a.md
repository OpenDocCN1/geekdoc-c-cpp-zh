B and C are correct. You use a system reference cursor when you want to query data in one program and use it in another. System reference cursors are also PL/SQL-only solutions with one exception that was covered in Chapter 2, and that’s using an Implicit Record Set (IRS).

# Chapter 5

# True or False:

+   1. Conjunctive logic involves determining when two or more things are true at the same time.
+   
+   **True.** Conjunctive logic involves two or more comparisons joined by an AND keyword. Two or all of the comparisons must be true for a conjunctive statement to be true.

+   2. Inclusion logic involves determining when one or another thing is true at any time.
+   
+   **True.** Inclusion logic involves two or more comparisons joined by an OR keyword. At least one item must be found true, and when one is found true, short-circuit logic stops making any remaining comparisons.

+   3. Short-circuit logic occurs with inclusion logic.
+   
+   **True.** Inclusion logic uses short-circuit logic, which stops making comparisons once one item is found true.

+   4. Databases always rely on two-valued logic.
+   
+   **False.** Databases rely on three-valued logic because they must be capable of comparing a null value. That’s why Oracle Database and other databases support the IS [NOT] NULL reference comparison operator.

+   5. A searched CASE statement may use a string or numeric selector.
+   
+   **True.** A searched CASE statement evaluates Boolean logic, or the result of comparison operations.

+   6. A simple CASE statement can use a numeric selector.
+   
+   **True.** A simple CASE statement evaluates a numeric value, and when it finds a match in one of the WHEN clauses, it exits the CASE statement.

+   7. Conditional compilation supports conditional compilation flags.
+   
+   **True.** Conditional compilation supports any number of compilation flags.

+   8. A CONTINUE statement lets you skip the balance of an iteration through a loop.
+   
+   **True.** The CONTINUE statement instructs the program to skip the balance of an iteration cycle and return to the top of the loop.

+   9. A SELECT-INTO statement is an example of an explicit cursor.
+   
+   **False.** A SELECT-INTO statement is an implicit cursor.

+   10. The FORALL statement lets you perform bulk INSERT statements.
+   
+   **True.** The FORALL statement is the key structure for performing bulk INSERT and UPDATE statements.