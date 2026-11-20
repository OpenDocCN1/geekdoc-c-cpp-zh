Floating-point numbers actually use exponential notation (also called scientific notation) to store their values. That means that a floating-point number actually records two numbers: a base value (also called the mantissa) and an exponent. The actual value of the floating-point number is calculated by multiplying the mantissa by 2 raised to the power indicated by the exponent. For float types, the exponent can range from -127 to +128. For double types, the exponent can range from -1,023 to +1,024. Thus both float and double variables are capable of representing very large and very small numbers.

You can find more information about some of the nuances of working with floating-point values in Book II, Chapter 3.

When you use a floating-point literal, you should always include a decimal point, like this:

```
double period = 99.0;
```

If you omit the decimal point, the Java compiler treats the literal as an integer. Then, when it sees that you’re trying to assign the integer literal to a double variable, the compiler converts the integer to a double value. This avoidable conversion step uses some precious processing time.

To save that time, you can add an F or D suffix to a floating-point literal to indicate whether the literal itself is of type float or double. For example:

```
float value1 = 199.33F;
double value2 = 200495.995D;
```

# Getting scientific with floats and doubles

If you have a scientific mind, you may want to use scientific notation when you write floating-point literals. The equation

Note that the exponent can be negative to indicate values smaller than 1. The equation

```
double e = 5.10e+6;
```

```
double impulse = 23e-7;
```

is equivalent to

is equivalent to

```
double e = 5100000D;
```

```
double impulse = 0.0000023;
```

The sign is optional if the exponent is positive, so you can also write

```
double e = 5.10e6;
```