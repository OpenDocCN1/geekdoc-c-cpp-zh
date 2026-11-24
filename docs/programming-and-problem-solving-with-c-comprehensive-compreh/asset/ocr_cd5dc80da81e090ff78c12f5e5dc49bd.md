# Appendix C A Selection of Standard Library Routines

The C++ standard library provides a wealth of data types, functions, and named constants. This appendix details only some of the more widely used library facilities. It is a good idea to consult the manual for your particular system to see what other types, functions, and constants the standard library provides.

This appendix is organized alphabetically according to the header file your program must #include before accessing the listed items. For example, to use a mathematics routine such as sqrt, you would #include the header file cmath as follows:

```
#include <cmath>
using namespace std;
:
y = sqrt(x); :
```

Note that every identifier in the standard library is defined to be in the namespace std. Without the using directive above, you would write y = std::sqrt(x);

# C.1 The Header File cassert

| | |
|---|---|
| assert(booleanExpr) | |
| Argument: | A logical (Boolean) expression |
| Effect: | If the value of booleanExpr is true, execution of the program simply continues. If the value of booleanExpr is false, execution terminates immediately with a message stating the Boolean expression, the name of the file containing the source code, and the line number in the source code. |
| Function return value: | None (a void function) |
| Note: | If the preprocessor directive #define NDEBUG is placed before the directive #include <cassert>, all assert statements are ignored. |

# C.2 The Header File cctype

| | |
|---|---|
| isalnum(ch) | |
| Argument: | A char value ch |
| Function return value: | An int value that is nonzero (true), if ch is a letter or a digit character ('A'-'Z', 'a'-'z', '0'-'9') =0 (false), otherwise |
| isalpha(ch) | |