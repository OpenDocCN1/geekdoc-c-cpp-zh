![](bbox=[0.35, 0.05, 0.75, 0.23])

In C++, a variable can contain a data value only of the type specified in its declaration. Because of the preceding declaration, the variable `myChar` can contain _only_ a char value. If the C++ compiler comes across an instruction that tries to store a float value into `myChar`, it generates extra instructions to convert the float value to the proper type. In Chapter 3, we examine how such type conversions take place.

Here's the syntax template for a variable declaration:

```
VariableDeclaration
DataType Identifier [= Identifier] ... ;
```

where DataType is the name of a data type such as `char` or `string`. Notice that a variable declaration always ends with a semicolon.

From the syntax template, you can see that it is possible to declare several variables in one statement:

```
char letter, middleInitial, ch;
```

Here, all three variables are declared to be `char` variables. Our preference, though, is to declare each variable with a separate statement:

```
char letter;
char middleInitial;
char ch;
```

This form makes it easier when modifying a program, to add new variables to the list or delete ones you no longer want.

Declaring each variable with a separate statement also allows you to attach comments to the right of each declaration, as shown here:

```
float payRate; // Employee's pay rate
float hours; // Hours worked
float wages; // Wages earned
int empNum; // Employee ID number
```

These declarations tell the compiler to reserve memory space for three `float` variables—payRate, hours, and wages—and one `int` variable, empNum. The comments explain to someone reading the program what each variable represents.