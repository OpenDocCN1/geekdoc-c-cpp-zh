+   27.1 C and C++: siblings
+   27.1.1 C/C++ compatibility
+   27.1.2 C++ features missing from C
+   27.1.3 The C standard library
+   27.2 Functions
+   27.2.1 No function name overloading
+   27.2.2 Function argument type checking
+   27.2.3 Function definitions
+   27.2.4 Calling C from C++ and C++ from C
+   27.2.5 Pointers to functions
+   27.3 Minor language differences
+   27.3.1 struct tag namespace
+   27.3.2 Keywords
+   27.3.3 Declarations
+   27.3.4 C-style casts
+   27.3.5 Conversion of void*
+   27.3.6 enum
+   27.3.7 Namespaces

+   27.4 Free store
+   27.5 C-style strings
+   27.5.1 C-style strings and const
+   27.5.2 Byte operations
+   27.5.3 An example: strcpy()
+   27.5.4 A style issue
+   27.6 Input/output: stdio
+   27.6.1 Output
+   27.6.2 Input
+   27.6.3 Files
+   27.7 Constants and macros
+   27.8 Macros
+   27.8.1 Function-like macros
+   27.8.2 Syntax macros
+   27.8.3 Conditional compilation
+   27.9 An example: intrusive containers

# # 27.1 C and C++: siblings

The C programming language was designed and implemented by Dennis Ritchie at Bell Labs and popularized by the book *The C Programming Language* by Brian Kernighan and Dennis Ritchie (colloquially known as “K&R”), which is arguably still the best introduction to C and one of the great books on programming (§22.2.5). The text of the original definition of C++ was an edit of the text of the 1980 definition of C, supplied by Dennis Ritchie. After this initial branch, both languages evolved further. Like C++, C is now defined by an ISO standard.

We see C primarily as a subset of C++. Thus, from a C++ point of view, the problem of describing C boils down to two issues:

+   * Describe where C isn’t a subset of C++.
+   * Describe which C++ features are missing in C and which facilities and techniques can be used to compensate.

Historically, modern C and modern C++ are siblings. Both are direct descendants of “Classic C”, the dialect of C popularized by the first edition of Kernighan and Ritchie’s *The C Programming Language* plus structure assignment and enumerations: