# # Operator Precedence

It is possible to build mathematical expressions with several operators. The following statement assigns the sum of 17, a, 21, and y to the variable answer.

```
answer = 17 + a + 21 + y;
```

Some expressions are not that straightforward, however. Consider the following statement:

```
outcome = 12 + 6 / 2;
```

What value will be stored in outcome? It could be assigned either 6 or 14, depending on whether either the addition operator or the division operator takes place first. The answer is 14 because the division operator has higher precedence than the addition operator. This is exactly the same as the operator precedence found in algebra.

Mathematical expressions are evaluated from left to right. However, when there are two operators with the same higher precedence, one of the other. It is done first. Multiplication and division have higher precedence than addition and subtraction, so the example statement works like this:

+   A) 6 is divided by 2, yielding a result of 2

+   B) 12 is added to 2, yielding a result of 14

It could be diagrammed in the following way:

```
12 / 6 / 2
12 + 3
14
```

Table 3-1 shows the precedence of the arithmetic operators. The operators at the top of the table have higher precedence than the ones below it.