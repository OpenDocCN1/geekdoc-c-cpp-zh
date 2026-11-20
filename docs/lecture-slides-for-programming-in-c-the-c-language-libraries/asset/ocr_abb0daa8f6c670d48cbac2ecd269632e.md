sometimes highly beneficial to have means to indicate to compiler that aliasing cannot occur (so that compiler can better optimize code)

although not part of C++ standard, some compilers support special keyword for this purpose; for example:

+   - GCC and Clang support __restrict__ keyword
+   - MSVC supports __restrict keyword

keyword can be applied to pointer or reference

during execution of block in which restricted pointer/reference p is declared, if some object that is accessible through p (directly or indirectly) is modified by any means, then all access to that object in that block must occur through p (directly or indirectly)

important only to use __restrict__ if certain that no aliasing can occur; otherwise, code behavior likely to be incorrect

example:

```
void func(int* __restrict__ p, int* __restrict__ q) {
    // compiler can safely assume that any data modified though p
    // will only be accessed through p; and similarly for q
    // thus, data pointed to by p and q cannot overlap
    // ... (code modifies data pointed to by p and q)
}
```