index of T in Types....

4 Remarks: This function shall not participate in overload resolution unless is_constructible_v<T, initializer_list<U>&, Args...> is true, and T occurs exactly once in Types....

```
template <size_t I, class... Args> void emplace(Args&&... args);
```

5 Requires: I < sizeof...(Types).

6 Effects: Destroys the currently contained value if valueless_by_exception() is false. Then direct-initializes the contained value as if constructing a value of type T_I with the arguments std::forward<Args>(args)....

7 Postconditions: index() is I.

8 Throws: Any exception thrown during the initialization of the contained value.

9 Remarks: This function shall not participate in overload resolution unless is_constructible_v<T_I, Args...> is true. If an exception is thrown during the initialization of the contained value, the variant might not hold a value.

```
template <size_t I, class U, class... Args> void emplace(initializer_list<U> il, Args&&... args);
```

10 Requires: I < sizeof...(Types).

11 Effects: Destroys the currently contained value if valueless_by_exception() is false. Then direct-initializes the contained value as if constructing a value of type T_I with the arguments il, std::forward<Args>(args)....

12 Postconditions: index() is I.

13 Throws: Any exception thrown during the initialization of the contained value.

14 Remarks: This function shall not participate in overload resolution unless is_constructible_v<T_I, initializer_list<U>&, Args...> is true. If an exception is thrown during the initialization of the contained value, the variant might not hold a value.

# 20.7.3.5 Value status [variant.status]

```
constexpr bool valueless_by_exception() const noexcept;
```

1 Effects: Returns false if and only if the variant holds a value.

2 [Note: A variant might not hold a value if an exception is thrown during a type-changing assignment or emplacement. The latter means that even a variant<float, int> can become valueless_by_exception(), for instance by struct S { operator int() { throw 42; }; variant<float, int> v{12.f}; v.emplace<S>(0); — end note]

```
constexpr size_t index() const noexcept;
```

3 Effects: If valueless_by_exception() is true, returns variant_npos. Otherwise, returns the zero-based index of the alternative of the contained value.

# 20.7.3.6 Swap [variant.swap]

```
void swap(variant& rhs) noexcept(see below);
```

1 Requires: Lvalues of type T_i shall be swappable (17.5.3.2) and is_move_constructible_v<T_i> shall be true for all i.