Effects: — if valueless_by_exception() && rhs.valueless_by_exception() no effect. Otherwise, — if index() == rhs.index(), calls swap(get<i>(*this), get<i>(rhs)) where i is index(). Otherwise, — exchanges values of rhs and *this.

Throws: If index() == rhs.index(), any exception thrown by swap(get<i>(*this), get<i>(rhs)) with i being index(). Otherwise, any exception thrown by the move constructor of T_i or T_j, with i being index() and j being rhs.index()).

Remarks: If an exception is thrown during the call to function swap(get<i>(*this), get<i>(rhs)), the states of the contained values of *this and of rhs are determined by the exception safety guarantee of swap for lvalues of T_i, with i being index(). If an exception is thrown during the exchange of the values of *this and rhs, the states of the values of *this and of rhs are determined by the exception safety guarantee of variant's move constructor. The expression inside noexcept is equivalent to the logical AND of is_nothrow_move_constructible_v<T_i> && is_nothrow_swappable_v<T_i> for all i.

# 20.7.4 variant helper classes [variant.helper]

```
template <class T> struct variant_size;
```

+   1 Remarks: All specializations of variant_size shall meet the UnaryTypeTrait requirements (20.15.1) with a base characteristic of integral_constant<size_t, N> for some N.

```
template <class T> class variant_size<const T>; template <class T> class variant_size<volatile T>; template <class T> class variant_size<const volatile T>;
```

+   2 Let VS denote variant_size<T> of the cv-unqualified type T. Then each of the three templates shall meet the UnaryTypeTrait requirements (20.15.1) with a base characteristic of integral_constant<size_t, VS::value>.

```
template <class... Types> struct variant_size<variant<Types...>> : integral_constant<size_t, sizeof...(Types)> { };
```

```
template <size_t I, class T> class variant_alternative<I, const T>; template <size_t I, class T> class variant_alternative<I, volatile T>; template <size_t I, class T> class variant_alternative<I, const volatile T>;
```

+   3 Let VA denote variant_alternative<I, T> of the cv-unqualified type T. Then each of the three templates shall meet the TransformationTrait requirements (20.15.1) with a member typedef type that names the following type:

+   (3.1) — for the first specialization, add_const_t<VA::type>, (3.2) — for the second specialization, add_volatile_t<VA::type>, and (3.3) — for the third specialization, add_cv_t<VA::type>.

```
variant_alternative<I, variant<Types...>>::type
```

+   4 Requires: I < sizeof...(Types).

+   5 Value: The type T_I.

# 20.7.5 Value access [variant.get]

```
template <class T, class... Types> constexpr bool holds_alternative(const variant<Types...>& v) noexcept;
```