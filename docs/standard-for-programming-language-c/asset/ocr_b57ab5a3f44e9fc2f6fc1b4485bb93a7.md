```
f(di); // f((B<int>))di
}
— end example]
```

4 [ Example: Here is an example involving conversions on a function argument not involved in *template-parameter* deduction:

```
template<class T> void f(T*, int); // #1
template<class T> void f(T, char); // #2

void h(int* pi, int i, char c) {
  f(pi, i); // #1: f<int*>(pi, i)
  f(pi, c); // #2: f<int*>(pi, c)

  f(1, c); // #2: f<int*>(1, c);
  f(1, 1); // #2: f<int>(i, char(i))
}
— end example]
```

5 Only the signature of a function template specialization is needed to enter the specialization in a set of candidate functions. Therefore only the function template declaration is needed to resolve a call for which a template specialization is a candidate. [ Example:

```
template<class T> void f(T); // declaration

void g() {
  f("Annemarie"); // call of f<const char*>
}
```

The call of f is well-formed even if the template f is only declared and not defined at the point of the call. The program will be ill-formed unless a specialization for f<const char*>, either implicitly or explicitly generated, is present in some translation unit. — end example]

# 14.9 Deduction guides [temp.deduct.guide]

1 Deduction guides are used when a *template-name* appears as a type specifier for a deduced class type (7.1.7.5). Deduction guides are not found by name lookup. Instead, when performing class template argument deduction (13.3.1.8), any deduction guides declared for the class template are considered.

```
deduction-guide:
  explicit-opt template-name ( parameter-declaration-clause ) -> simple-template-id ;
```

2 [ Example:

```
template<class T, class D = int>
struct S {
  T data;
};
template<class U>
S(U) -> Stypename U::type>;

struct A {
  using type = short;
  operator type();
};
};
S x(A()); // x is of type S<short, int>
— end example]
```