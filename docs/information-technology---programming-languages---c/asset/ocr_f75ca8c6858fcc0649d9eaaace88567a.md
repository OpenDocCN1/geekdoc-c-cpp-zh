```
template <class T = float> struct B {};
template <template <class TT = float> class T> struct A {
  inline void f();
  inline void g();
};
template <template <class TT> class T> void A<T>::f() {
  T<> t;        // error - TT has no default template argument
}
template <template <class TT = char> class T> void A<T>::g() {
  T<> t;        // OK - T<char>
}
```

— end example]

15 If a template-parameter is a type-parameter with an ellipsis prior to its optional identifier or is a parameter-declaration that declares a parameter pack (8.3.5), then the template-parameter is a template parameter pack (14.5.3). A template parameter pack that is a parameter-declaration whose type contains one or more unexpanded parameter packs is a pack expansion. Similarly, a template parameter pack that is a type-parameter with a template-parameter-list containing one or more unexpanded parameter packs is a pack expansion. A template parameter pack that is a pack expansion shall not expand a parameter pack declared in the same template-parameter-list. [ Example:

```
template <class... Types> class Tuple;        // Types is a template type parameter pack
                                               // but not a pack expansion
template <class T, int... Dims> struct multi_array; // Dims is a non-type template parameter pack
                                               // but not a pack expansion
template<class ... T> struct value_holder {
  template<T... Values> apply { };            // Values is a non-type template parameter pack
};                                            // and a pack expansion
template<class ... T, T... Values> struct static_array;// error: Values expands template type parameter
                                               // pack T within the same template parameter list
```

— end example]

# 14.2 Names of template specializations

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

§ 14.2