and to make the source code more understandable. The preprocessor directives always begin with a hash (#) sign and semicolon is not written after the preprocessor directives because they are not executable statements. The C/C++ compilers provide the following preprocessor directives.

| #include | #define | #undef | #if |
| :--- | :--- | :--- | :--- |
| #ifdef | #ifndef | #else | #endif |
| #elif | #pragma | #error | #line |

# The #include Preprocessor Directives

The #include directive is used to include files in a C++ program. This directive is used to include header files or one C++ program into another C++ program. Following are the general syntaxes of the #include preprocessor directives:

```
#include<header_file_name>
or
#include "disk_file_name"
```

The above both syntaxes are used to include header files in C++ programs. If we want to include disk files in our C++ programs then we use the second syntax of the include preprocessor directive. For example to include “iostream.h” header file we can write the following code:

```
#include<iostream> or #include "iostream.h"
```

If we want to include one C++ program into another C++ program then we can also use the #include preprocessor directives. The following program demonstrates it in details: