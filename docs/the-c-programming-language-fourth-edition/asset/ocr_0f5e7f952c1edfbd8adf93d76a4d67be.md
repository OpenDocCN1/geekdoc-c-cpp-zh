```
/* ... */
}
```

+   •

In C, a global const by default has external linkage; in C++ it does not and must be initialized, unless explicitly declared extern (§7.5). For example:

```
const int ci;

// OK in C; const not initialized error in C++
```

+   •

In C, names of nested structures are placed in the same scope as the structure in which they are nested. For example:

```
struct S {
    struct T { /* ... */ } t;

    // ...
    p10g564057
};

struct T x;

// OK in C, meaning “S::T x”; not C++
```

+   •

In C++, the name of a class is entered into the scope in which it is declared; thus it cannot have the same name as another type declared in that scope. For example: