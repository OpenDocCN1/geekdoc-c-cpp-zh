C files for better extensibility because each shape has its own area formula. All these formulas need the value of r²; therefore, we use a function pow to compute it as a practice of code reuse. However, we also know that if we define it in every C file, we are making the mistake of repeatedly defining the same identifier in the same scope, which is usually resolved by a single definition and multiple declarations. Even so, it is still tedious to declare it multiple times. Is there a more convenient solution?

In this section, we are going to learn how file inclusion directives are used to solve this problem.

A file inclusion directive inserts the specified file at its location so that the file is linked with the current one to form a single source file. It can be considered as enhanced text replacement.

The syntax of the file inclusion directive is shown in Figure 6.9.

| Syntax of file inclusion directive |
| --- |
| #include <filename> |
| or |
| #include "filename" |

In the syntax:

+   1. include is the keyword.
+   2. the filename is the full name of the file to be included. If it is in angle brackets, the compiler will search for the header file in a directory specified by the system (e.g., one or multiple standard system directories in UNIX systems); if it is in double quotation marks, the compiler will first look for the header file in the current directory and go to the system specified directory if none is found.

In the preprocessing phase, the preprocessing directive is replaced with the content of the file to be included. The file after inclusion is then treated as a single source file during compilation. The processing flow is shown in Figure 6.10.

![](bbox=[0.106, 0.675, 0.706, 0.855])