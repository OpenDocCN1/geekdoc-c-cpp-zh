# EXAMPLE 2.2

You can also write assignment statements that assign the value of a single variable or constant to a variable. If x and new_x are type double variables, the statement

```
new_x = x;
```

copies the value of variable x into variable new_x. The statement

```
new_x = -x;
```

instructs the computer to get the value of x, negate that value, and store the result in new_x. For example, if x is 3.5, new_x is -3.5. Neither of the assignment statements above changes the value of x.

Section 2.5 continues the discussion of type int and double expressions and operators.

# Assignment to a char Variable

The char variable next_letter is assigned the character value 'A' by the assignment statement

```
next_letter = 'A';
```

A single character variable or value may appear on the right-hand side of a character assignment statement.

# Input/Output Operations and Functions

Data can be stored in memory in two different ways: either by assignment to a variable or by copying the data from an input device into a variable using a function like scanf. You copy data into a variable if you want a program to manipulate different data each time it executes. This data transfer from the outside world into memory is called an input operation.

+   - input operation an instruction that copies data from an input device into memory
+   - output operation an instruction that displays information that is stored in memory
+   - function a function that performs an input or output operation

As it executes, a program performs computations and stores the results in memory. These program results can be displayed to the program user by an output operation.

All input/output operations in C are performed by special program units called input/output functions. The most common input/output functions are supplied as part of the C standard input/output library to which we gain access through the preprocessor directive

```
#include <stdio.h>
```

In this section, we show how to use the input function scanf and the output function printf.