```
void h(char,int);
int m() {
  f(ag);   // error: ambiguous
  f(&h);   // OK: void h(char,int) is a unique match
  f(&foo); // error: type deduction fails because foo is a template
}
```

20 A template type-parameter cannot be deduced from the type of a function default argument. [ Example:

```
template <class T> void f(T = 5, T = 7);
void g() {
  f();       // OK: f<int>(1,7)
  f();       // error: cannot deduce T
  f<int>();  // OK: call f<int>(5,7)
}
```

21 The template-argument corresponding to a template template-parameter is deduced from the type of the template-argument of a class template specialization used in the argument list of a function call. [ Example:

```
template <template <class T> class X> struct A { };
template <template <class T> class X> void f(A<X> ) { }
template <class T> struct B { };
A<B> ab;
f(ab);   // calls f(A<B>)
```

22 [ Note: Template argument deduction involving parameter packs (17.5.3) can deduce zero or more arguments for each parameter pack. — end note ] [ Example:

```
template <class> struct X { };
template <class R, class ... ArgTypes> struct X<R(int, ArgTypes ...)> { };
template <class ... Types> struct Y { };
template <class T, class ... Types> struct Y<T, Types& ... > { };

template <class ... Types> int f(void (*)(Types ...));
void g(int, float);

X<int> x1;        // uses primary template
X<int, float, double> x2; // uses partial specialization; ArgTypes contains float, double
X<int(float, int)> x3;    // uses primary template
Y<> y1;           // uses primary template; Types is empty
Y<int, float, double&> y2; // uses partial specialization; T is int&, Types contains float, double
Y<int, float, double> y3; // uses partial specialization; Types contains int, float, double
int fv = f(g);    // OK: Types contains int, float
```

# 17.8.2.6 Deducing template arguments from a function declaration [temp.deduct.decl]

1 In a declaration whose declarator-id refers to a specialization of a function template, template argument deduction is performed to identify the specialization to which the declaration refers. Specifically, this is done for explicit instantiations (17.7.2), explicit specializations (17.7.3), and certain friend declarations (17.5.4). This is also done to determine whether a declaration of a function template specialization matches a placement operator new (6.7.4.2, 8.3.4). In all these cases, P is the type of the function template being considered as a potential match and A is either the function type from the declaration or the type of the deallocation function that would match the placement operator new as described in 8.3.4. The deduction is done as