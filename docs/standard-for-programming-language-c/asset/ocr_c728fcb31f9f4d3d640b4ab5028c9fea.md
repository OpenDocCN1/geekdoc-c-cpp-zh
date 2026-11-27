```
template <class T, size_t N>
void swap(array<T, N>& x, array<T, N>& y) noexcept(noexcept(x.swap(y)));
```

+   1. Remarks: This function shall not participate in overload resolution unless N == 0 or is_swappable_v<T> is true.
+   2. Effects: As if by x.swap(y).
+   3. Complexity: Linear in N.

# 23.3.7.4 array::size

```
template <class T, size_t N> constexpr size_type array<T, N>::size() const noexcept;
```

+   1. Returns: N.

# 23.3.7.5 array::data

```
constexpr T* data() noexcept;
constexpr const T* data() const noexcept;
```

+   1. Returns: A pointer such that data() == addressof(front()), and [data(), data() + size()) is a valid range.

# 23.3.7.6 array::fill

```
void fill(const T& u);
```

+   1. Effects: As if by fill_n(begin(), N, u).

# 23.3.7.7 array::swap

```
void swap(array& y) noexcept(is_nothrow_swappable_v<T>);
```

+   1. Effects: Equivalent to swap_ranges(begin(), end(), y.begin()).

+   2. [Note: Unlike the swap function for other containers, array::swap takes linear time, may exit via an exception, and does not cause iterators to become associated with the other container. — end note]

# 23.3.7.8 Zero sized arrays

+   1. array shall provide support for the special case N == 0.
+   2. In the case that N == 0, begin() == end() == unique value. The return value of data() is unspecified.
+   3. The effect of calling front() or back() for a zero-sized array is undefined.
+   4. Member function swap() shall have a non-throwing exception specification.

# 23.3.7.9 Tuple interface to class template array

```
template <class T, size_t N>
struct tuple_size<array<T, N>> : integral_constant<size_t, N> {};
```

```
tuple_element<I, array<T, N>>::type
```

+   1. Requires: I < N. The program is ill-formed if I is out of bounds.

+   2. Value: The type T.

```
template <size_t I, class T, size_t N>
constexpr T& get(array<T, N>& a) noexcept;
template <size_t I, class T, size_t N>
constexpr T&& get(array<T, N>&& a) noexcept;
template <size_t I, class T, size_t N>
```