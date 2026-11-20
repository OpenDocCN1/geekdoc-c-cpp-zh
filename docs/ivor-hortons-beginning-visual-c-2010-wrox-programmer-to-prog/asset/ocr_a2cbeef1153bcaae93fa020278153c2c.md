have any idea of what bugs there are, or which part of the code is involved. Code that does this sort of thing is only required while you are testing a program. You won't need it after you believe the program is fully working, and you won't want to carry the overhead of executing it or the inconvenience of seeing all the output in a finished product. For this reason, code that you add for debugging only operates in the debug version of a program, not in the release version (provided you implement it in the right way, of course).

The output produced by debug code should provide clues as to what is causing a problem, and if you have done a good job of building debug code into your program, it will give you a good idea of which part of your program is in error. You can then use the debugger to find the precise nature and location of the bug, and fix it.

The first way you can check the behavior of your program that you will look at is provided by a C++ library function.

# Using Assertions

The standard library header <cassert> declares the assert() function that you can use to check logical conditions within your program when a special preprocessor symbol, NDEBUG, is not defined. The function is declared as:

```
void assert(int expression);
```

The argument to the function specifies the condition to be checked, but the effect of the assert() function is suppressed if a special preprocessor symbol, NDEBUG, is defined. The symbol NDEBUG is automatically defined in the release version of a program, but not in the debug version. Thus an assertion checks its argument in the debug version of a program but does nothing in a release version. If you want to switch off assertions in the debug version of a program, you can define NDEBUG explicitly yourself using a #define directive. For it to be effective, you must place the #define directive for NDEBUG preceding the #include directive for the cassert header in the source file:

```
#define NDEBUG        // Switch off assertions in the code
#include <cassert>   // Declares assert()
```

If the expression passed as an argument to assert() is non-zero (i.e. true), the function does nothing. If the expression is 0 (false, in other words) and NDEBUG is not defined, a diagnostic message is output showing the expression that failed, the source file name, and the line number in the source file where the failure occurred. After displaying the diagnostic message, the assert() function calls abort() to end the program. Here's an example of an assertion used in a function:

```
char* append(char* pStr, const char* pAddStr)
{
    // Verify non-null pointers
    assert(pStr != nullptr);
    assert(pAddStr != nullptr);
    // Code to append pAddStr to pStr...
}
```