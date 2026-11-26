When GCC 3.4.6 compiles this code with optimization, the assignment through the aliased pointer is effectively eliminated.

# 4.8.4 Compliant Solution

This compliant solution uses a `union` type that includes a type compatible with the effective type of the object:

```
#include <stdio.h>

void func(void) {
    union {
        short a[2];
        int i;
    } u;

    u.a[0]=0x1111;
    u.a[1]=0x1111;
    u.i = 0x22222222;

    printf("%x %x\n", u.a[0], u.a[1]);

    /* ... */
}
```

The `printf()` behavior in this compliant solution is unspecified, but it is commonly accepted as an implementation extension. (See unspecified behavior 11.)

This function typically outputs “2222 2222.” However, there is no guarantee that this will be true, even on implementations that defined the unspecified behavior; values of type `short` need not have the same representation as values of type `int`.

# 4.8.5 Noncompliant Code Example

In this noncompliant code example, a `gadget` object is allocated, then `realloc()` is called to create a `widget` object using the memory from the `gadget` object. Although reusing memory to change types is acceptable, accessing the memory copied from the original object is undefined behavior.

```
#include <stdlib.h>

struct gadget {
    int i;
    double d;
    char *p;
};

struct widget {
```