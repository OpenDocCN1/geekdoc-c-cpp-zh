We strongly recommend against this. Many people have tried this idea. They (or the people who maintain their code) find that

+   - Many people don't share their idea of what is a better syntax.
+   - The "improved" syntax is nonstandard and surprising; others get confused.
+   - There are uses of the "improved" syntax that cause obscure compile-time errors.
+   - What you see is not what the compiler sees, and the compiler reports errors in the vocabulary it knows (and sees in source code), not in yours.

Don't write syntactic macros to "improve" the look of code. You and your best friends might find it really nice, but experience shows that you'll be a tiny minority in the larger community, so that someone will have to rewrite your code (assuming it survives).

# 27.8.3 Conditional compilation

Imagine you have two versions of a header file, say, one for Linux and one for Windows. How do you select in your code? Here is a common way:

```
#ifdef WINDOWS
#include "my_windows_header.h"
#else
#include "my_linux_header.h"
#endif
```

Now, if someone had defined WINDOWS before the compiler sees this, the effect is

```
#include "my_windows_header.h"
```

Otherwise it is

```
#include "my_linux_header.h"
```

The #ifdef WINDOWS test doesn't care what WINDOWS is defined to be; it just tests that it is defined.

Most major systems (including all operating system variants) have macros defined so that you can check. The check whether you are compiling as C++ or compiling as C is

```
#ifdef __cplusplus
// in C++
#else
/* in C */
#endif
```