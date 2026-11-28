The conditional expression above performs the same operation as this if/else statement:

```
if (x < 0)
    y = 10;
else
    z = 20;
```

The part of the conditional expression that comes before the question mark is the condition to be tested. It's like the expression in the parentheses of an if statement. If the condition is true, the part of the statement between the ? and the : is executed. Otherwise, the part after the : is executed. Figure 4-9 illustrates the roles played by the three subexpressions.

# Figure 4-9

![](bbox=[0.3, 0.33, 0.7, 0.49])

If it helps, you can put parentheses around the subexpressions, as shown here:

```
(x < 0) ? (y = 10) : (z = 20);
```

NOTE: Because it takes three operands, the conditional operator is a ternary operator.

# Using the Value of a Conditional Expression

Remember, in C++ all expressions have a value, and this includes the conditional expression. If the first subexpression is true, the value of the conditional expression is the value of the second subexpression. Otherwise it is the value of the third subexpression. Here is an example of an assignment statement that uses the value of a conditional expression:

```
a = (x > 100) ? 0 : 1;
```

The value assigned to variable a will be either 0 or 1, depending on whether x is greater than 100. This statement has the same logic as the following if/else statement:

```
if (x > 100)
    a = 0;
else
    a = 1;
```