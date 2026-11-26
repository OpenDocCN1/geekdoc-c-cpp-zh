# 15.5 MSC38-C. Do not treat a predefined identifier as an object if it might only be implemented as a macro

The C Standard, 7.1.4 paragraph 1, [ISO/IEC 9899:2011] states

> Any function declared in a header may be additionally implemented as a function-like macro defined in the header, so if a library function is declared explicitly when its header is included, one of the techniques shown below can be used to ensure the declaration is not affected by such a macro. Any macro definition of a function can be suppressed locally by enclosing the name of the function in parentheses, because the name is then not followed by the left parenthesis that indicates expansion of a macro function name. For the same syntactic reason, it is permitted to take the address of a library function even if it is also defined as a macro.185
> 
> 185 This means that an implementation shall provide an actual function for each library function, even if it also provides a macro for that function.

However, the C Standard enumerates specific exceptions in which the behavior of accessing an object or function expanded to be a standard library macro definition is undefined. The macros are assert, errno, math_errhandling, setjmp, va_arg, va_copy, va_end, and va_start. These cases are described by undefined behaviors110, 114, 122, 124, and 138. Programmers must not suppress these macros to access the underlying object or function.

# 15.5.1 Noncompliant Code Example (assert)

In this noncompliant code example, the standard assert() macro is suppressed in an attempt to pass it as a function pointer to the execute_handler() function. Attempting to suppress the assert() macro is undefined behavior.

```
#include <assert.h>

typedef void (*handler_type)(int);

void execute_handler(handler_type handler, int value) {
    handler(value);
}

void func(int e) {
    execute_handler(&(assert), e < 0);
}
```