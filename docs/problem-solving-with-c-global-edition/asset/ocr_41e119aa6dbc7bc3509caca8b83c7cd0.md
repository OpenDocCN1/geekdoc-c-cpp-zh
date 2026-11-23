double-precision numbers; those that used less storage were called single-precision. Following this tradition, the type that (more or less) corresponds to this double-precision type was named double in C++. The type that corresponds to single-precision in C++ was called float. C++ also has a third type for numbers with a fractional part, which is called long double. These types are described in the subsection entitled “Other Number Types.” However, we will rarely use the types Float and long double in this book.

written in this form, a double constant must contain a decimal point. There is, however, one thing that constants of type double and constants of type int have in common: No number in C++ may contain a comma.

The more complicated notation for constants of type double is frequently called scientific notation or floating-point notation and is particularly handy for writing very large numbers and very small fractions. For instance,

```
3.67 x 10^17
```

which is the same as

```
3670000000000000.0
```

is best expressed in C++ by the constant 3.67e17. The number

```
5.89 x 10^6
```

which is the same as

```
0.00000589
```

is best expressed in C++ by the constant 5.89e-6. The e stands for exponent and means “multiply by 10 to the power that follows.”

This e notation is used because keyboards normally have no way to write exponents as superscripts. Think of the number after the e as telling you the direction and number of digits to move the decimal point. For example, to change 3.49e4 to a numeral without an e, you move the decimal point four places to the right to obtain 34900.0, which is another way of writing the same number. If the number after the e is negative, you move the decimal point the indicated number of spaces to the left, inserting extra zeros if need be. So, 3.49e-2 is the same as 0.0349.

The number before the e may contain a decimal point, although it is not required. However, the exponent after the e definitely must not contain a decimal point.

Since computers have size limitations on their memory, numbers are typically stored in a limited number of bytes (that is, a limited amount of storage). Hence, there is a limit to how large the magnitude of a number can