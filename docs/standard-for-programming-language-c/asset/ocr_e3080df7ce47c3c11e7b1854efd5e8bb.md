```
// 20.2.3, swap
template <class T>
void swap(T& a, T& b) noexcept(see below);
template <class T, size_t N>
void swap(T (a0)[N], T (b0)[N]) noexcept(is_nothrow_swappable_v<T>);
```

```
// 20.2.4, exchange
template <class T, class U = T>
T exchange(T& obj, U&& new_val);
```

```
// 20.2.5, forward/move
template <class T>
constexpr T&& forward(remove_reference_t<T>& t) noexcept;
template <class T>
constexpr T&& forward(remove_reference_t<T>&& t) noexcept;
template <class T>
constexpr remove_reference_t<T>&& move(T&&) noexcept;
template <class T>
constexpr conditional_t<
    !is_nothrow_move_constructible_v<T>&& is_copy_constructible_v<T>, const T&, T&&>
move_if_noexcept(T& x) noexcept;
```

```
// 20.2.6, as_const
template <class T>
constexpr add_const_t<T>& as_const(T& t) noexcept;
template <class T>
void as_const(const T&&) = delete;
```

```
// 20.2.7, declval
template <class T>
add_rvalue_reference_t<T> declval() noexcept; // as unevaluated operand
```

```
// 20.3, Compile-time integer sequences
template <class T, T...>
struct integer_sequence;
template <size_t... I>
using index_sequence = integer_sequence<size_t, I...>;
template <class T, T N>
using make_integer_sequence = integer_sequence<T, see below>;
template <size_t N>
using make_index_sequence = make_integer_sequence<size_t, N>;
template <class... T>
using index_sequence_for = make_index_sequence<sizeof...(T)>;
```

```
// 20.4, class template pair
template <class T1, class T2>
struct pair;
```

```
// 20.4.3, pair specialized algorithms
template <class T1, class T2>
constexpr bool operator==(const pair<T1, T2>&, const pair<T1, T2>&);
template <class T1, class T2>
constexpr bool operator< (const pair<T1, T2>&, const pair<T1, T2>&);
```