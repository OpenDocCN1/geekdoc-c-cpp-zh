definition of x. However, the inconsistent declarations of b are uncaught on popular implementations, and the missing definition of c is typically only caught if c is used.

Note that a variable defined without an initializer in the global or a namespace scope is initialized by default (§6.3.5.1). This is *not* the case for non-static local variables or objects created on the free store (§11.2).

Outside a class body, an entity must be declared before it is used (§6.3.4). For example: ptg10564057

```
// file1.cpp:
int g0() { return f()+7; }
// error : f() not (yet) declared
int f() { return x; }
// error : x not (yet) declared
int x;
```

A name that can be used in translation units different from the one in which it was defined is said to have *external linkage*. All the names in the previous examples have external linkage. A name that can be referred to only in the translation unit in which it is defined is said to have *internal linkage*.

For example:

```
static int x1 = 1;
// internal linkage: not accessible from other translation units
const char x2 = 'a';
// internal linkage: not accessible from other translation units
```