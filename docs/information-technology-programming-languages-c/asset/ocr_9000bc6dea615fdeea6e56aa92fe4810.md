# 23.7.6 Relational operators

```
template <class... Types>
constexpr bool operator==(const variant<Types...>& v, const variant<Types...>& w);
```

+   1 Requires: get<i>(v) == get<i>(w) is a valid expression returning a type that is convertible to bool, for all i.

+   2 Returns: If v.index() != w.index(), false; otherwise if v.valueless_by_exception(), true; otherwise get<i>(v) == get<i>(w) with i being v.index().

```
template <class... Types>
constexpr bool operator!=(const variant<Types...>& v, const variant<Types...>& w);
```

+   3 Requires: get<i>(v) != get<i>(w) is a valid expression returning a type that is convertible to bool, for all i.

+   4 Returns: If v.index() != w.index(), true; otherwise if v.valueless_by_exception(), false; otherwise get<i>(v) != get<i>(w) with i being v.index().

```
template <class... Types>
constexpr bool operator<(const variant<Types...>& v, const variant<Types...>& w);
```

+   5 Requires: get<i>(v) < get<i>(w) is a valid expression returning a type that is convertible to bool, for all i.

+   6 Returns: If v.valueless_by_exception(), false; otherwise if w.valueless_by_exception(), true; otherwise if v.index() < w.index(), true; otherwise if v.index() > w.index(), false; otherwise get<i>(v) < get<i>(w) with i being v.index().

```
template <class... Types>
constexpr bool operator>(const variant<Types...>& v, const variant<Types...>& w);
```

+   7 Requires: get<i>(v) > get<i>(w) is a valid expression returning a type that is convertible to bool, for all i.

+   8 Returns: If v.valueless_by_exception(), false; otherwise if w.valueless_by_exception(), true; otherwise if v.index() < w.index(), false; otherwise if v.index() > w.index(), true; otherwise get<i>(v) > get<i>(w) with i being v.index().

```
template <class... Types>
constexpr bool operator<=(const variant<Types...>& v, const variant<Types...>& w);
```

+   9 Requires: get<i>(v) <= get<i>(w) is a valid expression returning a type that is convertible to bool, for all i.

+   10 Returns: If v.valueless_by_exception(), true; otherwise if w.valueless_by_exception(), false; otherwise if v.index() < w.index(), true; otherwise if v.index() > w.index(), false; otherwise get<i>(v) <= get<i>(w) with i being v.index().

```
template <class... Types>
constexpr bool operator>=(const variant<Types...>& v, const variant<Types...>& w);
```

+   11 Requires: get<i>(v) >= get<i>(w) is a valid expression returning a type that is convertible to bool, for all i.

+   12 Returns: If v.valueless_by_exception(), true; otherwise if w.valueless_by_exception(), false; otherwise if v.index() > w.index(), true; otherwise if v.index() < w.index(), false; otherwise get<i>(v) >= get<i>(w) with i being v.index().