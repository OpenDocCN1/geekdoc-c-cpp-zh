+   1) The initial statement is executed.
+   2) The Boolean expression is evaluated.
+   3) If it's true, we execute stmt followed by the increment statement. Then we proceed back to 2.
+   4) If the Boolean expression is false, we are done with the statement and continue execution after the for loop.

Although the initial statement and increment statement can be any regular C statements, typically the initial statement sets the counting variable to its first value and the increment statement changes the counting variable for the next loop iteration.

Just as with the previous looping constructs, most of the time, a for loop's body contains more than one statement in a block of statements:

```
for (<init stmt>; <boolean expression>; <inc stmt>) {
    stmt1;
    stmt2;
    ...
    stmtN;
}
```

This works as one might imagine – if the Boolean expression is true, all the statements stmt1 through stmtN are executed in order before arriving at the increment statement.

It's important to note that the only parts of the construct that are required are the keyword for, the parentheses and the two semicolons. Thus,

```
for (;;)
    stmt;
```

is completely legal and frequently used by C programmers.

# Flow Chart Representation

Here is the flow chart representation for the segment of generic code shown below:

```
for (<init stmt>; <boolean expression>; <inc stmt>) {
    stmt1;
    stmt2;
}
stmt3;
```