# ### 23.14.8.3 Class template logical_not [logical.operations.not]

```
```cpp
template <class T = void> struct logical_not {
  constexpr bool operator()(const T& x) const;
};

constexpr bool operator()(const T& x) const;
```
```

+   1 Returns: !x.

```
```cpp
template <> struct logical_not<void> {
  template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
    -> decltype(std::forward<T>(t));

  using is_transparent = unspecified;
};

template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
  -> decltype(std::forward<T>(t));
```
```

+   2 Returns: !std::forward<T>(t).

# ### 23.14.9 Bitwise operations [bitwise.operations]

+   1 The library provides basic function object classes for all of the bitwise operators in the language (8.11, 8.13, 8.12, 8.3.1).

# ### 23.14.9.1 Class template bit_and [bitwise.operations.and]

```
```cpp
template <class T = void> struct bit_and {
  constexpr T operator()(const T& x, const T& y) const;
};

constexpr T operator()(const T& x, const T& y) const;
```
```

+   1 Returns: x & y.

```
```cpp
template <> struct bit_and<void> {
  template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
    -> decltype(std::forward<T>(t) & std::forward<U>(u));

  using is_transparent = unspecified;
};

template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
  -> decltype(std::forward<T>(t) & std::forward<U>(u));
```
```

+   2 Returns: std::forward<T>(t) & std::forward<U>(u).

# ### 23.14.9.2 Class template bit_or [bitwise.operations.or]

```
```cpp
template <class T = void> struct bit_or {
  constexpr T operator()(const T& x, const T& y) const;
};

constexpr T operator()(const T& x, const T& y) const;
```
```

+   1 Returns: x | y.

```
```cpp
template <> struct bit_or<void> {
```
```