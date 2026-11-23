Because multiplication and division have the same level of precedence, these two operations in this expression are performed from left to right. Thus, the multiplication is performed before the division. On the other hand, consider the expression

```
3 / 4 * 100
```

If we test this expression using the println() function

```
println(3 / 4 * 100);
```

we see from the console output that this expression evaluates to

```
0
```

In this expression, the division is performed before the multiplication. Because 3 / 4 is integer division, the resulting quotient is zero. Thus, when the multiplication operation is performed next, the resulting product is also zero.

# Using Parentheses

Consider using parentheses whenever a single expression contains two or more operators. Parentheses not only remove the need to rely on the default rules for the order of operations but also improve the readability of the expression.

For example, in the following expression,

```
3 * 2 + 5
```

parentheses are not required for the multiplication operation to be performed before the addition operation, because multiplication has higher precedence than addition. However, if parentheses are added anyway, the result is an expression that is less ambiguous and easier to read:

```
(3 * 2) + 5
```

# Variables

So far, we have been using specific values in our program statements.

Examples:

+   10 is an example of an int value.

+   10.5 is an example of a float value.

In addition to using specific values, Processing allows us to create and use variables. A variable in computer programming has some similarity to the way that a variable is used in algebra, where an expression such as