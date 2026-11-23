Let’s take a closer look at the effect of this statement. As always, any *expression* on the right-hand side of the assignment operator (=) is always evaluated first:

```
balance = balance - expense;
```

Again, you may prefer to put a pair of parentheses around the expression on the right-hand side of the assignment operator if you find this makes this assignment statement easier to understand:

```
balance = (balance - expense);
```

When this expression is evaluated, a copy of the value currently stored in the `balance` variable is retrieved. We can visualize this as

![](bbox=[0.15, 0.335, 0.85, 0.395])

A copy of the value currently stored in the `expense` variable is also retrieved. We can visualize this as

![](bbox=[0.15, 0.455, 0.85, 0.515])

These retrieved values can now be used in the subtraction operation. We can visualize this operation as

```
balance = [10 - 2]:
```

The subtraction operation is then performed, producing a result. We can visualize the result of this operation as

```
balance = [8 expense]:
```

Now that the evaluation of the expression on the right-hand side of the assignment statement is complete, the result can be stored in the variable on the left-hand side. Thus, in this particular case, the result becomes the new value of the `balance` variable. We can visualize this assignment operation as

![](bbox=[0.32, 0.855, 0.68, 0.915])