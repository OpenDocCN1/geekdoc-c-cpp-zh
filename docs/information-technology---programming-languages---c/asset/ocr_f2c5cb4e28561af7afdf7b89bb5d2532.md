```
template<class T> void swap(T& a, T& b) noexcept(see below);
template <class T, size_t N> void swap(T (&a)[N], T (&b)[N]) noexcept(noexcept(swap(*a, *b)));
```

# // 20.2.3, forward<move>:

```
template <class T> T&& forward(typename remove_reference<T>::type& t) noexcept;
template <class T> T&& forward(typename remove_reference<T>::type&& t) noexcept;
template <class T> typename remove_reference<T>::type&& move(T&& t) noexcept;
template <class T> typename conditional<!is_nothrow_move_constructible<T>::value && is_copy_constructible<T>::value, const T&, T&&>::type move_if_noexcept(T& x) noexcept;
```

# // 20.2.4, declval:

```
template <class T>
typename add_rvalue_reference<T>::type declval() noexcept; // as unevaluated operand
```

# // 20.5, pairs:

```
template <class T1, class T2> struct pair;
```

# // 20.5.3, pair specialized algorithms:

```
bool operator==(const pair<T1,T2>&, const pair<T1,T2>&);
template <class T1, class T2>
bool operator!=(const pair<T1,T2>&, const pair<T1,T2>&);
template <class T1, class T2>
bool operator<(const pair<T1,T2>&, const pair<T1,T2>&);
template <class T1, class T2>
bool operator>(const pair<T1,T2>&, const pair<T1,T2>&);
template <class T1, class T2>
bool operator>=(const pair<T1,T2>&, const pair<T1,T2>&);
template <class T1, class T2>
bool operator<=(const pair<T1,T2>&, const pair<T1,T2>&);
template <class T1, class T2>
void swap(pair<T1,T2>& x, pair<T1,T2>& y) noexcept(noexcept(x.swap(y)));
template <class T1, class T2>
see below make_pair(T1&&, T2&&);
```

# // 20.5.4, tuple-like access to pair:

```
template <class T1, class T2> struct tuple_size;
template <size_t I, class T1, class T2> struct tuple_element<I, pair<T1, T2> >;
template <class T1, class T2> struct tuple_element<0, std::pair<T1, T2> >;
template <class T1, class T2> struct tuple_element<1, std::pair<T1, T2> >;
```

```
template<size_t I, class T1, class T2>
typename tuple_element<I, std::pair<T1, T2> >::type& get(std::pair<T1, T2>&) noexcept;
template<size_t I, class T1, class T2>
typename tuple_element<I, std::pair<T1, T2>&&>::type&& get(std::pair<T1, T2>&&) noexcept;
template<size_t I, class T1, class T2>
typename tuple_element<I, const std::pair<T1, T2> >::type const& get(const std::pair<T1, T2>&) noexcept;
template<size_t I, class T1, class T2>
constexpr typename tuple_element<I, std::pair<T1, T2> >::type& get(pair<T1, T2>&) noexcept;
template<size_t I, class T1, class T2>
constexpr typename tuple_element<I, std::pair<T1, T2>&&>::type&& get(pair<T1, T2>&&) noexcept;
template<size_t I, class T1, class T2>
constexpr typename tuple_element<I, const std::pair<T1, T2> >::type const& get(const pair<T1, T2>&) noexcept;
```

# // 20.5.5, pair piecewise construction

```
struct piecewise_construct_t {};
constexpr piecewise_construct_t piecewise_construct = piecewise_construct_t();
```

§ 20.2