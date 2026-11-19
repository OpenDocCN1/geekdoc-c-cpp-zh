When the switch causes a jump to a case label whose value matches the integralExpression, statements are executed from that point on until the end of the switch block or a branching statement (e.g. break) is reached.

The optional default label is the jump destination when the integralExpression does not match a case label value. If default is omitted and no matching case label exists, then the jump destination is nextStatement.

The integralExpression must be an expression that evaluates to an integer. Each case label, except default, must be an integer constant.1

Any switch statement such as the previous one can be rewritten as a long if ... else statement. However, the runtime performance of a switch is considerably better because it requires only a single comparison and performs only one branch:

```
if (integralExpression == value1)
    statement1;
else if (integralExpression == value2)
    statement2;
...
else if (integralExpression == valuen)
    statementn;
else
    defaultStatement;
```

> **NOTE**
> Long compound conditional statements and switch statements should be avoided in object-oriented programming (unless they are isolated in factory code) because they tend to make functions complex and hard to maintain.
> If each case can be rewritten as a method of a different class, you can use the Strategy pattern (and the virtual table) instead of writing your own switch statement.

# 19.2.2.1 Exercises: Selection Statements

Be the computer and predict the output of Example 19.1. Then run it and compare your predicted output with the output produced by the computer.

* case labels are not the same as goto labels, which are used as destinations for the infamous goto statement. goto labels must be identifiers. In particular, they cannot be integers.