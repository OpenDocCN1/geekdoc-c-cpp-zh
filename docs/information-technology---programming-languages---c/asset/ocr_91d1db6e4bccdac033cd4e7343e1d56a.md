```
template <class T> struct less;
template <class T> struct greater_equal;
template <class T> struct less_equal;
```

```
// 20.8.6, logical operations:
template <class T> struct logical_and;
template <class T> struct logical_or;
template <class T> struct logical_not;
```

```
// 20.8.7, bitwise operations:
template <class T> struct bit_and;
template <class T> struct bit_or;
template <class T> struct bit_xor;
```

```
// 20.8.8, negators:
template <class Predicate> class unary_negate;
template <class Predicate> unary_negate<Predicate> not1(const Predicate&);
template <class Predicate> class binary_negate;
template <class Predicate> binary_negate<Predicate> not2(const Predicate&);
```

```
// 20.8.9, bind:
template<class T> struct is_bind_expression;
template<class T> struct is_placeholder;
```

```
template<class F, class... BoundArgs> unspecified bind(F&&, BoundArgs&&...);
template<class R, class F, class... BoundArgs> unspecified bind(F&&, BoundArgs&&...);
```

```
namespace placeholders {
// M is the implementation-defined number of placeholders
extern unspecified _1;
extern unspecified _2;
...
extern unspecified _M;
}
```

```
// D.9, binders (deprecated):
template <class Fn> class binder1st;
template <class Fn, class T> binder1st<Fn> bind1st(const Fn&, const T&);
template <class Fn> class binder2nd;
template <class Fn, class T> binder2nd<Fn> bind2nd(const Fn&, const T&);
```

```
// D.8.2.1, adaptors (deprecated):
template <class Arg, class Result> class pointer_to_unary_function;
template <class Arg, class Result> pointer_to_unary_function<Arg, Result> ptr_fun(Result (*)(Arg));
template <class Arg1, class Arg2, class Result> class pointer_to_binary_function;
```

§ 20.8