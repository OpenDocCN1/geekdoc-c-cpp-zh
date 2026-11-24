# Definition

The while loop is the most simple of the loops in Python. The syntax for the loop is as follows:

```
while <Boolean expression>:
    stmt1
    stmt2
    ...
    stmtn
stmtn
```

The manner in which this gets executed is as follows:

+   1) Evaluate the Boolean expression.
+   2) If it's true
+      a) Go ahead and execute stmt1 through stmtn, in order.
+      b) Go back to step 1.
+   3) If the Boolean expression is false, skip over the loop and continue to stmtA.

The key to repetition is that if the Boolean expression is true, after we complete the statements inside of the while, we check the Boolean expression again instead of continuing. (In an if statement we would have continued on.)

# Flow Chart Representation

Here is a flow chart representing of the following code segment:

```
while <Boolean expression>:
    stmt1
    stmt2
stmt3
```