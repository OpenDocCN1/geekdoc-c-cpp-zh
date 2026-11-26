# Lesson 31. C++20 Modules and C++23

You are now familiar with C++ programming. You have learned recent additions that modernize the language: lambda expressions, automatic type deductions, ranges, views, and adapters to mention a few. We’ll now visit modules that have been introduced by the standard in C++20 but are yet to be consistently supported by popular compilers as of this writing. Before we close this lesson, we also briefly visit the amendments that C++23 is expected to bring.

In this lesson, you learn

+   - C++20 modules that are poised to replace header files
+   - New features expected in C++23
+   - Improving your C++ skills beyond this book

# Modules

Modules are an advancement of one of the most primitive yet well-established C++ features: header files. By now, you’re undoubtedly familiar with syntax such as

```
#include<header>
```

For instance:

```
#include<iostream>
```

# The Problem with #include<header>

#include<header> is a relic inherited from C. This directive is executed by the preprocessor and inserts the entire contents of <header> at the point in code where the inclusion is declared. When multiple headers are included, the preprocessor goes about inserting the text content inline, in the order of insertion. Headers often include other headers, and the preprocessor just adds to the burden on the compiler. This rather simple inclusion logic as a precursor to compilation brings a bunch of problems:

+   - It is unintelligent, and artifacts common to multiple headers are included repeatedly.
+   - It causes code explosion because code that is not relevant to the program being compiled also gets included and evaluated by the compiler.
+   - It slows down compilation time significantly and increases the probability of errors caused by duplicate artifact definition.
+   - The order of inclusion is important because other preprocessor directives such as #define MACRO with #ifdef and #ifndef influence the code that is to be compiled.

# C++20 Modules