| Application | Example | Explanation |
| :--- | :--- | :--- |
| Avoiding integer division | `int num_students; /* number of students who took a test / int total_score; /* total of all students' test scores */ double average; average = (double)total_score / (double)num_students;` | If the assignment statement were written `average = (double) (total_score / num_students);` integer division would cause the loss of the fractional part of the average. |
| Rounding a positive number | `double x; int rounded_x; /* code to give x a value omitted */ rounded_x = (int)(x + 0.5);` | Consider cases when x's fractional part is greater than or equal to 0.5, and cases when it is less. On the left we see how 35.51 is rounded to 36; on the right how 35.12 is rounded to 35.
35.51   35.12
+0.50   +0.50
------- -------
36.01   35.62 |

You can perform arithmetic operations on characters. For example, the expression `'A' + 1` adds 1 to the code for `'A'` and its value is the next character after `'A'` which is `'B'` in ASCII.

# Expressions with Multiple Operators

In our programs so far, most expressions have involved a single arithmetic operator; however, expressions with multiple operators are common in C. Expressions can include both unary and binary operators. **Unary operators** take only one operand. In these expressions, we see the unary negation (-) and plus (+) operators.

*unary operator* an operator with one operand

```
x = -y;
p = +x * y;
```

*binary operator* an operator with two operands

**Binary operators** require two operands. When + and - are used to represent addition and subtraction, they are binary operators.

```
x = y + z;
z = y - x;
```

To understand and write expressions with multiple operators, we must know the C rules for evaluating expressions. For example, in the expression `x + y / z`, is + performed before or / is it performed after /? Is the expression `x * y / z` evaluated as `(x / y) * z` or as `x / (y * z)`? Verify for yourself that the order of evaluation does make a difference by substituting some simple values for x, y, and z. In both of