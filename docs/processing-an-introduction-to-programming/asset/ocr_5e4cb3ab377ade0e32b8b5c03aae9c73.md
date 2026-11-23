```
side = 100 / 4;
rect(0, 0, side, side);
println(side);
```

We now have an assignment statement with an arithmetic expression on the right-hand side of the assignment operator (=):

```
side = 100 / 4;
```

It is important to understand that whenever an assignment statement contains an expression:

+   1) The expression on the right-hand side of the assignment operator (=) will always be evaluated first.
+   2) After the evaluation of the expression is complete, the value that is the result of this evaluation is assigned to the variable on the left-hand side.

For example, in the current assignment statement, the expression on the right-hand side is evaluated first.

![](bbox=[0.38, 0.46, 0.62, 0.49])

This particular expression evaluates to the int value 25:

![](bbox=[0.38, 0.54, 0.62, 0.57])

The evaluation of the right-hand side is complete. We now have a single int value on the right-hand side. Thus, our assignment statement has essentially become

![](bbox=[0.4, 0.64, 0.6, 0.67])

Both the variable on the left-hand side of the assignment operator and the value on the right-hand side are of type int.

![](bbox=[0.4, 0.72, 0.6, 0.75])

This means that this assignment statement will successfully store the int result from the right-hand side, 25, in the int variable on the left-hand side of the assignment operator, side. We can visualize this assignment operation as

![](bbox=[0.4, 0.84, 0.6, 0.87])

And we can visualize the result of this assignment statement as