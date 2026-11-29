rizes these rules of operator precedence. The table will be expanded as additional operators are introduced. Appendix A provides the complete precedence chart.

# 3.8.4 Sample Algebraic and C# Expressions

Now let's consider several expressions in light of the rules of operator precedence. Each example lists an algebraic expression and its C# equivalent. The following is an example of an arithmetic mean (average) of five terms:

```
Algebra: m = (a + b + c + d + e) / 5
C#: m = (a + b + c + d + e) / 5;
```

The parentheses are required because division has higher precedence than addition. The entire quantity (a + b + c + d + e) is to be divided by 5. If the parentheses are erroneously omitted, we obtain a + b + c + d + e / 5, which evaluates to the incorrect expression

```
a + b + c + d + e / 5
```

The following is an example of the equation of a straight line:

```
Algebra: y = mx + b
C#: y = m * x + b;
```

No parentheses are required. The multiplication operator is applied first, because multiplication has a higher precedence than addition. The assignment occurs last, because it has a lower precedence than multiplication or addition.

The following example contains remainder (%), multiplication, division, addition and subtraction operations:

```
Algebra: z = p % q / w / x - y
C#: z = p % q / w / x - y;
6 1 2 4 3 5
```

The circled numbers under the statement indicate the order in which C# applies the operators. The multiplication, remainder and division operations are evaluated first in left-to-right order (i.e., they associate from left to right), because they have higher precedence than addition and subtraction. The addition and subtraction operations are evaluated next. These operations are also applied from left to right.

# Evaluation of a Second-Degree Polynomial

To develop a better understanding of the rules of operator precedence, consider the evaluation of a second-degree polynomial (y = ax^2 + bx + c):

```
y = a * x * x + b * x + c;
6 1 2 4 3 5
```