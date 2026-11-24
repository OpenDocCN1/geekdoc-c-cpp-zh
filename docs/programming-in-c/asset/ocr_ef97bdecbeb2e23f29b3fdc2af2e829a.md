committee to ensure that the two languages should remain compatible as much as possible. Software written in C11 will be more robust against security loopholes and malware attacks.

# STANDARD LIBRARY CARRIED FORWARD FROM C90 AND C99

The C language contains a number of library functions. The library functions are made available to enable the following:

+   - ease of programming
+   - enhance portability

The library functions are declared in the respective header files. There are 15 headers available in C90 as given below:

| <assert.h> | <locale.h> | <stddef.h> |
| <ctype.h> | <math.h> | <stdio.h> |
| <errno.h> | <setjmp.h> | <stdlib.h> |
| <float.h> | <signal.h> | <string.h> |
| <limits.h> | <stdarg.h> | <time.h> |

More library functions have been added later. Some of them are given below:

| <iso646.h> | <wctype.h> | <wchar.h> |
| <complex.h> | <tgmath.h> | <inttypes.h> |
| <stdint.h> | <fenv.h> | <stdbool.h> |

The contents of the library functions are made available to the programs through #include directive.

# SUPPORT

Many C Compilers did not support C99 when it was released. GNU GCC 4.3 on LINUX Compiler support most of the C99 features. To specify that the C99 standard should be used in compilation, we need to include the command-line argument “-std=c99” when we compile our programs. On Windows, we can install GCC to run C99 programs. A major feature of C99 is its numeric support, and in particular its support for access to the features of IEEE754 (also known as IEC 60559) floating point hardware present in the vast majority of modern processors.

A glimpse of some important library functions are given below:

# 1. Diagnostics

Diagnostics can be built in programs by using <assert.h>

```
#include <assert.h>
void assert (int expression);
```

assert is a macro. When it is executed if expression is false, then assert macro writes the following information about the particular call that failed