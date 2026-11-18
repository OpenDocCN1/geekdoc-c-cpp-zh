```
void h(int());
void h(int (*))();        // redeclaration of h(int())
void h(int x()) { }       // definition of h(int())
void h(int (*x)()) { }    // ill-formed: redefinition of h(int())
— end example]
```

+   (3.4) — Parameter declarations that differ only in the presence or absence of const and/or volatile are equivalent. That is, the const and volatile type-specifiers for each parameter type are ignored when determining which function is being declared, defined, or called. [Example:

```
typedef const int cInt;

int f (int);
int f (const int);        // redeclaration of f(int)
int f (int) { /* ... */ } // definition of f(int)
int f (cInt) { /* ... */ } // error: redefinition of f(int)
— end example]
```

Only the const and volatile type-specifiers at the outermost level of the parameter type specification are ignored in this fashion; const and volatile type-specifiers buried within a parameter type specification are significant and can be used to distinguish overloaded function declarations.123) In particular, for any type T, “pointer to T”, “pointer to const T”, and “pointer to volatile T” are considered distinct parameter types, as are “reference to T”, “reference to const T”, and “reference to volatile T”.

+   (3.5) — Two parameter declarations that differ only in their default arguments are equivalent. [Example: Consider the following:

```
void f (int i, int j);
void f (int i, int j = 99);        // OK: redeclaration of f(int, int)
void f (int i = 88, int j);        // OK: redeclaration of f(int, int)
void f ();                         // OK: overloaded declaration of f

void prog () {
  f (1, 2);            // OK: call f(int, int)
  f (1);               // OK: call f(int, int)
  f ();                // error: f(int, int) or f()?
}
— end example]
— end note]
```

# 16.2 Declaration matching [over.dcl]

1 Two function declarations of the same name refer to the same function if they are in the same scope and have equivalent parameter declarations (16.1). A function member of a derived class is not in the same scope as a function member of the same name in a base class. [Example:

```
struct B {
  int f(int);
};

struct D : B {
  int f(const char*);
};
```

123) When a parameter type includes a function type, such as in the case of a parameter type that is a pointer to function, the const and volatile type-specifiers at the outermost level of the parameter type specifications for the inner function type are also ignored.