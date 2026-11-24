```
//********************************************************
// This program prints Happy Birthday
//********************************************************

int main()
{
   cout << "Happy Birthday" << endl;
   return 0;
}
```

You, the compiler, recognize the identifier **int** as a C++ reserved word and the identifier **main** as the name of a required function. But what about the identifiers **cout** and **endl**? The programmer has not declared them as variables or named constants, and they are not reserved words. You have no choice but to issue an error message and give up.

To fix this program, the first thing we must do is insert a line near the top that says

```
#include <iostream>       // For cout, endl
```

just as we did in the **PrintName** program (as well as in the sample program at the beginning of this chapter and the **LeapYear** program of Chapter 1). This line says to insert the contents of a file named **iostream** into the program. This file contains declarations of **cout**, **endl**, and other items needed to perform stream input and output. The **#include** line is not handled by the C++ compiler, but rather by a program known as the **preprocessor**.

The preprocessor concept is fundamental to C++. The preprocessor is a program that acts as a filter during the compilation phase. Your source program passes through the preprocessor on its way to the compiler (see FIGURE 2.2).

![](bbox=[0.16, 0.68, 0.84, 0.74])

FIGURE 2.2 C++ preprocessor

A line beginning with a pound sign (#) is not considered to be a C++ language statement (and thus is not terminated by a semicolon). Instead, it is called a **preprocessor directive**. The preprocessor expands an **#include** directive by physically inserting the contents of the named file into your source program. A file whose name appears in an **#include** directive is called a **header file**.