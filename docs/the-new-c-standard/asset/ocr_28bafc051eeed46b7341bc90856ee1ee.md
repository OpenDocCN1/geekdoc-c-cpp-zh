```
```c
#include <stdio.h>

extern unsigned short us;
extern signed int si; /* Can hold negative values. */

void f(void)
{
    if (us > si)
        printf("Pass\n");
    else
        printf("Fail\n");
}
```
```

the object we will be promoted to the type **int**. There will not be any change of values. On a host where the types **int** and **short** have the same width, an **unsigned short** will be promoted to **unsigned int**. This will lead to **si** being promoted to **unsigned int** (the usual arithmetic conversions) and a potential change in its value. (If it has a small negative value, it will convert to a large positive value.) The relational comparison will then return a different result than in the previous promotion case.

> **Cg 674.1** An object having an unsigned integer type shall not be implicitly converted to **unsigned int** through the application of the integer promotions.

The consequence of this guideline recommendation is that such conversions need to be made explicit, using a cast to an integer type whose rank is greater than or equal to **int**.

These are called the *integer promotions*.46

# Commentary

This defines the term *integer promotions*. Integer promotions occur when an object having a rank less than **int** appears in certain contexts. This behavior differs from arithmetic conversions where the type of a different object is involved. Integer promotions are affected by the relative widths of types (compared to the width of **int**). If the type **int** has greater width than **short** then, in general (the presence of extended integer types whose rank is also less than **int** can complicate the situation), all types of less rank will convert to **int**. If **short** has the same precision as **int**, an **unsigned short** will invariably promote to an **unsigned int**.

It is possible to design implementations where the integer conversions don't follow a simple pattern, such as the following:

| | |
|---|---|
| signed short 16 bits including sign | unsigned short 24 bits |
| signed int 24 bits including sign | unsigned int 32 bits |

Your author does not know of any implementation that uses this kind of unusual combination of bits for its integer type representation.

# C90

> These are called the *integral promotions*.27

# C++

The C++ Standard uses the C90 Standard terminology (and also points out, 3.9.1p7, “A synonym for integral type is *integer type*.”).

# Other Languages

The *unary numeric promotions* and *binary numeric promotions* in Java have the same effect.