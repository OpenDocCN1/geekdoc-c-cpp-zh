# G.3 Implementation of Floating-Point Numbers in the Computer

All computers limit the precision of floating-point numbers, although modern machines use binary rather than decimal arithmetic. In our representation, we used only 5 digits to simplify the examples, and some computers really are limited to only 4 or 5 digits of precision. A more typical system might provide 6 significant digits for float values, 15 digits for double values, and 19 for the long double type. We have shown only a single-digit exponent, but most systems allow 2 digits for the float type and up to 4-digit exponents for type long double.

When you declare a floating-point variable, part of the memory location is assumed to contain the exponent, and the number itself (called the mantissa) is assumed to be in the balance of the location. The system is called floating-point representation because the number of significant digits is fixed, and the decimal point conceptually is allowed to float (move to different positions as necessary). In our coding scheme, every number is stored as four digits, with the leftmost digit being nonzero and the exponent adjusted accordingly. Numbers in this form are said to be normalized. The number 1,000,000 is stored as

```
+ + 3 1 0 0 0 0
```

and 0.1032 is stored as

```
+ - 4 1 0 3 2
```

Normalization provides the maximum precision possible.

Model Numbers Any real number that can be represented exactly as a floating-point number in the computer is called a model number. A real number whose value cannot be represented exactly is approximated by the model number closest to it. In our system with four digits of precision, 0.3021 is a model number. The values 0.3021409, 0.3021222, and 0.30209999999 are examples of real numbers that are represented in the computer by the same model number. The following table shows all of the model numbers for an even simpler floating-point system that has one digit in the mantissa and an exponent that can be -1, 0, or 1. Zero is a special case, because it has the same value regardless of the exponent.

| 0.1 x 10^-1 | 0.1 x 10^0 | 0.1 x 10^+1 |
| 0.2 x 10^-1 | 0.2 x 10^0 | 0.2 x 10^+1 |
| 0.3 x 10^-1 | 0.3 x 10^0 | 0.3 x 10^+1 |
| 0.4 x 10^-1 | 0.4 x 10^0 | 0.4 x 10^+1 |
| 0.5 x 10^-1 | 0.5 x 10^0 | 0.5 x 10^+1 |
| 0.6 x 10^-1 | 0.6 x 10^0 | 0.6 x 10^+1 |
| 0.7 x 10^-1 | 0.7 x 10^0 | 0.7 x 10^+1 |
| 0.8 x 10^-1 | 0.8 x 10^0 | 0.8 x 10^+1 |
| 0.9 x 10^-1 | 0.9 x 10^0 | 0.9 x 10^+1 |

The difference between a real number and the model number that represents it is a form of representational error called rounding error. We can measure rounding error in