+   — it is a cv-qualified (3.9.3) version of a type that has linkage.

A type without linkage shall not be used as the type of a variable or function with external linkage unless

+   — the entity has C language linkage (7.5), or

+   — the entity is declared within an unnamed namespace (7.3.1), or

+   — the entity is not odr-used (3.2) or is defined in the same translation unit.

> [Note: In other words, a type without linkage contains a class or enumeration that cannot be named outside its translation unit. An entity with external linkage declared using such a type could not correspond to any other entity in another translation unit of the program and thus must be defined in the translation unit if it is odr-used. Also note that classes with linkage may contain members whose types do not have linkage, and that typedef names are ignored in the determination of whether a type has linkage. — end note]

# [Example:

```
template <class T> struct B {
  void g(T) { }
  void h(T);
  friend void i(B, T) { }
};

void f() {
  struct A { int x; }; // no linkage
  A a = { 1 };
  B<A> ba;        // declares B<A>::g(A) and B<A>::h(A)
  ba.g(a);        // OK
  ba.h(a);        // error: B<A>::h(A) not defined in the translation unit
  i(ba, a);       // OK
}
```

# — end example]

9 Two names that are the same (Clause 3) and that are declared in different scopes shall denote the same variable, function, type, enumerator, template or namespace if

+   — both names have external linkage or else both names have internal linkage and are declared in the same translation unit; and

+   — both names refer to members of the same namespace or to members, not by inheritance, of the same class; and

+   — when both names denote functions, the parameter-type-lists of the functions (8.3.5) are identical; and

+   — when both names denote function templates, the signatures (14.5.6.1) are the same.

10 After all adjustments of types (during which typedefs (7.1.3) are replaced by their definitions), the types specified by all declarations referring to a given variable or function shall be identical, except that declarations for an array object can specify types that differ by the presence or absence of a major array bound (8.3.4). A violation of this rule on type identity does not require a diagnostic.

11 [Note: Linkage to non-C++ declarations can be achieved using a linkage-specification (7.5). — end note]

# § 3.5