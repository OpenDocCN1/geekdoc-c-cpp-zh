
## 23.11.1.2.2 unique_ptr destructor

```
[unique.ptr.single.dtor]
```

```
~unique_ptr();
```

- 1. Requires: The expression get_deleter()(get()) shall be well formed, shall have well-defined behavior, and shall not throw exceptions. [Note: The use of default_delete requires T to be a complete type. — end note]

- 2. Effects: If get() == nullptr there are no effects. Otherwise get_deleter()(get()).

## 23.11.1.2.3 unique_ptr assignment

```
[unique.ptr.single.asgn]
```

```
unique_ptr& operator=(unique_ptr&& u) noexcept;
```

- 1. Requires: If D is not a reference type, D shall satisfy the requirements of MoveAssignable (Table 25) and assignment of the deleter from an rvalue of type D shall not throw an exception. Otherwise, D is a reference type; remove_reference_t<D> shall satisfy the CopyAssignable requirements and assignment of the deleter from an lvalue of type D shall not throw an exception.

- 2. Effects: Transfers ownership from u to *this as if by calling reset(u.release()) followed by get_deleter() = std::forward<D>(u.get_deleter()).

- 3. Returns: *this.

```
template <class U, class E> unique_ptr& operator=(unique_ptr<U, E>&& u) noexcept;
```

- 4. Requires: If E is not a reference type, assignment of the deleter from an rvalue of type E shall be well-formed and shall not throw an exception. Otherwise, E is a reference type and assignment of the deleter from an lvalue of type E shall be well-formed and shall not throw an exception.

- Remarks: This operator shall not participate in overload resolution unless: (5.1) — unique_ptr<U, E>::pointer is implicitly convertible to pointer, and (5.2) — U is not an array type, and (5.3) — is_assignable_v<D&, E&&> is true.

- 6. Effects: Transfers ownership from u to *this as if by calling reset(u.release()) followed by get_deleter() = std::forward<D>(u.get_deleter()).

- 7. Returns: *this.

```
unique_ptr& operator=(nullptr_t) noexcept;
```

- 8. Effects: As if by reset().

- 9. Postconditions: get() == nullptr.

- 10. Returns: *this.

## 23.11.1.2.4 unique_ptr observers

```
[unique.ptr.single.observers]
```

```
add_lvalue_reference_t<T> operator*() const;
```

- 1. Requires: get() != nullptr.

- 2. Returns: *get().

```
pointer operator->() const noexcept;
```

- 3. Requires: get() != nullptr.

- 4. Returns: get().

- 5. [ Note: The use of this function typically requires that T be a complete type. — end note ]

```
pointer get() const noexcept;

Returns: The stored pointer.

deleter_type& get_deleter() noexcept;
const deleter_type& get_deleter() const noexcept;

Returns: A reference to the stored deleter.

explicit operator bool() const noexcept;

Returns: get() != nullptr.
```

## 23.11.1.2.5 unique_ptr modifiers

```
pointer release() noexcept;

Postconditions: get() == nullptr.

Returns: The value get() had at the start of the call to release.

void reset(pointer p = pointer()) noexcept;

Requires: The expression get_deleter()(get()) shall be well formed, shall have well-defined behavior, and shall not throw exceptions.

Effects: Assigns p to the stored pointer, and then if and only if the old value of the stored pointer, old_p, was not equal to nullptr, calls get_deleter()(old_p). [Note: The order of these operations is significant because the call to get_deleter() may destroy *this. — end note]

Postconditions: get() == p. [Note: The postcondition does not hold if the call to get_deleter() destroys *this since this->get() is no longer a valid expression. — end note]

void swap(unique_ptr& u) noexcept;

Requires: get_deleter() shall be swappable (20.5.3.2) and shall not throw an exception under swap.

Effects: Invokes swap on the stored pointers and on the stored deleters of *this and u.
```

## 23.11.1.3 unique_ptr for array objects with a runtime length

```
namespace std {
template <class T, class D> class unique_ptr<T[], D> {
public:
using pointer = see below;
using element_type = T;
using deleter_type = D;

// 23.11.1.3.1, constructors
constexpr unique_ptr() noexcept;
template <class Y> explicit unique_ptr(Y p) noexcept;
template <class Y> unique_ptr(unique_ptr<Y[], U> p, see below d) noexcept;
template <class Y> unique_ptr(unique_ptr<Y[], U> p, see below d) noexcept;
unique_ptr(unique_ptr&& u) noexcept;
template <class U, class E>
unique_ptr(unique_ptr<U[], E>&& u) noexcept;
unique_ptr(nullptr_t) noexcept;

// destructor
~unique_ptr();
```

```
// assignment
unique_ptr& operator=(unique_ptr&& u) noexcept;
template <class U, class E>
unique_ptr& operator=(unique_ptr<U, E>&& u) noexcept;
unique_ptr& operator=(nullptr_t) noexcept;

// 23.11.1.3.3, observers
T& operator[](size_t i) const;
pointer get() const noexcept;
deleter_type& get_deleter() noexcept;
const deleter_type& get_deleter() const noexcept;
explicit operator bool() const noexcept;

// 23.11.1.3.4, modifiers
pointer release() noexcept;
template <class U> void reset(U p) noexcept;
void reset(nullptr_t = nullptr) noexcept;
void swap(unique_ptr& u) noexcept;

// disable copy from lvalue
unique_ptr(const unique_ptr&) = delete;
unique_ptr& operator=(const unique_ptr&) = delete;
};
```

1 A specialization for array types is provided with a slightly altered interface.

- (1.1) — Conversions between different types of unique_ptr<T[], D> that would be disallowed for the corresponding pointer-to-array types, and conversions to or from the non-array forms of unique_ptr, produce an ill-formed program.

- (1.2) — Pointers to types derived from T are rejected by the constructors, and by reset.

- (1.3) — The observers operator* and operator-> are not provided.

- (1.4) — The indexing observer operator[] is provided.

- (1.5) — The default deleter will call delete[].

2 Descriptions are provided below only for members that differ from the primary template.

3 The template argument T shall be a complete type.

## 23.11.1.3.1 unique_ptr constructors

```
template<class U> explicit unique_ptr(U p) noexcept;
```

1 This constructor behaves the same as the constructor in the primary template that takes a single parameter of type pointer except that it additionally shall not participate in overload resolution unless either

- (1.1) — U is the same type as pointer, or

- (1.2) — pointer is the same type as element_type*, U is a pointer type V*, and V(*)[] is convertible to element_type(*)[].

```
template<class U> unique_ptr(U p, see below d) noexcept;
template<class U> unique_ptr(U p, see below d) noexcept;
```

2 These constructors behave the same as the constructors in the primary template that take a parameter of type pointer and a second parameter except that they shall not participate in overload resolution unless either

- (2.1) — U is the same type as pointer,
- (2.2) — U is nullptr_t, or
- (2.3) — pointer is the same type as element_type*, U is a pointer type V*, and V(*)[] is convertible to element_type(*)[].

```
template <class U, class E>
unique_ptr(unique_ptr<U, E>&& u) noexcept;
```

3 This constructor behaves the same as in the primary template, except that it shall not participate in overload resolution unless all of the following conditions hold, where UP is unique_ptr<U, E>:
- (3.1) — U is an array type, and
- (3.2) — pointer is the same type as element_type*, and
- (3.3) — UP::pointer is the same type as UP::element_type*, and
- (3.4) — UP::element_type(*)[] is convertible to element_type(*)[], and
- (3.5) — either D is a reference type and E is the same type as D, or D is not a reference type and E is implicitly convertible to D.
[Note: This replaces the overload-resolution specification of the primary template — end note]

## 23.11.1.3.2 unique_ptr assignment [unique.ptr.runtime.asgn]

```
template <class U, class E>
unique_ptr& operator=(unique_ptr<U, E>&& u) noexcept;
```

1 This operator behaves the same as in the primary template, except that it shall not participate in overload resolution unless all of the following conditions hold, where UP is unique_ptr<U, E>:
- (1.1) — U is an array type, and
- (1.2) — pointer is the same type as element_type*, and
- (1.3) — UP::pointer is the same type as UP::element_type*, and
- (1.4) — UP::element_type(*)[] is convertible to element_type(*)[], and
- (1.5) — is_assignable_v<D&, E&&> is true.
[Note: This replaces the overload-resolution specification of the primary template — end note]

## 23.11.1.3.3 unique_ptr observers [unique.ptr.runtime.observers]

```
T& operator[](size_t i) const;
```

1 Requires: i < the number of elements in the array to which the stored pointer points.
2 Returns: get()[i].

## 23.11.1.3.4 unique_ptr modifiers [unique.ptr.runtime.modifiers]

```
void reset(nullptr_t p = nullptr) noexcept;
```

1 Effects: Equivalent to reset(pointer()).

```
template <class U> void reset(U p) noexcept;
```

2 This function behaves the same as the reset member of the primary template, except that it shall not participate in overload resolution unless either
- (2.1) — U is the same type as pointer, or
