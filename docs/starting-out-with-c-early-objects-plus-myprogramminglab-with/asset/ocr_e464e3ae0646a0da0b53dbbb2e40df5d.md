More elaborate statements may be expressed with the combined assignment operators. Here is an example:

```
result *= a + 5;
```

In this statement, result is multiplied by the sum of a + 5. Notice that the precedence of the combined assignment operators is lower than that of the regular arithmetic operators. The above statement is equivalent to

```
result = result * (a + 5);
```

which is different from

```
result = result * a + 5;
```

Table 3-10 shows additional examples using combined assignment operators.

# Table 3-10 Examples Using Combined Assignment Operators and Arithmetic Operators

| Example Usage | Equivalent To |
|---|---|
| x += b + 5; | x = x + (b + 5); |
| y -= a * 2; | y = y - (a * 2); |
| z *= 10 - c; | z = z * (10 - c); |
| a /= b + c; | a = a / (b + c); |
| c %= d - 3; | c = c % (d - 3); |

# Checkpoint

+   3.21 Write a multiple assignment statement that assigns 0 to the variables total, subtotal, tax, and shipping.

+   3.22 Write statements using combined assignment operators to perform the following:
+   A) Add 6 to x.
+   B) Subtract 4 from amount.
+   C) Multiply y by 4.
+   D) Divide total by 27.
+   E) Store in x the remainder of x divided by 7.
+   F) Add y * 5 to x.
+   G) Subtract discount times 4 from total.
+   H) Multiply increase by salesRep times 5.
+   I) Divide profit by shares minus 1000.

+   3.23 What will the following program segment display?

```
int unis, duo, tres;

unis = duo = tres = 5;
unis += 4;
duo *= 2;
tres -= 4;
unis /= 3;
duo += tres;
cout << unis << endl << duo << endl << tres << endl;
```