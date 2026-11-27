of the template definition, for each non-dependent base class (14.6.2.1), if the name of the base class or the name of a member of the base class is the same as the name of a template-parameter, the base class name or member name hides the template-parameter name (3.3.10). [Example:

```
struct A {
    struct B { /* * ... */ };
    int a;
    int Y;
};
```

```
template<class B, class a> struct X : A {
    B b;    // A's B
    a b;    // error: A's a isn't a type name
};
```

— end example]

# 14.6.2 Dependent names [temp.dep]

+   1 Inside a template, some constructs have semantics which may differ from one instantiation to another. Such a construct depends on the template parameters. In particular, types and expressions may depend on the type and/or value of template parameters (as determined by the template arguments) and this determines the context for name lookup for certain names. An expressions may be type-dependent (that is, its type may depend on a template parameter) or value-dependent (that is, its value when evaluated as a constant expression (5.20) may depend on a template parameter) as described in this subclause. In an expression of the form:

```
postfix-expression ( expression-list_opt )
```

where the postfix-expression is an unqualified-id, the unqualified-id denotes a dependent name if

+   (1.1) — any of the expressions in the expression-list is a pack expansion (14.5.3),
+   (1.2) — any of the expressions or braced-init-lists in the expression-list is type-dependent (14.6.2.2), or
+   (1.3) — the unqualified-id is a template-id in which any of the template arguments depends on a template parameter.

If an operand of an operator is a type-dependent expression, the operator also denotes a dependent name. Such names are unbound and are looked up at the point of the template instantiation (14.6.4.1) in both the context of the template definition and the context of the point of instantiation.

+   2 [Example:

```
template<class T> struct X : B<T> {
    typename T::A* pa;
    void f(B<T>* pb) {
        static int i = B<T>::i;
        pb->j++;
    }
};
```

the base class name B<T>, the type name T::A, the names B<T>::i and pb->j explicitly depend on the template-parameter. — end example]

+   3 In the definition of a class or class template, the scope of a dependent base class (14.6.2.1) is not examined during unqualified name lookup either at the point of definition of the class template or member or during an instantiation of the class template or member. [Example:

```
typedef double A;
template<class T> class B {
    typedef int A;
```