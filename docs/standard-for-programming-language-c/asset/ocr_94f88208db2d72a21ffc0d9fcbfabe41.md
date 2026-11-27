Template arguments cannot be deduced from function arguments involving constructs other than the ones specified above.

When the value of the argument corresponding to a non-type template parameter P that is declared with a dependent type is deduced from an expression, the template parameters in the type of P are deduced from the type of the value. [Example:

```
template<long n> struct A {};

template<typename T> struct C;
template<template<typename T, T n> struct C<A<n>> {
    using Q = T;
};

using R = long;        // OK; T was deduced to long from the
using R = C<A<2>>::Q;  // template argument value in the type A<>
```

— end example] The type of N in the type T[N] is std::size_t. [Example:

```
template<typename T> struct S;
template<typename T, T n> struct S<int[n]> {
    using Q = T;
};

using V = decltype(sizeof 0);
using V = S<int[42]>::Q; // OK; T was deduced to std::size_t from the type int[42]
```

— end example]

[Example:

```
template<class T, T i> void f(int (&a)[i]);

int v[10];
void g() {
    f(v);        // OK: T is std::size_t
}
```

— end example]

[Note: Except for reference and pointer types, a major array bound is not part of a function parameter type and cannot be deduced from an argument:

```
template<int i> void f1(int a[10][i]);
template<int i> void f2(int a[i][20]);
template<int i> void f3(int (&a) [i][20]);

void g() {
    int v[10][20];
    f1(v);        // OK: i deduced to be 20
    f1<20>(v);    // OK
    f2(v);        // error: cannot deduce template-argument i
    f2<10>(v);    // OK
    f3(v);        // OK: i deduced to be 10
}
```

— end note]

[Note: If, in the declaration of a function template with a non-type template parameter, the non-type template parameter is used in a subexpression in the function parameter list, the expression is a non-deduced context as specified above. [Example: