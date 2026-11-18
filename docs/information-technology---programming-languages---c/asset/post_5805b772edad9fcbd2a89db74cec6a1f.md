
## § 14.8.2.5

6 When a type name is specified in a way that includes a non-deduced context, all of the types that comprise that type name are also non-deduced. However, a compound type can include both deduced and non-deduced types. [Example: If a type is specified as A<T>, T<B>::T, both T and T2 are non-deduced. Likewise, if a type is specified as A<T*>, X<T>, T, J, and T are non-deduced. If a type is specified as void f(typename A<T>::T, B, A<T>), the T in A<T>::T::B is non-deduced but the T in A<T> is deduced. — end example]

7 [Example: Here is an example in which different parameter/argument pairs produce inconsistent template argument deductions:

```
template<class T> void f(T x, T y) { /* ... */ }
struct A { /* ... */ };
struct B : A { /* ... */ };
void g(A a, B b) {
  f(a,a); // error: T could be A or B
  f(b,b); // error: T could be A or B
  f(a,a); // OK: T is A
  f(b,b); // OK: T is B
}
```

Here is an example where two template arguments are deduced from a single function parameter/argument pair. This can lead to conflicts that cause type deduction to fail:

```
template<class T, class U> void f( T (*)(T, U, U) );
int g1( int, float, float);
char g2( int, float, float);
int g( int, char, float);
void r() {
  f(g1); // OK: T is int and U is float
  f(g2); // error: T could be char or int
  f(g); // error: U could be char or float
}
```

Here is an example where a qualification conversion applies between the argument type on the function call and the deduced template argument type:

```
template<class T> void f(const T*) { }
int *p;
void s() {
  f(p); // f(const int*)
}
```

Here is an example where the template argument is used to instantiate a derived class type of the corresponding function parameter type:

```
template <class T> struct B { };
template <class T> struct D : public B<T> { };
struct D2 : public B<int> { };
template <class T> void f(B<T>&) {}
void t() {
  D<int> d;
  D2 d2;
  f(d); // calls f(B<int>&)
  f(d2); // calls f(B<int>&)
}
```

— end example]

## § 14.8.2.5

8 A template type argument T, a template template argument TT or a template non-type argument i can be deduced if P and A have one of the following forms:

```
T
cv-list T
T*
T&
T&&
T[integer-constant]
template-name<T> (where template-name refers to a class template)
type(T)
T()
T(T)
type T::*
type T::*
T T::*
T (type::*)()
T (type::*)(T)
type (type::*)(T)
type (T::*)(T)
T (type::*)()
T (T::*)(T)
T (T::*)()
type[4]
template-name<T> (where template-name refers to a class template)
TT<>
TT<i>
TT<>
```

where (T) represents a parameter-type-list where at least one parameter type contains a T, and () represents a parameter-type-list where no parameter type contains a T. Similarly, <T> represents template argument lists where at least one argument contains a T, <i> represents template argument lists where at least one argument contains an i and <> represents template argument lists where no argument contains a T or an i.

9 If P has a form that contains <T> or <i>, then each argument P_i of the respective template argument list P is compared with the corresponding argument A_i of the corresponding template argument list of A. If the template argument list of P contains a pack expansion that is not the last template argument, the entire template argument list is a non-deduced context. If P_i is a pack expansion, then the pattern of P_i is compared with each remaining argument in the template argument list of A. Each comparison deduces template arguments for subsequent positions in the template parameter packs expanded by P_i. During partial ordering (14.8.2.4), if A_i was originally a pack expansion:

- if P does not contain a template argument corresponding to A_i then A_i is ignored;
- otherwise, if P_i is not a pack expansion, template argument deduction fails.

[Example:
template<class T1, class... Z> class S; // #1
template<class T1, class... Z> class S<T1, const Z&...> { }; // #2
template<class T1, class T2> class S<T1, const T2&> { }; // #3
S<int, const int&> s; // both #2 and #3 match; #3 is more specialized

template<class T, class... U> struct A { }; // #1
template<class T1, class T2, class... U> struct A<T1, T2*, U...> { }; // #2
template<class T1, class T2>
struct A<T1, T2> { }; // #3
template struct A<int, int>; // selects #2
— end example ]

## § 14.8.2.5

Similarly, if P has a form that contains (T), then each parameter type P_i of the respective parameter-type-list of P is compared with the corresponding parameter type A_i of the corresponding parameter-type-list of A. If P and A are function types that originated from deduction when taking the address of a function template (14.8.2.2) or when deducing template arguments from a function declaration (14.8.2.6) and P_i and A_i are parameters of the top-level parameter-type-list of P and A, respectively, P_i is adjusted if it is an rvalue reference to a cv-unqualified template parameter and A_i is an lvalue reference, in which case the type of P_i is changed to be the template parameter type (i.e., `T&&` is changed to simply `T`). [Note: As a result, when P_i is `T&&` and A_i is `X&`, the adjusted P_i will be `T`, causing T to be deduced as `X&`. — end note] [Example:

```
template<class T> void f(T&&);
template <> void f(int&) { } // #1
template <> void f(int&&) { } // #2
void g(int i) {
f(i); // calls f<int&>(int&), i.e., #1
f(0); // calls f<int>(int&&), i.e., #2
}
```

— end example ]

If the parameter-declaration corresponding to P_i is a function parameter pack, then the type of its declarator-id is compared with each remaining parameter type in the parameter-type-list of A. Each comparison deduces template arguments for subsequent positions in the template parameter packs expanded by the function parameter pack. During partial ordering (14.8.2.4), if A_i was originally a function parameter pack:

- if P does not contain a function parameter type corresponding to A_i then A_i is ignored;
- otherwise, if P_i is not a function parameter pack, template argument deduction fails.

[Example:

```
template<class T, class... U> void f(T*, U... ) { } // #1
template<class T> void f(T) { } // #2
template void f(int*); // selects #1
```

— end example ]

These forms can be used in the same way as T is for further composition of types. [Example:

```
X<int> (*)(char[6])
```

is of the form

```
template-name<*>(*)(type[1])
```

which is a variant of

```
type (*)(T)
```

where type is X<int> and T is char[6]. — end example ]

Template arguments cannot be deduced from function arguments involving constructs other than the ones specified above.

A template type argument cannot be deduced from the type of a non-type template-argument.

## § 14.8.2.5

14 [Example:
template<class T, T i> void f(double a[10][1]);
int v[10][20];
f(v); // error: argument for template-parameter T cannot be deduced
— end example]

15 [Note: Except for reference and pointer types, a major array bound is not part of a function parameter type and cannot be deduced from an argument:
template<int i> void f1(int a[10][i]);
template<int i> void f2(int a[i][20]);
template<int i> void f3(int (aa)[i][20]);
void g() {
int v[10][20];
f1(v); // OK: i deduced to be 20
f2<20>(v); // OK
f2(v); // error: cannot deduce template-argument i
f2<10>(v); // OK
f3(v); // OK: i deduced to be 10
}

16 If, in the declaration of a function template with a non-type template parameter, the non-type template parameter is used in a subexpression in the function parameter list, the expression is a non-deduced context as specified above. [Example:
template <int i> class A { /* ... */ };
template <int i> void g(A<i+1>);
template <int i> void f(A<i>, A<i+1>);
void k() {
A<1> a1;
A<2> a2;
g(a1); // error: deduction fails for expression i+1
g(a2); // OK
f(a1, a2); // OK
}

— end example] — end note] [Note: Template parameters do not participate in template argument deduction if they are used only in non-deduced contexts. For example,
template<int i, typename T>
T deduce(typename A<T>::X x, T t,
typename B<>::Y y);
A<int> a;
B<77> b;
int x = deduce<77>(a.xm, 62, b.ym);
// T is deduced to be int, a.xm must be convertible to
// A<int>::X
// i is explicitly specified to be 77, b.ym must be convertible
// to B<77>::Y
— end note]

## § 14.8.2.5
