```
--> decltype(std::forward<T>(t) | std::forward<U>(u));
using is_transparent = unspecified;
};
template <class T, class U> constexpr auto operator()((T&& t, U&& u) const
--> decltype(std::forward<T>(t) | std::forward<U>(u));
2 Returns: std::forward<T>(t) | std::forward<U>(u).
```

# 23.14.9.3 Class template bit_xor [bitwise_operations.xor]

```
template <class T = void> struct bit_xor {
constexpr T operator()(const T& x, const T& y) const;
};
constexpr T operator()(const T& x, const T& y) const;
1 Returns: x ^ y.
template <> struct bit_xor<void> {
template <class T, class U> constexpr auto operator()((T&& t, U&& u) const
--> decltype(std::forward<T>(t) ^ std::forward<U>(u));
using is_transparent = unspecified;
};
template <class T, class U> constexpr auto operator()((T&& t, U&& u) const
--> decltype(std::forward<T>(t) ^ std::forward<U>(u));
2 Returns: std::forward<T>(t) ^ std::forward<U>(u).
```

# 23.14.9.4 Class template bit_not [bitwise_operations.not]

```
template <class T = void> struct bit_not {
constexpr T operator()(const T& x) const;
};
constexpr T operator()(const T& x) const;
1 Returns: ~x.
template <> struct bit_not<void> {
template <class T> constexpr auto operator()((T&& t) const
--> decltype(std::forward<T>(t));
using is_transparent = unspecified;
};
template <class T> constexpr auto operator()((T&& t) const
--> decltype(std::forward<T>(t));
2 Returns: ~std::forward<T>(t).
```

# 23.14.10 Function template not_fn [func.not_fn]

```
template <class F> unspecified not_fn(F&& f);
1 Effects: Equivalent to return call_wrapper(std::forward<F>(f)); where call_wrapper is an
exposition only class defined as follows:
class call_wrapper {
```