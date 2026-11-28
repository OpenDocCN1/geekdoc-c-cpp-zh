# Assigning Floating-Point Values to Integer Variables

When a floating-point value is assigned to an integer variable, the fractional part of the value (the part after the decimal point) is discarded. This occurs because an integer variable cannot hold any value containing decimals. For example, look at the following code.

```
int number;
number = 7.8;     // Assigns 7 to number
```

This code attempts to assign the floating-point value 7.8 to the integer variable number. Because this is not possible, the value 7 is assigned to number, and the fractional part is discarded. When part of a value is discarded in this manner, the value is said to be truncated.

Assigning a floating-point variable to an integer variable has the same effect. For example, look at the following code.

```
int intVar;
double doubleVar = 7.8;
intVar = doubleVar;     // Assigns 7 to intVar
                        // doubleVar remains 7.8
```

WARNING! Floating-point variables can hold a much larger range of values than integer variables can. If a floating-point value is stored in an integer variable, and the whole part of the value (the part before the decimal point) is too large for the integer variable, an invalid value will be stored in the integer variable.

# Checkpoint

+   2.16 How would the following number in scientific notation be represented in E notation? 6.31 × 10^17

+   2.17 What will the following code display?

```
int number;
number = 3.625;
cout << number;
```

+   2.18 Write a program that defines an integer variable named age and a double variable named weight. Store your age and weight as literals in the variables. The program should display these values on the screen in a manner similar to the following:

Program Output
My age is 26 and my weight is 168.5 pounds.
(Feel free to lie to the computer about your age and weight. It will never know!)