the ordinary floating store instructions; some implementations have been known to chose to use the faster instructions, effectively rounding an intermediate result in those cases where a register spill had to be made.

# ### Example

In the following:

```
```c
#include <stdio.h>

double f3, f1, f2;

void f(void)
{
    f3=f1+f2; /* The assignment. */

    if (f3 == (f1+f2)) { /* A simple comparison. */
        printf("As expected\n");
    } else
        printf("Did not expect to get here (but it can happen)\n");
    if (f3 == (double)(f1+f2)) /* Another comparison. */
        printf("As expected\n");
    } else
        printf("This never appears\n");
}
```
```

the assignment will scrape off any extra bits that may be held by the processor performing the addition. In the simple comparison it would be tempting (and permitted by the standard) for an implementation, in terms of quality of generated machine code, to perform the addition of f1 and f2, hold the result in a register, and then compare against f3. However, if the result of the addition is not adjusted to contain the same number of representation bits as were stored into f3, there is the possibility that any extra bits returned by the addition operation will cause the another comparison to fail.

> 210 EXAMPLE 5 Rearrangement for floating-point expressions is often restricted because of limitations in precision as well as range. The implementation cannot generally apply the mathematical associative rules for addition or multiplication, nor the distributive rule, because of roundoff error, even in the absence of overflow and underflow. Likewise, implementations cannot generally replace decimal constants in order to rearrange expressions. In the following fragment, rearrangements suggested by mathematical rules for real numbers are often not valid (see F.8).

```
```c
double x, y, z;
/* ... */
x = (x + y) * z;  /* not equivalent to x += y * z; */
z = (x - y) + y;  /* not equivalent to z = x; */
z = x + x + y;    /* not equivalent to z = x + (1.0 + y); */
y = x / 5.0;      /* not equivalent to y = x * 0.2; */
```
```

# ### Commentary

The normal arithmetic identities that hold for unsigned integer types (and sometimes for signed integer types) rarely hold for floating-point types.

# ### C90

This example is new in C99.

# ### Other Languages

Fortran is known for its sophistication in handling floating-point calculations.

# ### Common Implementations

The average application does not use floating-point types. Applications involving intensive floating-point calculations tend to be niche markets, and there are niche vendors who specialize in translating programs that perform lots of floating-point operations.