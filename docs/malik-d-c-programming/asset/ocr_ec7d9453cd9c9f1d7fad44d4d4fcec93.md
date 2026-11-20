```
int first = 13, second = 10;
char ch = ' ';
double x = 12.6;
```

The first C++ statement declares two `int` variables, `first` and `second`, and stores 13 in `first` and 10 in `second`. The meaning of the other statements is similar.

In reality, not all variables are initialized during declaration. It is the nature of the program or the programmer's choice that dictates which variables should be initialized during declaration. The key point is that all variables must be initialized before they are used.

# Input (Read) Statement

Previously, you learned how to put data into variables using the assignment statement. In this section, you will learn how to put data into variables from the standard input device, using C++'s input (or read) statements.

> NOTE In most cases, the standard input device is the keyboard.

When the computer gets the data from the keyboard, the user is said to be acting interactively. Putting data into variables from the standard input device is accomplished via the use of `cin` and the operator `>>`. The syntax of `cin` together with `>>` is:

```
cin >> variable >> variable ...;
```

This is called an input (read) statement. In C++, `>>` is called the stream extraction operator.

> NOTE In a syntax, the shading indicates the part of the definition that is optional. Furthermore, throughout this book, the syntax is enclosed in yellow boxes.

# EXAMPLE 2-16

Suppose that `miles` is a variable of type `double`. Further suppose that the input is 73.65. Consider the following statement:

```
cin >> miles;
```

This statement causes the computer to get the input, which is 73.65, from the standard input device and stores it in the variable `miles`. That is, after this statement executes, the value of the variable `miles` is 73.65.