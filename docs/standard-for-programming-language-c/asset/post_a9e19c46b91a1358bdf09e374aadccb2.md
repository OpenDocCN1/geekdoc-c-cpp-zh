
— end example]

12 A template-parameter shall not be given default arguments by two different declarations in the same scope. [ Example:
```
template<class T = int> class X;
template<class T = int> class X { /* ... */ }; // error
```
— end example]

13 When parsing a default template-argument for a non-type template-parameter, the first non-nested > is taken as the end of the template-parameter-list rather than a greater-than operator. [ Example:
```
template<int i = 3 > 4 // syntax error
class X { /* ... */ };

template<int i = (3 > 4) > // OK
class Y { /* ... */ };
```
— end example]

14 A template-parameter of a template template-parameter is permitted to have a default template-argument. When such default arguments are specified, they apply to the template template-parameter in the scope of the template template-parameter. [ Example:
```
template <class T = float> struct B {};
template <template <class TT = float> class T> struct A {
  inline void f();
  inline void g();
};
template <template <class TT> class T> void A<T>::f() {
  T<> t; // error - TT has no default template argument
}
template <template <class TT = char> class T> void A<T>::g() {
  T<> t; // OK - T<char>
}
```
— end example]

15 If a template-parameter is a type-parameter with an ellipsis prior to its optional identifier or is a parameter-declaration that declares a parameter pack (8.3.5), then the template-parameter is a template parameter pack (14.5.3). A template parameter pack that is a parameter-declaration whose type contains one or more unexpanded parameter packs is a pack expansion. Similarly, a template parameter pack that is a type-parameter with a template-parameter-list containing one or more unexpanded parameter packs is a pack expansion. A template parameter pack that is a pack expansion shall not expand a parameter pack declared in the same template-parameter-list. [ Example:
```
template <class... Types> class Tuple; // Types is a template type parameter pack
template <class T, int... Dims> struct multi_array; // Dims is a non-type template parameter pack
template<class... T> struct value_holder {
  template<T... Values> struct apply {}; // Values is a non-type template parameter pack
}; // and a pack expansion
template<class... T, T... Values> struct static_array; // error: Values expands template type parameter
// pack T within the same template parameter list
```
— end example]

## 14.2 Names of template specializations [temp.names]

1 A template specialization (14.7) can be referred to by a template-id:
```
simple-template-id:
  template-name < template-argument-list_opt >
template-id:
  simple-template-id
  operator-function-id < template-argument-list_opt >
  literal-operator-id < template-argument-list_opt >
template-name:
  identifier
template-argument-list:
  template-argument ... opt
  template-argument-list , template-argument ... opt
template-argument:
  constant-expression
  type-id
  id-expression
```

[ Note: The name lookup rules (3.4) are used to associate the use of a name with a template declaration; that is, to identify a name as a template-name. — end note ]

2 For a template-name to be explicitly qualified by the template arguments, the name must be known to refer to a template.

3 After name lookup (3.4) finds that a name is a template-name or that an operator-function-id or a literal-operator-id refers to a set of overloaded functions any member of which is a function template, if this is followed by a <, the < is always taken as the delimiter of a template-argument-list and never as the less-than operator. When parsing a template-argument-list, the first non-nested >>136) is taken as the ending delimiter rather than a greater-than operator. Similarly, the first non-nested >> is taken as two consecutive but distinct > tokens, the first of which is taken as the end of the template-argument-list and completes the template-id. [ Note: The second > token produced by this replacement rule may terminate an enclosing template-id construct or it may be part of a different construct (e.g. a cast). — end note ] [ Example:
```
template<int I> class X { /* ... */ };
X<1>2 > x;           // syntax error
X<(1>2) > x2;        // OK
template<class T> class Y { /* ... */ };
Y<X<1>> x3;          // OK, same as Y<X<1> > x3;
Y<X<6>>1> x4;        // syntax error
Y<X<(6>>1)> x5;      // OK
```
— end example]

4 When the name of a member template specialization appears after . or -> in a postfix-expression or after a nested-name-specifier in a qualified-id, and the object expression of the postfix-expression is type-dependent or the nested-name-specifier in the qualified-id refers to a dependent type, but the name is not a member of the current instantiation (14.6.2.1), the member template name must be prefixed by the keyword template. Otherwise the name is assumed to name a non-template. [ Example:
```
struct X {
  template <std::size_t> X* alloc();
  template<std::size_t> static X* adjust();
};

template<class T> void f(T* p) {
    T* p1 = p->alloc<200>(); // ill-formed: < means less than
    T* p2 = p->template alloc<200>(); // OK: < starts template argument list
    T::adjust<100>(); // ill-formed: < means less than
    T::template adjust<100>(); // OK: < starts template argument list
}
```
— end example]

136) A `>` that encloses the type-id of a dynamic_cast, static_cast, reinterpret_cast or const_cast, or which encloses the template-arguments of a subsequent template-id, is considered nested for the purpose of this description.

5 A name prefixed by the keyword template shall be a template-id or the name shall refer to a class template. [Note: The keyword template may not be applied to non-template members of class templates. — end note] [Note: As is the case with the typename prefix, the template prefix is allowed in cases where it is not strictly necessary; i.e., when the nested-name-specifier or the expression on the left of the -> or . is not dependent on a template-parameter, the use does not appear in the scope of a template. — end note]

[ Example:
```
template<class T> struct A {
    void f(int);
    template<class U> void f(U);
};

template <class T> void f(T t) {
    A<T> a;
    a.template f<>(t); // OK: calls template
    a.template f(t); // error: not a template-id
}

template <class T> struct B {
    template <class T2> struct C {};
};

// OK: T::template C names a class template:
template <class T, template <class X> class TT = T::template C> struct D {};
D<bool, int> db;
```
— end example]

6 A simple-template-id that names a class template specialization is a class-name (Clause 9).

7 A template-id that names a class template specialization is a type-name.

## 14.3 Template arguments [temp.arg]

1 There are three forms of template-argument, corresponding to the three forms of template-parameter: type, non-type and template. The type and form of each template-argument specified in a template-id shall match the type and form specified for the corresponding parameter declared by the template in its template-parameter-list. When the parameter declared by the template is a template parameter pack (14.5.3), it will correspond to zero or more template-arguments. [Example:
```
template<class T> class Array {
    T* v;
    int sz;
public:
    explicit Array(int);
    T& operator[](int i);
    T& at(int i) { return v[i]; }
};

Array<int> vi(20);
typedef std::complex<double> dcomplex; // std::complex is a standard library template
Array<dcomplex> v2(30);
Array<dcomplex> v3(40);

void bar() {
    v[3] = 7;
    v2[3] = v3.elem(4) = dcomplex(7,8);
}
```
— end example]

2 In a template-argument, an ambiguity between a type-id and an expression is resolved to a type-id, regardless of the form of the corresponding template-parameter.137) [ Example:
```
template<class T> void f();
template<int I> void f();

void g() {
    f< int >(); // int() is a type-id: call the first f()
}
```
— end example]

3 The name of a template-argument shall be accessible at the point where it is used as a template-argument. [Note: If the name of the template-argument is accessible at the point where it is used as a template-argument, there is no further access restriction in the resulting instantiation where the corresponding template-parameter name is used. — end note ] [ Example:
```
template<class T> class X {
    static T t;
};

class Y {
    private:
    struct S { /* ... */ };
    X<S> x; // OK: S is accessible
    // X<Y::S> has a static member of type Y::S
    }; // OK: even though Y::S is private

X<Y>::S y; // error: S not accessible
```
— end example]

For a template-argument that is a class type or a class template, the template definition has special access rights to the members of the template-argument. [ Example:
```
template<template <class TT> class T> class A {
    typename T<int>::S s;
};

template <class U> class B {
    private:
    struct S { /* ... */ };
};

A<B> b; // ill-formed: A has no access to B::S
```

137) There is no such ambiguity in a default template-argument because the form of the template-parameter determines the allowable forms of the template-argument.
