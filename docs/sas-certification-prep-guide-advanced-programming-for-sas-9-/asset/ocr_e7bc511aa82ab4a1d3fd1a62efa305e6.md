```
then 1.25
else 1
end;
```

PROC SQL updates each specified subset of rows differently, according to the corresponding WHEN-THEN (or ELSE) clause.

# How PROC SQL Updates Rows Based on a CASE Expression

When you specify a CASE expression, PROC SQL updates each row as follows:

+   1. In the CASE expression, PROC SQL finds the WHEN-THEN clause that contains a condition that the row matches.
+   2. The CASE expression returns the result from the matching WHEN-THEN clause to the SET clause. The returned value completes the expression in the SET clause.
+   3. The SET clause uses the completed expression to update the value of the specified column in the current row.

The use of the CASE expression is efficient because of the way PROC SQL processes the WHEN-THEN clauses. The WHEN-THEN clauses in the CASE expression are evaluated sequentially. When a matching case is found, the THEN expression is evaluated and set, and the remaining WHEN cases are not considered.

# How the Case Operand Works

In the next few sections, you will learn about the use of the CASE expression in the UPDATE statement, without and with the optional case operand:

```
CASE <case-operand>
```

# Updating Rows by Using the CASE Expression without a Case Operand

Here is an example of an UPDATE statement that uses the CASE expression for conditional processing. This example shows the form of the CASE expression that does not include the optional case operand.

# Example

Suppose a company is considering giving raises to all of its employees, with a different percentage for each employee level:

+   - level-1 employees get a 5% raise
+   - level-2 employees get a 10% raise
+   - level-3 employees get a 15% raise.

First, you create the temporary table Work.Payrollmaster3, which is a copy of Sasuser.Payrollmaster, the table containing the employee salary data. The first 10 rows of Work.Payrollmaster3 are shown below.