| Processor | Input | Output |
| :--- | :--- | :--- |
| Editor | Program typed from keyboard | C source code containing program and preprocessor commands |
| Preprocessor | C source code file | Expanded Source code file created after processing preprocessor commands |
| Compiler | Expanded Source code File | Assembly language code |
| Assembler | Assembly language code | Relocatable Object code in machine language |
| Linker | Object code of our program and object code of library functions | Executable code in machine language |
| Loader | Executable file | - |

Figure 12.2

# Summary

+   (a) The preprocessor directives enable the programmer to write programs that are easy to develop, read, modify and transport to a different computer system.

+   (b) We can make use of various preprocessor directives, such as **#define**, **#include**, **#ifdef - #else - #endif**, **#if** and **#elif** in our program.

+   (c) The directives like **#undef** and **#pragma** are also useful although they are seldom used.

+   (d) A good understanding of entire build process is important as it gives a good insight into the conversion of source code to executable code.

# Exercise

[A] Answer the following:

+   (a) A preprocessor directive is:

+   1. A message from compiler to the programmer

+   2. A message from compiler to the linker