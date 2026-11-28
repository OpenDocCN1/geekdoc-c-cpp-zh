# Floating-Point Literals

Floating-point literals, sometimes referred to as floating-point constants, may be expressed in a variety of ways. As shown in Program 2-11, E notation is one method. When you are writing numbers that are extremely large or extremely small, this will probably be the easiest way. E notation numbers may be expressed with an uppercase E or a lowercase e. Notice in the source code the literals were written as 1.496E8 and 1.989E30, but the program printed them as 1.496e+008 and 1.989e+030. The two sets of numbers are equivalent. The plus sign in front of the exponent is also optional.

You can also express floating-point literals in decimal notation. The literal 1.496E8 could have been written as

```
149600000.0
```

Obviously the E notation is more convenient for lengthy numbers; but for numbers like 47.39, decimal notation is preferable to 4.739E1.

All of the following floating-point literals are equivalent:

```
1.496E8
1.496e8
1.496e+8
1.496e+8
149600000.0
```

Floating-point literals are normally stored in memory as doubles. If you need one to be stored as a float, you can append the letter F or f to the end of it. For example, the following literals would be stored as float numbers:

```
1.2F
45.907f
```

> **NOTE:** Because floating-point literals are normally stored in memory as a double, some compilers issue a warning message when you assign a floating-point literal to a float variable. For example, if num is a float, the following statement might cause the compiler to generate a warning message:
> 
> num = 14.725;
> 
> You can suppress the error message by appending the f suffix to the floating-point literal, as shown here:
> 
> num = 14.725f;

If you want to force a value to be stored as a long double, append an L to it, as shown here:

```
1034.56L
```

The compiler won't confuse this with a long integer because of the decimal point. A lowercase letter l can also be used to define a floating-point literal to be a long double, but an uppercase L is preferable, as the lowercase letter l is easily confused with the digit 1.