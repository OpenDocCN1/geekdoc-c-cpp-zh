information. In Figure 1.7, the number 72 is stored in the box named length. Only one item may be stored in the box at any given time. If the program stores another value in the box, it will take the place of the number 72.

# Variable Definitions

In programming, there are two general types of data: numbers, such as 3, and characters, such as the letter 'A'. Numbers are used to perform mathematical operations and characters are used to print information on the screen or on paper.

Numeric data can be categorized even further. For instance, the following are all whole numbers, or integers:

+   - 5
+   - -9
+   - 229
+   - 32254

The following are real, or floating-point, numbers:

+   - 3.14159
+   - 6.7
+   - 0.0002

When creating a variable in a C++ program, you must know what type of data the program will be storing in it. Look at line 7 of Program 1-1:

```
double hours, rate, pay;
```

The word double in the statement indicates that the variables hours, rate, and pay will be used to hold double precision floating-point numbers. This statement is called a variable definition. In C++, all variables must be defined before they can be used because the variable definition is what causes the variable to be created in memory. If you use a variable before creating it, you will find that the variable definitions come before any other statements using those variables.