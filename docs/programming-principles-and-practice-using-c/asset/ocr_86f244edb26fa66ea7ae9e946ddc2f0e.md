Consider this: there are no exceptions in C, so how do we make sure that the files are closed whichever error happens?

# 27.7 Constants and macros

In C, a const is never a compile-time constant:

```
const int max = 30;
const int x; /* const not initialized: OK in C (error in C++) */

void f(int v)
{
    int a1[max]; /* error: array bound not a constant (OK in C++) */
    /* (max is not allowed in a constant expression)! */

    int a2[x]; /* error: array bound not a constant */

    switch (v) {
    case 1:
        /* ... */
        break;
    case max: /* error: case label not a constant (OK in C++) */
        /* ... */
        break;
    }
}
```

The technical reason in C (though not in C++) is that a const is implicitly accessible from other translation units:

```
/* file x.c: */
const int x; /* initialize elsewhere */

/* file xx.c: */
const int x = 7; /* here is the real definition */
```

In C++, that would be two different objects, each called x in its own file. Instead of using const to represent symbolic constants, C programmers tend to use macros. For example:

```
#define MAX 30
```