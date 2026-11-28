# Associativity

Associativity is the order in which an operator works with its operands. Associativity is either left to right or right to left. The associativity of the division operator is left to right, so it divides the operand on its left by the operand on its right. Table 3-3 shows the arithmetic operators and their associativity.

| Operator | Associativity |
|---|---|
| (unary negation) - | Right to left |
| * / % | Left to right |
| + - | Left to right |

# Grouping with Parentheses

Parts of a mathematical expression may be grouped with parentheses to force some operations to be performed before others. When a pair of parentheses is encountered, the expression inside the parentheses is evaluated before any expressions outside of it. Thus, in the following statement, a plus b is evaluated first. Then its sum is divided by 4.

```
average = (a + b) / 4;
```

Without the parentheses b would be divided by 4 before adding a to the result because the division operator has a higher precedence than the addition operator. Table 3-4 shows more expressions and their values.

| Expression | Value |
|---|---|
| (5 + 2) * 4 | 28 |
| 10 / (5 - 3) | 5 |
| 8 + 12 * (6 - 2) | 56 |
| (4 + 17) % 2 - 1 | 0 |
| (6 - 3) * (2 + 7) / 3 | 9 |

# Converting Algebraic Expressions to Programming Statements

In algebra it is not always necessary to use an operator for multiplication. C++, however, requires an operator for any mathematical operation. Table 3-5 shows some algebraic expressions that perform multiplication and the equivalent C++ expressions.