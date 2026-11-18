```
template <class... UTypes> constexpr tuple(tuple<UTypes...>&& u);
```

The constructor is explicit if and only if is_convertible_v<const U&, T_i> is false for at least one i.

```
template <class... UTypes> EXPLICIT constexpr tuple(tuple<UTypes...>&& u);
```

17 Effects: For all i, initializes the i^th element of *this with std::forward<U_i>(get<i>(u)).

18 Remarks: This constructor shall not participate in overload resolution unless

+   (18.1) — sizeof...(Types) == sizeof...(UTypes), and
+   
+   (18.2) — is_constructible_v<T_i, U_i&&> is true for all i, and
+   
+   (18.3) — sizeof...(Types) == 1, or (when Types... expands to T and UTypes... expands to U) is_convertible_v<const U&, T> && is_constructible_v<T, tuple<U>> && is_same_v<T, U> is true.

The constructor is explicit if and only if is_convertible_v<U_i&&, T_i> is false for at least one i.

```
template <class U1, class U2> EXPLICIT constexpr tuple(const pair<U1, U2>& u);
```

19 Effects: Initializes the first element with u.first and the second element with u.second.

20 Remarks: This constructor shall not participate in overload resolution unless sizeof...(Types) == 2, is_constructible_v<T0, const U1&> is true and is_constructible_v<T1, const U2&> is true.

21 The constructor is explicit if and only if is_convertible_v<const U1&, T0> is false or is_convertible_v<const U2&, T1> is false.

```
template <class U1, class U2> EXPLICIT constexpr tuple(pair<U1, U2>&& u);
```

22 Effects: Initializes the first element with std::forward<U1>(u.first) and the second element with std::forward<U2>(u.second).

23 Remarks: This constructor shall not participate in overload resolution unless sizeof...(Types) == 2, is_constructible_v<T0, U1&&> is true and is_constructible_v<T1, U2&&> is true.

24 The constructor is explicit if and only if is_convertible_v<U1&&, T0> is false or is_convertible_v<U2&&, T1> is false.

```
template <class Alloc>
tuple(allocator_arg_t, const Alloc& a);

template <class Alloc>
EXPLICIT tuple(allocator_arg_t, const Alloc& a, const Types&...);

template <class Alloc>
EXPLICIT tuple(allocator_arg_t, const Alloc& a, UTypes&&...);

template <class Alloc>
tuple(allocator_arg_t, const Alloc& a, const tuple&);

template <class Alloc>
tuple(allocator_arg_t, const Alloc& a, tuple&&);

template <class Alloc, class ...UTypes>
EXPLICIT tuple(allocator_arg_t, const Alloc& a, const tuple<UTypes...>&);

template <class Alloc, class ...UTypes>
EXPLICIT tuple(allocator_arg_t, const Alloc& a, tuple<UTypes...>&&);

template <class Alloc, class U1, class U2>
EXPLICIT tuple(allocator_arg_t, const Alloc& a, const pair<U1, U2>&);

template <class Alloc, class U1, class U2>
EXPLICIT tuple(allocator_arg_t, const Alloc& a, pair<U1, U2>&&);
```