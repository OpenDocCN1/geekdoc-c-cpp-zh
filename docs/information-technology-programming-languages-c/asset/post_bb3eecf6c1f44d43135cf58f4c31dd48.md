
template <class T, class U> constexpr bool operator==(const optional<T>&, const U&);
template <class T, class U> constexpr bool operator==(const U&, const optional<T>&);
template <class T, class U> constexpr bool operator!=(const optional<T>&, const U&);
template <class T, class U> constexpr bool operator!=(const U&, const optional<T>&);
template <class T, class U> constexpr bool operator<(const optional<T>&, const U&);
template <class T, class U> constexpr bool operator<(const U&, const optional<T>&);
template <class T, class U> constexpr bool operator>(const optional<T>&, const U&);
template <class T, class U> constexpr bool operator>(const U&, const optional<T>&);
template <class T, class U> constexpr bool operator<=(const optional<T>&, const U&);
template <class T, class U> constexpr bool operator<=(const U&, const optional<T>&);
template <class T, class U> constexpr bool operator>=(const optional<T>&, const U&);
template <class T, class U> constexpr bool operator>=(const U&, const optional<T>&);

```
// 23.6.9, specialized algorithms
void swap(optional<T>&, optional<T>&) noexcept(see below);
template <class T>
constexpr optional<T> make_optional(T&&);
template <class T, class... Args>
constexpr optional<T> make_optional(Args&&... args);
template <class T, class U, class... Args>
constexpr optional<T> make_optional(initializer_list<U> il, Args&&... args);
}
```

```
// 23.6.10, hash support
template <class T> struct hash;
template <class T> struct hash<optional<T>>;
}
```

- 1 A program that necessitates the instantiation of template optional for a reference type, or for possibly cv-qualified types in_place_t or nullopt_t is ill-formed.

## 23.6.3 Class template optional [optional.optional]

```
template <class T>
class optional {
public:
using value_type = T;

// 23.6.3.1, constructors
constexpr optional() noexcept;
constexpr optional(nullopt_t) noexcept;
constexpr optional(const optional&);
constexpr optional(optional&&) noexcept(see below);
template <class... Args>
constexpr explicit optional(in_place_t, Args&&...);
template <class U, class... Args>
constexpr explicit optional(in_place_t, initializer_list<U>, Args&&...);
template <class U = T>
explicit constexpr optional(U&&);
template <class U>
explicit constexpr optional(const optional<U>&);
template <class U>
explicit constexpr optional(optional<U>&&);

// 23.6.3.2, destructor
~optional();

// 23.6.3.3, assignment
optional& operator=(nullopt_t) noexcept;
optional& operator=(const optional&);
optional& operator=(optional&&) noexcept(see below);
template <class U = T> optional& operator=(U&&);
template <class U> optional& operator=(const optional<U>&);
template <class U> optional& operator=(optional<U>&&);
template <class... Args> T& emplace(Args&&...);
template <class U, class... Args> T& emplace(initializer_list<U>, Args&&...);
// 23.6.3.4, swap
void swap(optional&) noexcept(see below);
```

```
// 23.6.3.5, observers
constexpr const T* operator->() const;
constexpr T* operator->();
constexpr const T& operator*() const&;
constexpr T& operator*() &;
constexpr T&& operator*() &&;
constexpr const T&& operator*() const&&;
constexpr explicit operator bool() const noexcept;
constexpr bool has_value() const noexcept;
constexpr const T& value() const&;
constexpr T& value() &;
constexpr T&& value() &&;
constexpr const T&& value() const&&;
template <class U> constexpr T value_or(U&&) const&;
template <class U> constexpr T value_or(U&&) &&;
```

```
// 23.6.3.6, modifiers
void reset() noexcept;
private:
T *val; // exposition only
};
```

```
template<class T> optional(T) -> optional<T>;
```

- 1 Any instance of optional<T> at any given time either contains a value or does not contain a value. When an instance of optional<T> contains a value, it means that an object of type T, referred to as the optional object's contained value, is allocated within the storage of the optional object. Implementations are not permitted to use additional storage, such as dynamic memory, to allocate its contained value. The contained value shall be allocated in a region of the optional<T> storage suitably aligned for the type T. When an object of type optional<T> is contextually converted to bool, the conversion returns true if the object contains a value; otherwise the conversion returns false.

- 2 Member val is provided for exposition only. When an optional<T> object contains a value, val points to the contained value.

- 3 T shall be an object type and shall satisfy the requirements of Destructible (Table 27). [optional.ctor]

### 23.6.3.1 Constructors

```
[optional.ctor]
constexpr optional() noexcept;
constexpr optional(nullopt_t) noexcept;
```

- 1 Postconditions: *this does not contain a value.

- 2 Remarks: No contained value is initialized. For every object type T these constructors shall be constexpr constructors (10.1.5).

constexpr optional(const optional& rhs);

- 3 Effects: If rhs contains a value, initializes the contained value as if direct-non-list-initializing an object of type T with the expression *rhs.

- 4 Postconditions: bool(rhs) == bool(*this).

- 5 Throws: Any exception thrown by the selected constructor of T.

- 6 Remarks: This constructor shall be defined as deleted unless is_copy_constructible_v<T> is true. If is_trivially_copy_constructible_v<T> is true, this constructor shall be a constexpr constructor.

constexpr optional(optional&& rhs) noexcept(see below);

- 7 Effects: If rhs contains a value, initializes the contained value as if direct-non-list-initializing an object of type T with the expression std::move(*rhs). bool(rhs) is unchanged.

- 8 Postconditions: bool(rhs) == bool(*this).

- 9 Throws: Any exception thrown by the selected constructor of T.

- 10 Remarks: The expression inside noexcept is equivalent to is_nothrow_move_constructible_v<T>. This constructor shall not participate in overload resolution unless is_move_constructible_v<T> is true. If is_trivially_move_constructible_v<T> is true, this constructor shall be a constexpr constructor.

template<class... Args> constexpr explicit optional(in_place_t, Args&&... args);

- 11 Effects: Initializes the contained value as if direct-non-list-initializing an object of type T with the arguments std::forward<Args>(args)....

- 12 Postconditions: *this contains a value.

- 13 Throws: Any exception thrown by the selected constructor of T.

- 14 Remarks: If T's constructor selected for the initialization is a constexpr constructor, this constructor shall be a constexpr constructor. This constructor shall not participate in overload resolution unless is_constructible_v<T, Args&&...> is true.

template<class U, class... Args>
constexpr explicit optional(in_place_t, initializer_list<U> il, Args&&... args);

- 15 Effects: Initializes the contained value as if direct-non-list-initializing an object of type T with the arguments il, std::forward<Args>(args)....

- 16 Postconditions: *this contains a value.

- 17 Throws: Any exception thrown by the selected constructor of T.

- 18 Remarks: This constructor shall not participate in overload resolution unless is_constructible_v<T, initializer_list<U>&, Args&&...> is true. If T's constructor selected for the initialization is a constexpr constructor, this constructor shall be a constexpr constructor.

- 19 [Note: The following constructors are conditionally specified as explicit. This is typically implemented by declaring two such constructors, of which at most one participates in overload resolution. — end note]

template<class U = T> explicit constexpr optional(U&& v);

- 20 Effects: Initializes the contained value as if direct-non-list-initializing an object of type T with the expression std::forward<U>(v).

- 21 Postconditions: *this contains a value.

- 22 Throws: Any exception thrown by the selected constructor of T.

- 23 Remarks: If T's selected constructor is a constexpr constructor, this constructor shall be a constexpr constructor. This constructor shall not participate in overload resolution unless is_constructible_v<T, U&&> is true, is_same_v<decay_t<U>, in_place_t> is false, and is_same_v<optional<T>, decay_t<U>> is false. The constructor is explicit if and only if is_convertible_v<U&&, T> is false.

```
template <class U> explicit(const optional<U>&& rhs);
```

- 24 Effects: If rhs contains a value, initializes the contained value as if direct-non-list-initializing an object of type T with the expression *rhs.

- 25 Postconditions: bool(rhs) == bool(*this).

- 26 Throws: Any exception thrown by the selected constructor of T.

- 27 Remarks: This constructor shall not participate in overload resolution unless
  - is_constructible_v<T, const U&> is true,
  - is_constructible_v<T, optional<U>&&> is false,
  - is_constructible_v<T, optional<U&&>&> is false,
  - is_constructible_v<T, const optional<U>&&> is false,
  - is_constructible_v<T, const optional<U&&>&> is false,
  - is_convertible_v<optional<U>&, T> is false,
  - is_convertible_v<optional<U&&>, T> is false,
  - is_convertible_v<const optional<U>&&, T> is false, and
  - is_convertible_v<const optional<U&&>&, T> is false.

The constructor is explicit if and only if is_convertible_v<const U&, T> is false.

```
template <class U> explicit(optional<U>&& rhs);
```

- 28 Effects: If rhs contains a value, initializes the contained value as if direct-non-list-initializing an object of type T with the expression std::move(*rhs). bool(rhs) is unchanged.

- 29 Postconditions: bool(rhs) == bool(*this).

- 30 Throws: Any exception thrown by the selected constructor of T.

- 31 Remarks: This constructor shall not participate in overload resolution unless
  - is_constructible_v<T, const U&> is true,
  - is_constructible_v<T, optional<U>&&> is false,
  - is_constructible_v<T, optional<U&&>&> is false,
  - is_constructible_v<T, const optional<U>&&> is false,
  - is_constructible_v<T, const optional<U&&>&> is false,
  - is_convertible_v<optional<U>&, T> is false,
  - is_convertible_v<optional<U&&>, T> is false,
  - is_convertible_v<const optional<U>&&, T> is false, and
  - is_convertible_v<const optional<U&&>&, T> is false.

The constructor is explicit if and only if is_convertible_v<U&&, T> is false.

### 23.6.3.2 Destructor [optional.dtor]

```
~optional();
```

- 1 Effects: If is_trivially_destructible_v<T> != true and *this contains a value, calls
