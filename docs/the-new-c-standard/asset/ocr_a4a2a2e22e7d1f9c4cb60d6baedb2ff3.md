# Coding Guidelines

For a variety of reasons some developers take advantage of the relative addresses of storage allocated to objects. There is no guarantee where block scope objects will be allocated storage relative to each other, and the relative addresses of objects having static storage duration is even more unpredictable. There is a simpler method of outlawing such usage than enumerating all cases where a program could depend on the layout of block scope storage. The following guideline renders any such dependence useless.

**Cp 1354.1** Arbitrarily reordering the object declarations in the same scope shall not result in a change of program output.

**Dev 1354.1** When an object declaration contains a dependency on another object declared in the same scope the arbitrary reordering may be restricted to those orderings that do not result in a constraint violation.

# Example

```
#include <string.h>

extern int e_g_1; extern int e_g_2;
static int s_g_1; static int s_g_2;

void f(void)
{
    int loc_1;   int loc_2;

    if ((&e_g_1 + 1) == &e_g_2)
    {
        memset(&e_g_1, sizeof(e_g_1) * 2, 0xff);
        /*
         * No requirement that (&s_g_1 + 1) == &s_g_2) be true.
         */
        memset(&s_g_1, sizeof(e_g_1) * 2, 0xff);
        /*
         * No requirement that (&loc_1 + 1) == &loc_2) be true.
         */
        memset(&loc_1, sizeof(e_g_1) * 2, 0xff);
    }
}
```

— for a function, includes the function body;(99)

# Commentary

A function definition is intended to contain executable statements (that may perform some action) which occupy storage space.

# C++

The C++ Standard does not specify what declarations are definitions, but rather what declarations are not definitions:

> A declaration is a definition unless it declares a function without specifying the function’s body (8.4), ...

# Other Languages

Languages that have a mechanism to support the building of programs from separately translated source files usually refer to the function declaration that contains its body as its definition.