The constructor is explicit if and only if is_convertible_v<const U1&, T1> is false or is_convertible_v<const U2&, T1> is false.

```
```cpp
template <class U1, class U2> EXPLICIT constexpr pair(pair<U1, U2>&& u);
```
```

Effects: Initializes the first element with std::forward<U1>(u.first) and the second element with std::forward<U2>(u.second).

Remarks: This constructor shall not participate in overload resolution unless sizeof...(Types) == 2, is_constructible_v<T0, U1&&> is true and is_constructible_v<T1, U2&&> is true.

The constructor is explicit if and only if is_convertible_v<U1&&, T0> is false or is_convertible_v<U2&&, T1> is false.

```
```cpp
template <class Alloc>
tuple(pair<arg, arg>&& t, const Alloc& a);
template <class Alloc>
EXPLICIT tuple(allocator_arg_t, const Alloc& a, const Types&...);
EXPLICIT template(allocator_arg_t, class... UTypes>
EXPLICIT template(allocator_arg_t, const Alloc& a, UTypes&&...);
template <class Alloc>
tuple(pair<arg, arg>&& t, const Alloc& a, const tuple&);
template <class Alloc, class... UTypes>
EXPLICIT template(allocator_arg_t, const Alloc& a, const tuple<UTypes...>&);
template <class Alloc, class... UTypes>
EXPLICIT template(allocator_arg_t, const Alloc& a, tuple<UTypes...>&&);
template <class Alloc, class U1, class U2>
EXPLICIT template(allocator_arg_t, const Alloc& a, pair<U1, U2>&);
template <class Alloc, class U1, class U2>
EXPLICIT template(allocator_arg_t, const Alloc& a, pair<U1, U2&&>);
```
```

Requires: Alloc shall meet the requirements for an Allocator (17.5.3.5).

Effects: Equivalent to the preceding constructors except that each element is constructed with uses-allocator construction (20.10.7.2).

# 20.5.3.2 Assignment [tuple.assign]

For each tuple assignment operator, an exception is thrown only if the assignment of one of the types in Types throws an exception. In the function descriptions that follow, let i be in the range [0, sizeof...(Types)) in indexing, Ti be the ith type in Types, and Ui be the ith type in a template parameter pack named UTypes, where indexing is zero-based.

```
```cpp
tuple& operator=(const tuple& u);
```
```

Effects: Assigns each element of u to the corresponding element of *this.

Remarks: This operator shall be defined as deleted unless is_copy_assignable_v<Ti> is true for all i.

Returns: *this.

```
```cpp
tuple& operator=(tuple&& u) noexcept(see below);
```
```

Effects: For all i, assigns std::forward<Ti>(get<i>(u)) to get<i>(*this).

Remarks: This operator shall be defined as deleted unless is_move_assignable_v<Ti> is true for all i.

Remarks: The expression inside noexcept is equivalent to the logical AND of the following expressions: is_nothrow_move_assignable_v<Ti,>