Floating-point literals are normally stored in memory as doubles. But remember, C++ provides tools for handling just about any situation. Just in case you need to force a literal to be stored as a float, you can append the letter F or f to the end of it. For example, the following literals would be stored as floats:

```
1.2F
45.907f
```

NOTE: Because floating-point literals are normally stored in memory as doubles, many compilers issue a warning message when you assign a floating-point literal to a float variable. For example, assuming num is a float, the following statement might cause the compiler to generate a warning message:
num = 14.725;
You can suppress the warning message by appending the f suffix to the floating-point literal, as shown below:
num = 14.725f;

If you want to force a value to be stored as a long double, append an L or l to it, as in the following examples:

```
1034.56L
89.21
```

The compiler won't confuse these with long integers because they have decimal points. (Remember, the lowercase l looks so much like the number 1 that you should always use the uppercase L when suffixing literals.)

# Assigning Floating-Point Values to Integer Variables

When a floating-point value is assigned to an integer variable, the fractional part of the value (the part after the decimal point) is discarded. For example, look at the following code.

```
int number;
number = 7.5; // Assigns 7 to number
```

This code attempts to assign the floating-point value 7.5 to the integer variable number. As a result, the value 7 will be assigned to number, with the fractional part discarded. When part of a value is discarded, it is said to be truncated.

Assigning a floating-point variable to an integer variable has the same effect. For example, look at the following code.

```
int i;
float f;
f = 7.5;
i = f; // Assigns 7 to i.
```