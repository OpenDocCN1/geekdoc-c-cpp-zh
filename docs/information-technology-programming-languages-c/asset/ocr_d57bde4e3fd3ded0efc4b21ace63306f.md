```
};
template<class T> struct X : B<T> {
  A a;        // a has type double
};
```

The type name A in the definition of X<T> binds to the typedef name defined in the global namespace scope, not to the typedef name defined in the base class B<T>. — end example [ Example:

```
struct A {
  struct B { /* ... */ };
  int a;
  int Y;
};
int a;
template<class T> struct Y : T {
  struct B { /* ... */ };   // The B defined in Y
  void f(int i) { a = i; }  // ::a
  Y* p;                     // Y<T>
};
Y<> ya;
```

The members A::B, A::a, and A::Y of the template argument A do not affect the binding of names in Y<>. — end example]

# 17.6.2.1 Dependent types [temp.dep.type]

+   1 A name refers to the current instantiation if it is
+   (1.1) — in the definition of a class template, a nested class of a class template, a member of a class template, or a member of a nested class of a class template, the injected-class-name (Clause 12) of the class template or nested class,
+   (1.2) — in the definition of a primary class template or a member of a primary class template, the name of the class template followed by the template argument list of the primary template (as described below) enclosed in <> (or an equivalent template alias specialization),
+   (1.3) — in the definition of a nested class of a class template, the name of the nested class referenced as a member of the current instantiation, or
+   (1.4) — in the definition of a partial specialization or a member of a partial specialization, the name of the class template followed by the template argument list of the partial specialization enclosed in <> (or an equivalent template alias specialization). If the nth template parameter is a parameter pack, the nth template argument is a pack expansion (17.5.3) whose pattern is the name of the parameter pack.
+   2 The template argument list of a primary template is a template argument list in which the nth template argument has the value of the nth template parameter of the class template. If the nth template parameter is a template parameter pack (17.5.3), the nth template argument is a pack expansion (17.5.3) whose pattern is the name of the template parameter pack.
+   3 A template argument that is equivalent to a template parameter (i.e., has the same constant value or the same type as the template parameter) can be used in place of that template parameter in a reference to the current instantiation. In the case of a non-type template argument, this only applies if the argument was given the value of the template parameter and not an expression in which the template parameter appears as a subexpression. [ Example:

```
template <class T> class A {
```