```
if (atexit(exit1) != 0) {
    /* Handle error */
}
if (atexit(exit2) != 0) {
    /* Handle error */
}
/* ... Program code ... */
return 0;
```

Functions registered by the `atexit()` function are called in the reverse order from which they were registered. Consequently, if `exit2()` exits in any way other than by returning, `exit1()` will not be executed. The same may also be true for `atexit()` handlers installed by support libraries.

# 11.3.2 Compliant Solution

A function that is registered as an exit handler by `atexit()` must exit by returning, as in this compliant solution:

```
#include <stdlib.h>

void exit1(void) {
    /* ... Cleanup code ... */
    return;
}

void exit2(void) {
    extern int some_condition;
    if (some_condition) {
        /* ... More cleanup code ... */
    }
    return;
}

int main(void) {
    if (atexit(exit1) != 0) {
        /* Handle error */
    }
    if (atexit(exit2) != 0) {
        /* Handle error */
    }
    /* ... Program code ... */
    return 0;
}
```