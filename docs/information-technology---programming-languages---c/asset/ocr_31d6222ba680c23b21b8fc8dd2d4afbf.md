```
```cpp
template <class... Types> class tuple; // defined in <tuple>
}
```
```

# ## 20.2.1 Operators

1 To avoid redundant definitions of operator!= out of operator== and operators >, <=, and >= out of operator<, the library provides the following:

```
```cpp
template <class T> bool operator!=(const T& x, const T& y);
```
```

+   2 Requires: Type T is EqualityComparable (Table 17).

+   3 Returns: !(x == y).

```
```cpp
template <class T> bool operator<(const T& x, const T& y);
```
```

+   4 Requires: Type T is LessThanComparable (Table 18).

+   5 Returns: y < x.

```
```cpp
template <class T> bool operator>(const T& x, const T& y);
```
```

+   6 Requires: Type T is LessThanComparable (Table 18).

+   7 Returns: !(y < x).

```
```cpp
template <class T> bool operator<=(const T& x, const T& y);
```
```

+   8 Requires: Type T is LessThanComparable (Table 18).

+   9 Returns: !(x < y).

10 In this library, whenever a declaration is provided for an operator!=, operator>, operator>=, or operator<=, and requirements and semantics are not explicitly provided, the requirements and semantics are as specified in this Clause.

# ## 20.2.2 swap

```
```cpp
template<class T> void swap(T& a, T& b) noexcept(see below);
```
```

+   1 Remark: The expression inside noexcept is equivalent to:
+   is_nothrow_move_constructible<T>::value : value &&
+   is_nothrow_move_assignable<T>::value

+   2 Requires: Type T shall be MoveConstructible (Table 20) and MoveAssignable (Table 22).

+   3 Effects: Exchanges values stored in two locations.

```
```cpp
template<class T, size_t N>
void swap(T (&a)[N], T (&b)[N]) noexcept(noexcept(swap(*a, *b)));
```
```

+   4 Requires: a[i] shall be swappable with (17.6.3.2) b[i] for all i in the range [0,N).

+   5 Effects: swap_ranges(a, a + N, b)