# TABLE 2.13 Mathematical Formulas as C Expressions

| Mathematical Formula | C Expression |
| :--- | :--- |
| 1. b² - 4ac | b * b - 4 * a * c |
| 2. a + b - c | a + b - c |
| 3. (a+b)/(c+d) | (a + b) / (c + d) |
| 4. 1/(1+x²) | 1 / (1 + x * x) |
| 5. a x -(b+c) | a * -(b + c) |

In C, however, the numerator and denominator are placed on the same line. Consequently, parentheses are often needed to separate the numerator from the denominator and to indicate clearly the order of evaluation of the operators in the expression. The above formula would be written in C as

```
m = (y - b) / (x - a);
```

Table 2.13 shows several mathematical formulas rewritten in C.

The points illustrated in these examples can be summarized as follows:

+   - Always specify multiplication explicitly by using the operator * where needed (formulas 1 and 4).
+   - Use parentheses when required to control the order of operator evaluation (formulas 3 and 4).
+   - Two arithmetic operators can be written in succession if the second is a unary operator (formula 5).

# Numerical Inaccuracies

One of the problems in processing data of type double is that sometimes an error occurs in representing real numbers. Just as certain fractions cannot be represented exactly in the decimal number system (e.g., the fraction 1/3 is 0.333333 ... ), so some fractions cannot be represented exactly as binary numbers in the mantissa of the type double format. The representational error (sometimes called round-off error) will depend on the number of bits used in the mantissa: the more bits, the smaller the error.

Errors may occur when manipulating very large and very small real numbers. When you add a large number and a small number, the larger number may “cancel out” the smaller number, resulting in a cancellation error. If x is such much larger than y, then x + y may have the same value as x (for example, 1000.0 + 0.0000001234 is equal to 1000.0 on some computers).

representational error an error due to coding a real number as a finite number of binary digits

cancellation error an error resulting from applying an arithmetic operation to operands of vastly different magnitudes, effect of smaller operand is lost