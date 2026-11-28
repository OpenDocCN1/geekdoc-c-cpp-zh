What value will be stored in outcome? It could be assigned either 6 or 14, depending on whether the addition operation or the division operation takes place first. The answer is 14 because the division operator has higher precedence than the addition operator. This is exactly the same as the operator precedence found in algebra.

Mathematical expressions are evaluated from left to right. However, when there are two operators and one has higher precedence than the other, it is done first. Multiplication and division have higher precedence than addition and subtraction, so the example statement works like this:

+   - First, 6 is divided by 3, yielding a result of 2.
+   - Then, 12 is added to 2, yielding a result of 14.
+   - Finally, 14 is stored in the outcome variable.

These steps could be diagrammed in the following way:

```
outcome = 12 + 6 / 3
outcome = 12 + 2
outcome = 14
```

Table 3-1 shows the precedence of the arithmetic operators. The operators at the top of the table have higher precedence than the ones below them.

| ( ) | | Expressions within parentheses are evaluated first |
| --- | --- | --- |
| - | unary | Negation of a value, e.g., -6 |
| * / % | binary | Multiplication, division, and modulus |
| + - | binary | Addition and subtraction |

The multiplication, division, and modulus operators have the same precedence. This is also true of the addition and subtraction operators. Table 3-2 shows some expressions with their values.

| Expression | Value |
| --- | --- |
| 5 + 2 * 4 | 13 |
| 10 / 2 - 3 | 2 |
| 8 + 12 * 2 - 4 | 28 |
| 4 + 17 % 2 - 1 | 4 |
| 6 - 3 * 2 + 7 - 1 | 6 |