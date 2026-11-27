# ## Associativity

An operator’s _associativity_ is either left to right, or right to left. If two operators sharing an operand have the same precedence, they work according to their associativity. Table 3-3 lists the associativity of the arithmetic operators. As an example, look at the following expression:

```
5 - 3 + 2
```

Both the – and + operators in this expression have the same precedence, and they have left to right associativity. So, the operators will work from left to right. This expression is the same as:

```
((5 - 3) + 2)
```

Here is another example:

```
12 / 6 * 4
```

Because the / and * operators have the same precedence, and they have left to right associativity, they will work from left to right. This expression is the same as:

```
((12 / 6) * 4)
```

| Operator | Associativity |
|---|---|
| (unary negation) - | Right to left |
| * / % | Left to right |
| + - | Left to right |

# ## Grouping with Parentheses

Parts of a mathematical expression may be grouped with parentheses to force some operations to be performed before others. In the following statement, the sum of `a + b` is divided by 4.

```
result = (a + b) / 4;
```

Without the parentheses, however, `b` would be divided by 4 and the result added to `a`. Table 3-4 shows more expressions and their values.

| Expression | Value |
|---|---|
| (5 + 2) * 4 | 28 |
| 10 / (5 - 3) | 5 |
| 8 + 12 * (6 - 2) | 56 |
| (4 + 17) % 2 - 1 | 0 |
| (6 - 3) * (2 + 7) / 3 | 9 |