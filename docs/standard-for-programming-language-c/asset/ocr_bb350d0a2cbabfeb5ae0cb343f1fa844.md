—end example]

8 If, for a given set of template arguments, a specialization of a template is instantiated that refers to a member of the current instantiation with a qualified-id or class member access expression, the name in the qualified-id or class member access expression is looked up in the template instantiation context. If the result of this lookup differs from the result of name lookup in the template definition context, name lookup is ambiguous.

```
[Example:
struct A {
  int m;
};
struct B {
  int m;
};
template<typename T>
struct C : A, T {
  int f() { return m->m; } // finds A::m in the template definition context
  int g() { return m; }    // finds A::m in the template definition context
};
template int C<> ::f();     // error: finds both A::m and B::m
template int C<> ::g();     // OK, transformation to class member access syntax
                            // does not occur in the template definition context; see 9.2.2
—end example]
```

9 A type is dependent if it is

+   (9.1) — a template parameter,
+   (9.2) — a member of an unknown specialization,
+   (9.3) — a nested class or enumeration that is a dependent member of the current instantiation,
+   (9.4) — a cv-qualified type where the cv-unqualified type is dependent,
+   (9.5) — a compound type constructed from any dependent type,
+   (9.6) — an array type whose element type is dependent or whose bound (if any) is value-dependent,
+   (9.7) — a simple-template-id in which either the template name is a template parameter or any of the template arguments is a dependent type or an expression that is type-dependent or value-dependent or is a pack expansion [Note: This includes an injected-class-name (Clause 9) of a class template used without a template-argument-list. — end note] , or
+   (9.8) — denoted by decltype(expression), where expression is type-dependent (14.6.2.2).

10 [Note: Because typedefs do not introduce new types, but instead simply refer to other types, a name that refers to a typedef that is a member of the current instantiation is dependent only if the type referred to is dependent. — end note]

# 14.6.2.2 Type-dependent expressions [temp.dep.expr]

1 Except as described below, an expression is type-dependent if any subexpression is type-dependent.

2 this is type-dependent if the class type of the enclosing member function is dependent (14.6.2.1).

3 An id-expression is type-dependent if it contains

+   (3.1) — an identifier associated by name lookup with one or more declarations declared with a dependent type,
+   (3.2) — an identifier associated by name lookup with a non-type template-parameter declared with a type that