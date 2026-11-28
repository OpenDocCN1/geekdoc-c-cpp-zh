Obviously the E notation is more convenient for lengthy numbers; but for numbers like 47.39, decimal notation is preferable to 4.739E1.

All of the following floating-point constants are equivalent:

```
1.496E8
1.496e8
1.496E+8
1.496e+8
149600000.0
```

Floating-point constants are normally stored in memory as doubles. Just in case you need to force a constant to be stored as a float, you can append the letter F or f to the end of it. For example, the following constants would be stored as float numbers:

```
1.2F
45.907f
```

> **NOTE:** Because floating-point constants are normally stored in memory as doubles, some compilers issue a warning message when you assign a floating-point constant to a float variable. For example, if num is a float, the following statement might cause the compiler to generate a warning message:
> 
> ```
> num = 14.725;
> ```
> 
> You can suppress the error message by appending the f suffix to the floating-point constant, as shown here:
> 
> ```
> num = 14.725f;
> ```

If you want to force a value to be stored as a long double, append an L to it, as shown here:

```
1034.56L
```

The compiler won't confuse this with a long integer because of the decimal point. A lowercase letter l can also be used to define a floating-point constant to be a long double, but an uppercase L is preferable, as the lowercase letter l is easily confused with the digit 1.

# Assigning Floating-Point Values to Integer Variables

When a floating-point value is assigned to an integer variable, the fractional part of the value (the part after the decimal point) is discarded. This occurs because an integer variable cannot hold any value containing decimals. For example, look at the following code.

```
int number;
number = 7.8;    // Assigns 7 to number
```

This code attempts to assign the floating-point value 7.8 to the integer variable number. Because this is not possible, the value 7 is assigned to number, and the fractional part is discarded. When part of a value is discarded in this manner, the value is said to be truncated.