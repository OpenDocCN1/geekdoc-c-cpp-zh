```
void f();             // external linkage
inline void m();      // external linkage
extern void n();      // external linkage
static void n();      // internal linkage
inline void n();      // internal linkage
static int a;         // a has internal linkage
int a;                // error: two definitions
static int b;         // b has internal linkage
extern int b;         // b still has internal linkage
int c;                // c has external linkage
static int c;         // error: inconsistent linkage
extern int d;         // d has external linkage
static int d;         // error: inconsistent linkage
```

— end example]

9 The name of a declared but undefined class can be used in an extern declaration. Such a declaration can only be used in ways that do not require a complete class type. [ Example:

```
struct S;
extern S a;
extern S f();
extern void g(S);
void h() {
    g(a);             // error: S is incomplete
    f();              // error: S is incomplete
}
```

— end example]

10 The mutable specifier can be applied only to names of class data members (9.2) and cannot be applied to names declared const or static, and cannot be applied to reference members. [ Example:

```
class X {
    mutable const int* p;    // OK
    mutable int* const q;    // ill-formed
};
```

— end example]

11 The mutable specifier on a class data member nullifies a const specifier applied to the containing class object and permits modification of the mutable class member even though the rest of the object is const (7.1.6.1).

# 7.1.2 Function specifiers [dcl.fct.spec]

1 Function-specifiers can be used only in function declarations.

+   function-specifier:
+   inline
+   virtual
+   explicit