![](bbox=[0.292, 0.062, 0.882, 0.248])

Figure 4-22 Typical execution of the DivisionBasedOnMajor program

# Making Decisions Using the switch Statement

+   1. In a switch statement, the keyword case is followed by one of the possible values that might equal the switch expression, and a colon follows the value.\n2. The keyword break always terminates a switch structure at the end of each case.\n3. A switch statement does not need to contain a default case.

The False statement is #2. The keyword break usually terminates a switch structure at the end of each case.

# Using the Conditional Operator

The conditional operator is used as an abbreviated version of the if-else statement; it requires three expressions separated with a question mark and a colon. Like the switch structure, using the conditional operator is never required. Rather, it is simply a convenient shortcut, especially when you want to use the result immediately as an expression. The syntax of the conditional operator is:

```
testExpression ? trueResult : falseResult;
```

The first expression, testExpression, is evaluated as true or false. If it is true, then the entire conditional expression takes on the value of the expression following the question mark (trueResult). If the value of the testExpression is false, then the entire expression takes on the value of falseResult. For example, consider the following statement:

Unary operators use one operand; binary operators use two. The conditional operator ?: is ternary because it requires three arguments: a test expression and true and false result expressions. The conditional operator is the only ternary operator in C#.