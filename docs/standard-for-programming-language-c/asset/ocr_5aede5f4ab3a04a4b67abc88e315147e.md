```
template <int i> class A { /* ... */ };
template <int i> void g(int i->*);
template <int i> void f(int i->*);
void k() {
  A<1> a1;
  A<> a2;
  g(a1); // error: deduction fails for expression i+1
  g<0>(a1); // OK
  f(a1, a2); // OK
}
[-- end example ] [-- end note ]
```

17 [Note: Template parameters do not participate in template argument deduction if they are used only in non-deduced contexts. For example,

template<int i, typename T>
T deduce(typename A<T>::X x, // T is not deduced here
         T, // but T is deduced here
         typename B<1>::Y y); // i is not deduced here
A<int> a;
B<77> b;
int x = deduce<77>(a.x, 62, b.ym);
// T is deduced to be int, a.xm must be convertible to
// A<int>::X
// i is explicitly specified to be 77, b.ym must be convertible
// to B<77>::Y
[-- end note ]

18 If P has a form that contains <i>, and if the type of i differs from the type of the corresponding template parameter of the template named by the enclosing simple-template-id, deduction fails. If P has a form that contains [i], and if the type of i is not an integral type, deduction fails.142) [Example:

template<int i> class A { /* ... */ };
template<short s> void f(A<s>*);
void k() {
  A<> a;
  f(a); // error: deduction fails for conversion from int to short
  f<1>(a); // OK
}

template<const short cs> class B { };
template<short s> void g(B<s>);
void k() {
  B<> b;
  g(b); // OK: cv-qualifiers are ignored on template parameter types
}
[-- end example ]

19 A template-argument can be deduced from a function, pointer to function, or pointer to member function type.
[Example:
template<class T> void f(void(*)(T,int));
]

142) Although the template-argument corresponding to a template-parameter of type bool may be deduced from an array bound, the resulting value will always be true because the array bound will be nonzero.