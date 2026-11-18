```
void middle() {
    q();        // error: q not yet declared
}

void q() { /* ... */ }    // definition of X::q

void q() { /* ... */ }    // some other, unrelated q
— end example ]
```

8 Names not covered by these rules have no linkage. Moreover, except as noted, a name declared at block scope (6.3.3) has no linkage. A type is said to have linkage if and only if:

+   (8.1) — it is a class or enumeration type that is named (or has a name for linkage purposes (10.1.3)) and the name has linkage; or
+   (8.2) — It is an unnamed class or unnamed enumeration that is a member of a class with linkage; or
+   (8.3) — it is a specialization of a class template (Clause 17)35; or
+   (8.4) — it is a fundamental type (6.9.1); or
+   (8.5) — it is a compound type (6.9.2) other than a class or enumeration, compounded exclusively from types that have linkage; or
+   (8.6) — it is a cv-qualified (6.9.3) version of a type that has linkage.
+   (8.7) A type without linkage shall not be used as the type of a variable or function with external linkage unless
+   (8.8) — the entity has C language linkage (10.5), or
+   (8.9) — the entity is declared within an unnamed namespace (10.3.1), or
+   (8.9) — the entity is not odr-used (6.2) or is defined in the same translation unit.

> [Note: In other words, a type without linkage contains a class or enumeration that cannot be named outside its translation unit. An entity with external linkage declared using such a type could not correspond to any other entity in another translation unit of the program and thus must be defined in the translation unit if it is odr-used. Also note that classes with linkage may contain members whose types do not have linkage, and that typedefed names are ignored in the determination of whether a type has linkage. — end note]

```
[Example:
template <class T> struct B {
    void g(T) { }
    void h(T);
    friend void i(B, T) { }
};

void f() {
    struct A { int x; };        // no linkage
    A a = { 1 };
    Ba<> ba;                    // declares B4<>::g(A) and B4<>::h(A)
    ba.g(a);                    // OK
    ba.h(a);                    // error: B4<>::h(A) not defined in the translation unit
    i(ba, a);                   // OK
}
— end example]
```

9 Two names that are the same (Clause 6) and that are declared in different scopes shall denote the same

35) A class template has the linkage of the innermost enclosing class or namespace in which it is declared.