NOTE You can still include <name.h> if you want, but that puts the names into the global namespace instead of the std namespace. Additionally, up until C++23, the use of <name.h> C Standard Library headers was deprecated. Starting with C++23, their use is no longer deprecated, but discouraged.

NOTE The C Standard Library headers are not guaranteed to be importable using an import statement. Hence, use #include <cname> instead of import <name>;. Of course, using import std; also makes everything from the C Standard Library available in the std namespace, except for macros such as assert() from <cassert>.

The following table lists all C Standard Library headers and provides a summary of their most useful functionality. Note that it's recommended to avoid using C functionality, and instead use equivalent C++ features whenever possible:

| HEADER | CONTENTS |
| :--- | :--- |
| <cassert> | assert() macro. |
| <cctype> | Character predicates and manipulation functions, such as isspace() and tolower(). |
| <cerrno> | Defines errno expression, a macro to get the last error number for certain C functions. |
| <cfenv> | Supports the floating-point environment, such as floating-point exceptions, rounding, and so on. |
| <cfloat> | C-style defines related to floating-point arithmetic, such as FLT_MAX. |
| <cinttypes> | Defines a number of macros to use with the printf(), scanf(), and similar functions. This header also includes a few functions to work with intmax_t. |
| <climits> | C-style limit defines, such as INT_MAX. It is recommended to use the C++ equivalents from <climits> instead. |
| <clocale> | A few localization macros and functions like LC_ALL and setlocale(). See also the C++ equivalents in <locale>. |
| <cmath> | Math utilities, including trigonometric functions sqrt(), fabs(), and others. |
| <csetjmp> | setjmp() and longjmp(). Never use these in C++! |
| <csignal> | signal() and raise(). Avoid these in C++. |