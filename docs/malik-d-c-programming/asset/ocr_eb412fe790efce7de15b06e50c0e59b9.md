The first statement tells the compiler to allocate eight bytes of memory space to store a value of the type double and call it amountDue. The second and third statements have similar conventions. The fourth statement tells the compiler to allocate two different memory spaces, each four bytes, to store a value of the type int; name the first memory space x; and name the second memory space y. The fifth statement tells the compiler to allocate memory space and call it name.

As in the case of naming named constants, there are no written rules for naming variables. However, C++ programmers typically use lowercase letters to declare variables. If a variable name is a combination of more than one word, then the first letter of each word, except the first word, is uppercase. (For example, see the variable amountDue in the preceding example.)

From now on, when we say “variable,” we mean a variable memory location.

NOTE. In C++, you must declare all identifiers before you can use them. If you refer to an identifier without declaring it, the compiler will generate an error message (syntax error), indicating that the identifier is not declared. Therefore, to use either a named constant or a variable, you must first declare it.

Now that data types, variables, and constants have been defined and discussed, it is possible to offer a formal definition of simple data types. A data type is called simple if the variable or named constant of that type can store only one value at a time. For example, if x is an int variable, at a given time, only one value can be stored in x.

# Putting Data into Variables

Now that you know how to declare variables, the next question is: How do you put data into those variables? In C++, you can place data into a variable in two ways:

+   1. Use C++’s assignment statement.
+   2. Use input (read) statements.

# Assignment Statement

The assignment statement takes the following form:

```
variable = expression;
```

In an assignment statement, the value of the expression should match the data type of the variable. The expression on the right side is evaluated, and its value is assigned to the variable (and thus to a memory location) on the left side.