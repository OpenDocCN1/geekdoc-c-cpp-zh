```
template <class T> constexpr bool operator==(const T& v, const optional<T&> x);
Effects: Equivalent to: return bool(x) ? v == *x : false;

template <class T> constexpr bool operator!=(const optional<T&> x, const T& v);
Effects: Equivalent to: return bool(x) ? *x != v : true;

template <class T> constexpr bool operator!=(const T& v, const optional<T&> x);
Effects: Equivalent to: return bool(x) ? v != *x : true;

template <class T> constexpr bool operator<(const optional<T&> x, const T& v);
Effects: Equivalent to: return bool(x) ? *x < v : true;

template <class T> constexpr bool operator<(const T& v, const optional<T&> x);
Effects: Equivalent to: return bool(x) ? v < *x : false;

template <class T> constexpr bool operator<=(const optional<T&> x, const T& v);
Effects: Equivalent to: return bool(x) ? *x <= v : true;

template <class T> constexpr bool operator<=(const T& v, const optional<T&> x);
Effects: Equivalent to: return bool(x) ? v <= *x : false;

template <class T> constexpr bool operator>(const optional<T&> x, const T& v);
Effects: Equivalent to: return bool(x) ? *x > v : false;

template <class T> constexpr bool operator>(const T& v, const optional<T&> x);
Effects: Equivalent to: return bool(x) ? v > *x : true;

template <class T> constexpr bool operator>=(const optional<T&> x, const T& v);
Effects: Equivalent to: return bool(x) ? *x >= v : false;

template <class T> constexpr bool operator>=(const T& v, const optional<T&> x);
Effects: Equivalent to: return bool(x) ? v >= *x : true;
```

# 20.6.9 Specialized algorithms [optional.specalg]

```
template <class T> void swap(optional<T&> x, optional<T&> y) noexcept(noexcept(x.swap(y)));
```

+   1. Effects: Calls x.swap(y).
+   2. Remarks: This function shall not participate in overload resolution unless is_move_constructible_v<T> is true and is_swappable_v<T> is true.

```
template <class T> constexpr optional<decay_t<T>> make_optional(T&& v);
```

+   3. Returns: optional<decay_t<T>>(std::forward<T>(v)).

```
template <class T, class... Args> constexpr optional<T> make_optional(Args&&... args);
```

+   4. Effects: Equivalent to: return optional<T>(in_place, std::forward<Args>(args)...);

```
template <class T, class U, class... Args> constexpr optional<T> make_optional(initializer_list<U> il, Args&&... args);
```

+   5. Effects: Equivalent to: return optional<T>(in_place, il, std::forward<Args>(args)...);