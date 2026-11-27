part of a value is discarded in this manner, the value is said to be truncated. Assigning a floating-point variable to an integer variable has the same effect. For example, look at the following code.

```
intVar = doubleVar;
// Assigns 7 to intVar
intVar = doubleVar; // doubleVar remains
7.8
```

> WARNING! Floating-point variables can hold a much larger range of values than integer variables can. If a floating-point value is stored in an integer variable, and the whole part of the value (the part before the decimal point) is too large for the integer variable, an invalid value will be stored in the integer variable.

# 2.11 The bool Data Type

CONCEPT: Boolean variables are set to either true or false.

Expressions that have a true or false value are called Boolean expressions, named in honor of English mathematician George Boole (1815–1864).

The bool data type allows you to create variables that hold true or false values. Program 2-16 demonstrates the definition and use of a bool variable. Although it appears that it is storing the words true and false, it is actually an integer variable that stores 0 for false and 1 for true, as you can see from the program output.