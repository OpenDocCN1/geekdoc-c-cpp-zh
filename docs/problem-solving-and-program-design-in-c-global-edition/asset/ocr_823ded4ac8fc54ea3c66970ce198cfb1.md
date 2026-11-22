The remainder operator (%) returns the integer remainder of the result of dividing its first operand by its second. For example, the value of 7 % 2 is 1 because the integer remainder is 1.

```
7 / 2       299 / 100
  ↓           ↓
  3           2
2 | 7     100|299
  6         200
  1         99
1 ← 7 % 2   99 ← 299 % 100
```

You can use longhand division to determine the result of a / or % operation with integers. The calculation on the left shows the effect of dividing 7 by 2 by longhand division: we get a quotient of 3 (7 / 2) and a remainder of 1 (7 % 2). The calculation on the right shows that 299 % 100 is 99 because we get a remainder of 99 when we divide 299 by 100.

The magnitude of m % n must always be less than the divisor n, so if m is positive, the value of m % n must be between 0 and 99. The % operation is undefined when n is zero and varies from one implementation to another if n is negative. Table 2.11 shows some examples of the % operator.

The formula

```
m equals (m / n) * n + (m % n)
```

defines the relationship between the operators / and % for an integer dividend of m and an integer divisor of n. We can see that this formula holds for the two problems discussed earlier by plugging in values for m, n, m / n, and m % n. In the first example that follows, m is 7 and n is 2; in the second, m is 299 and n is 100.

```
7   equals   (7 / 2) * 2 + (7 % 2)
     equals   3      * 2 +   1
299  equals   (299 / 100) * 100 + (299 % 100)
     equals   2       * 100 +      99
```

| 3 % 5 = 3 | 5 % 3 = 2 |
| 4 % 5 = 4 | 5 % 4 = 1 |
| 5 % 5 = 0 | 15 % 5 = 0 |
| 6 % 5 = 1 | 15 % 6 = 3 |
| 7 % 5 = 2 | 15 % -7 varies |
| 8 % 5 = 3 | 15 % 0 is undefined |