
template<class T> void g(T);             // #4
void h(int i) {
  f(*i);                                    // error: ambiguous
  g(&i);                                    // OK: calls #3
}
— end example] — end note]

## 17.5.7 Alias templates [temp.alias]

1 A template-declaration in which the declaration is an alias-declaration (Clause 10) declares the identifier to be an alias template. An alias template is a name for a family of types. The name of the alias template is a template-name.

2 When a template-id refers to the specialization of an alias template, it is equivalent to the associated type obtained by substitution of its template-arguments for the template-parameters in the type-id of the alias template. [Note: An alias template name is never deduced. — end note] [Example:
```
template<class T> struct Alloc { /* ... */ };
template<class T> using Vec = vector<T, Alloc<T>>;
Vec<int> v;                                 // same as vector<int, Alloc<int>> v;
template<class T>
void process(Vec<T>& v)
{ /* ... */ }
template<class T>
void process(vector<T>& w)
{ /* ... */ }                                 // error: redefinition
template<template<class> class TT>
void f(TT<int>);
f(v);                                       // error: Vec not deduced
template<template<class,class> class TT>
void g(TT<int, Alloc<int>>);
g(v);                                       // OK: TT = vector
```
— end example]

3 However, if the template-id is dependent, subsequent template argument substitution still applies to the template-id. [Example:
```
template<typename...> using void_t = void;
template<typename T> void f() typename T::foo;
f<int>();                                     // error, int does not have a nested type foo
```
— end example]

4 The type-id in an alias template declaration shall not refer to the alias template being declared. The type produced by an alias template specialization shall not directly or indirectly make use of that specialization. [Example:
```
template <class T> struct A;
template <class T> using B = typename A<T>::U;
template <class T> struct A {
  typedef B<T> U;
};
B<short> b; // error: instantiation of B<short> uses own type via A<short>::U
```
— end example]

## 17.6 Name resolution

Three kinds of names can be used within a template definition:

- (1.1) — The name of the template itself, and names declared within the template itself.
- (1.2) — Names dependent on a template-parameter (17.6.2).
- (1.3) — Names from scopes which are visible within the template definition.

A name used in a template declaration or definition and that is dependent on a template-parameter is assumed not to name a type unless the applicable name lookup finds a type name or the name is qualified by the keyword typename. [Example:

```
// no B declared here

class X;

template<class T> class Y {
  class Z; // forward declaration of member class

  void f() {
    X* a1; // declare pointer to X
    T* a2; // declare pointer to T
    Y* a3; // declare pointer to Y<C>
    Z* a4; // declare pointer to Z
    typedef typename T::A TA;
    T::A* a5; // declare pointer to T's A
    typename T::A* a6; // declare pointer to T's A
    T::A* a7; // T::A is not a type name:
    // multiplication of T::A by a7; ill-formed, no visible declaration of a7
    B* a8; // B is not a type name:
    // multiplication of B by a8; ill-formed, no visible declarations of B and a8
  }
};
— end example]
```

When a qualified-id is intended to refer to a type that is not a member of the current instantiation (17.6.2.1) and its nested-name-specifier refers to a dependent type, it shall be prefixed by the keyword typename, forming a typename-specifier. If the qualified-id in a typename-specifier does not denote a type or a class template, the program is ill-formed.

```
typename-specifier:
  typename nested-name-specifier identifier
  typename nested-name-specifier template_opt simple-template-id
```

If a specialization of a template is instantiated for a set of template-arguments such that the qualified-id prefixed by typename does not denote a type or a class template, the specialization is ill-formed. The usual qualified name lookup (6.4.3) is used to find the qualified-id even in the presence of typename. [Example:

```
struct A {
  struct X {};
  int X;
};

struct B {
  struct X {};
};
template<class T> void f(T t) {
    typename T::X x;
}
void foo() {
    A a;
    B b;
    f(b);        // OK: T::X refers to B::X
    f(a);        // error: T::X refers to the data member A::X not the struct A::X
}
— end example]
```

5 A qualified name used as the name in a class-or-decltype (Clause 13) or an elaborated-type-specifier is implicitly assumed to name a type, without the use of the typename keyword. In a nested-name-specifier that immediately contains a nested-name-specifier that depends on a template parameter, the identifier or simple-template-id is implicitly assumed to name a type, without the use of the typename keyword. [Note: The typename keyword is not permitted by the syntax of these constructs. — end note]

6 If, for a given set of template arguments, a specialization of a template is instantiated that refers to a qualified-id that denotes a type or a class template, and the qualified-id refers to a member of an unknown specialization, the qualified-id shall either be prefixed by typename or shall be used in a context in which it implicitly names a type as described above. [ Example:

```
template <class T> void f(int i) {
    T::x + i;        // T::x must not be a type
}
struct Foo {
    typedef int x;
};
struct Bar {
    static int const x = 5;
};
int main() {
    f<Bar>(1);        // OK
    f<Foo>(1);        // error: Foo::x is a type
}
— end example]
```

7 Within the definition of a class template or within the definition of a member of a class template following the declarator-id, the keyword typename is not required when referring to a name of a previously declared member of the class template that declares a type or a class template. [Note: Such names can be found using unqualified name lookup (6.4.1), class member lookup (6.4.3.1) into the current instantiation (17.6.2.1), or class member access expression lookup (6.4.5) when the type of the object expression is the current instantiation (17.6.2.2). — end note] [ Example:

```
template<class T> struct A {
    typedef int B;
    B b;        // OK, no typename required
};
— end example]
```

8 Knowing which names are type names allows the syntax of every template to be checked. The program is ill-formed, no diagnostic required, if:

- (8.1) — no valid specialization can be generated for a template or a substatement of a constexpr if statement (9.4.1) within a template and the template is not instantiated, or

- (8.2) — every valid specialization of a variadic template requires an empty template parameter pack, or

- (8.3) — a hypothetical instantiation of a template immediately following its definition would be ill-formed due to a construct that does not depend on a template parameter, or

- (8.4) — the interpretation of such a construct in the hypothetical instantiation is different from the interpretation of the corresponding construct in any actual instantiation of the template. [Note: This can happen in situations including the following:

  - (8.4.1) — a type used in a non-dependent name is incomplete at the point at which a template is defined but is complete at the point at which an instantiation is performed, or

  - (8.4.2) — lookup for a name in the template definition found a using-declaration, but the lookup in the corresponding scope in the instantiation does not find any declarations because the using-declaration was a pack expansion and the corresponding pack is empty, or

  - (8.4.3) — an instantiation uses a default argument or default template argument that had not been defined at the point at which the template was defined, or

  - (8.4.4) — constant expression evaluation (8.20) within the template instantiation uses

    - (8.4.4.1) — the value of a const object of integral or unscoped enumeration type or

    - (8.4.4.2) — the value of a constexpr object or

    - (8.4.4.3) — the value of a reference or

    - (8.4.4.4) — the definition of a constexpr function,

  - and that entity was not defined when the template was defined, or,

  - (8.4.5) — a class template specialization or variable template specialization that is specified by a non-dependent simple-template-id is used by the template, and either it is instantiated from a partial specialization that was not defined when the template was defined or it names an explicit specialization that was not declared when the template was defined.

  - — end note]

Otherwise, no diagnostic shall be issued for a template for which a valid specialization can be generated. [Note: If a template is instantiated, errors will be diagnosed according to the other rules in this document. Exactly when these errors are diagnosed is a quality of implementation issue. — end note ] [Example:

```
int j;
template<class T> class X {
    void f(T t, int i, char* p) {
        t = i;        // diagnosed if X<int>::f is instantiated, and the assignment to t is an error
        p = i;        // may be diagnosed even if X<int>::f is not instantiated
        p = j;        // may be diagnosed even if X<int>::f is not instantiated
    }
    void g(T t) {
        +t;           // may be diagnosed even if X<int>::g is not instantiated
    }
};
template<class...> struct A {
    void operator++(int, T... t);    // error: too many parameters
};
template<class...> union X : T... { };    // error: union with base class
template<class...> struct A : T..., T... { };    // error: duplicate base class
```
