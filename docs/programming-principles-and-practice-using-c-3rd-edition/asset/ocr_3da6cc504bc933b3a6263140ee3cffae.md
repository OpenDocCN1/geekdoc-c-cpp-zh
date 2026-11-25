There is no standard bin manipulator to give us binary output. If we want binary output, we have to write one ourselves or use format() (§9.10.6).

# 9.10.2 Floating-point I/O

In scientific computation and many other fields, we deal with the formatting of floating-point values. They are handled using iostream manipulators in a manner very similar to that of integer values. For example:

```
contexpr double d = 1234.56789;

cout << "format: " << d << " - "
<< hexfloat << d << " - " // use hexadecimal notation for d
<< scientific << d << " - " // use 1.123e2 style format for d
<< fixed << d << " - " // use 123.456 style format for d
<< defaultfloat << d << '\n'; // use the default format for d
```

This prints:

```
format: 1234.57 -0x.134a455844c6e7p+10 - 1.234568e+03 - 1234.567890 - 1234.57
```

The basic floating-point output-formatting manipulators are:

| Floating-point formats |
| --- |
| fixed use fixed-point notation |
| scientific use mantissa and exponent notation; the mantissa is always in the [1:10) range; that is, there is a single nonzero digit before the decimal point |
| defaultfloat choose fixed or scientific to give the numerically most accurate representation |
| hexfloat use scientific notation with hexadecimal for mantissa and exponent |

A key property we often want to control is precision: that is how many digits are used when printing a floating-point number. The precision is defined as:

| Floating-point precision |
| --- |
| defaultfloat precision is the total number of digits |
| scientific precision is the number of digits after the decimal point |
| fixed precision is the number of digits after the decimal point |

Use the default (defaultfloat format with precision 6) unless there is a reason not to. The usual reason not to is “Because we need greater accuracy of the output.”

Floating-point values are rounded rather than just truncated, and precision() doesn’t affect integer output. For example:

```
cout << "precision: " << d << " - " << setprecision(8) << d << " - " << setprecision(16) << d << '\n';
```

This prints:

```
precision: 1234.57 - 1234.5679 - 1234.56789
```