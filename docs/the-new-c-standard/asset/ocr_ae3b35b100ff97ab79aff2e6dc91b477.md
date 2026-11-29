# Example

```
extern int a[];

void f(void *p)
{
    if (a+1 > p) /* Constraint violation. */
    ;
    if (a+1 > a+2) /* Does not affect the conformance status of the program. */
    ;
}
```

# Semantics

If both of the operands have arithmetic type, the usual arithmetic conversions are performed.

# Commentary

This may also cause the integer promotions to be performed.

# Common Implementations

The comparison (the term relational is not usually used by developers) instructions on some processors can operate on operands of various widths, provided both widths are the same (e.g., those on the Intel x86 processor family can operate on 8-, 16-, or 32-bit operands). If both operands have the same type before the usual arithmetic conversions, an implementation may choose to make use of such instructions.

# Coding Guidelines

The relational operators produce some of the most unexpected results from developers' point of view. The root cause of the unexpected behavior is invariably a difference in the sign of the types after the integer promotions of the operands. Following the guideline recommendation specifying the use of a single integer type reduces the possibility of this unexpected behavior occurring. However, the use of typedef names from the standard header, or third-party libraries (or even the use of some operators), can cause of a mixture of signed types to appear as operands.

The types of the two operands in a relational-expression, after the integer promotions are performed on each of them, shall both be either signed or both unsigned.

# Example

```
#include <stdio.h>

extern int glob;

void f(void)
{
    if (glob > sizeof(glob))
    if (glob < (int)sizeof(glob))
        printf("glob has a negative value\n");
    else
        printf("glob has a positive value\n");
    else if (glob != 0)
        printf("glob has at most 66.66...% chance of being negative\n");
}
```