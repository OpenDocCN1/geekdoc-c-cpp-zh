18 [Note: Because a using-declarator designates a base class member (and not a member subobject or a member function of a base class subobject), a using-declarator cannot be used to resolve inherited member ambiguities. [Example:

```
struct A { int x(); };
struct B : A { };
struct C : A {
  using A::x;
  int x(int);
};
struct D : B, C {
  using C::x;
  int x(double);
};
int f(D* d) {
  return d->x();  // error: overload resolution selects A::x, but A is an ambiguous base class
}
```

— end example] — end note]

19 A synonym created by a using-declaration has the usual accessibility for a member-declaration. A using-declarator that names a constructor does not create a synonym; instead, the additional constructors are accessible if they would be accessible when used to construct an object of the corresponding base class, and the accessibility of the using-declaration is ignored. [Example:

```
class A {
  private:
    void f(char);
  public:
    void f(int);
  protected:
    void g();
};
class B : public A {
  using A::f;      // error: A::f(char) is inaccessible
  public:
    using A::g;    // B::g is a public synonym for A::g
};
```

— end example]

20 If a using-declaration uses the keyword typename and specifies a dependent name (17.6.2), the name introduced by the using-declaration is treated as a typedef-name (10.1.3).

# 10.3.4 Using directive

```
[namespace.udir]
using-directive:
  attribute-specifier-seq_opt using namespace nested-name-specifier_opt namespace-name ;
```

1 A using-directive shall not appear in class scope, but may appear in namespace scope or in block scope. [Note: When looking up a namespace-name in a using-directive, only namespace names are considered, see 6.4.6. — end note] The optional attribute-specifier-seq appertains to the using-directive.

2 A using-directive specifies that the names in the nominated namespace can be used in the scope in which the using-directive appears after the using-directive. During unqualified name lookup (6.4.1), the names appear as if they were declared in the nearest enclosing namespace which contains both the using-directive and the nominated namespace. [Note: In this context, "contains" means "contains directly or indirectly". — end note]