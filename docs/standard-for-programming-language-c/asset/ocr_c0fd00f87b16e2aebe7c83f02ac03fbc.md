```
template <> struct bit_and<void> {
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) & std::forward<U>(u));
using is_transparent = unspecified;
};
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) & std::forward<U>(u));
2 Returns: std::forward<T>(t) & std::forward<U>(u).
```

# ## 20.14.9.2 Class template bit_or [bitwise.operations.or]

```
template <class T = void> struct bit_or {
constexpr T operator()(const T& x, const T& y) const;
};
```

```
constexpr T operator()(const T& x, const T& y) const;
```

+   1 Returns: x | y.

```
template <> struct bit_or<void> {
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) | std::forward<U>(u));
using is_transparent = unspecified;
};
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) | std::forward<U>(u));
```

+   2 Returns: std::forward<T>(t) | std::forward<U>(u).

# ## 20.14.9.3 Class template bit_xor [bitwise.operations.xor]

```
template <class T = void> struct bit_xor {
constexpr T operator()(const T& x, const T& y) const;
};
```

```
constexpr T operator()(const T& x, const T& y) const;
```

+   1 Returns: x ^ y.

```
template <> struct bit_xor<void> {
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) ^ std::forward<U>(u));
using is_transparent = unspecified;
};
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) ^ std::forward<U>(u));
```

+   2 Returns: std::forward<T>(t) ^ std::forward<U>(u).

# ## 20.14.9.4 Class template bit_not [bitwise.operations.not]

```
template <class T = void> struct bit_not {
constexpr T operator()(const T& x) const;
};
```