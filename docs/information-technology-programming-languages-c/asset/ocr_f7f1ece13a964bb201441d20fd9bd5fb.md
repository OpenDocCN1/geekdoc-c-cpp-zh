+   (24.10) — is_convertible_v<const optional<V>&&, T> is false,
+   (24.11) — is_assignable_v<T&, optional<V>&> is false,
+   (24.12) — is_assignable_v<T&, optional<V>&&> is false,
+   (24.13) — is_assignable_v<T&, const optional<V>&> is false, and
+   (24.14) — is_assignable_v<T&, const optional<V>&&> is false.

```
template <class... Args> T& emplace(Args&&... args);
```

+   25 Requires: is_constructible_v<T, Args&&...> is true.
+   26 Effects: Calls *this = nullopt. Then initializes the contained value as if direct-non-list-initializing
+   an object of type T with the arguments std::forward<Args>(args)....
+   27 Postconditions: *this contains a value.
+   28 Returns: A reference to the new contained value.
+   29 Throws: Any exception thrown by the selected constructor of T.
+   30 Remarks: If an exception is thrown during the call to T’s constructor, *this does not contain a value,
+   and the previous *val (if any) has been destroyed.

```
template <class U, class... Args> T& emplace(initializer_list<U> il, Args&&... args);
```

+   31 Effects: Calls *this = nullopt. Then initializes the contained value as if direct-non-list-initializing
+   an object of type T with the arguments il, std::forward<Args>(args)....
+   32 Postconditions: *this contains a value.
+   33 Returns: A reference to the new contained value.
+   34 Throws: Any exception thrown by the selected constructor of T.
+   35 Remarks: If an exception is thrown during the call to T’s constructor, *this does not contain a value,
+   and the previous *val (if any) has been destroyed. This function shall not participate in overload
+   resolution unless is_constructible_v<T, initializer_list<U>&, Args&&...> is true.

# ## 23.6.3.4 Swap

```
void swap(optional& rhs) noexcept(see below);
```

+   1 Requires: Lvalues of type T shall be swappable and is_move_constructible_v<T> is true.
+   2 Effects: See Table 39.
+   3 Throws: Any exceptions thrown by the operations in the relevant part of Table 39.
+   4 Remarks: The expression inside noexcept is equivalent to:
+   is_nothrow_move_constructible_v<T>&& is_nothrow_swappable_v<T>

If any exception is thrown, the results of the expressions bool(*this) and bool(rhs) remain unchanged.
If an exception is thrown during the call to function swap, the state of *val and *rhs.val is determined
by the exception safety guarantee of swap for values of T. If an exception is thrown during the call to
T’s move constructor, the state of *val and *rhs.val is determined by the exception safety guarantee
of T’s move constructor.

# ## 23.6.3.5 Observers

```
constexpr const T* operator->() const noexcept;
constexpr T* operator->() noexcept;
```

+   1 Requires: *this contains a value.