2.15 How would you combine the following variable definitions into a single statement?

```
int xCoord = 2;
int yCoord = -4;
int zCoord = 6;
```

# 2.8 Floating-Point Data Types

**CONCEPT:** Floating-point data types are used to define variables that can hold real numbers.

Whole numbers are not adequate for many jobs. If you are writing a program that works with dollar amounts or precise measurements, you need a data type that allows fractional values. In programming terms, these are called floating-point numbers.

Internally, floating-point numbers are stored in a manner similar to scientific notation. Take the number 47,281.97. In scientific notation this number is 4.728197 × 10⁴. (10⁴ is equal to 10,000, and 4.728197 × 10,000 is 47,281.97.) The first part of the number, 4.728197, is called the mantissa. The mantissa is multiplied by a power of 10.

Computers typically use E notation to represent floating-point values. In E notation, the number 47,281.97 would be 4.728197E4. The part of the number before the E is the mantissa, and the part after the E is the power of 10. When a floating-point number is stored in memory, it is stored as the mantissa and the power of 10.

Table 2-7 shows other numbers represented in scientific and E notation.

| Decimal Notation | Scientific Notation | E Notation |
|---|---|---|
| 247.91 | 2.4791 × 10² | 2.4791E2 |
| 0.00072 | 7.2 × 10⁻⁴ | 7.2E-4 |
| 2,900,000 | 2.9 × 10⁶ | 2.9E6 |

In C++ there are three data types that can represent floating-point numbers. They are

+   float
+   double
+   long double

The float data type is considered single precision. The double data type is usually twice as big as float, so it is considered double precision. As you've probably guessed, the long double is intended to be larger than the double. The exact sizes of these data types is dependent on the computer you are using. The only guarantees are

+   A double is at least as big as a float.
+   A long double is at least as big as a double.

Table 2-8 shows the sizes and ranges of floating-point data types usually found on PCs.