
- [Example: If a C++ program wants to have a by-element addition of two vectors a and b containing double and put the result into a, it can do:
  `transform(a.begin(), a.end(), b.begin(), a.begin(), plus<double>());`
  end example]
- [Example: To negate every element of a:
  `transform(a.begin(), a.end(), a.begin(), negate<double>());`
  end example]

## 23.14.2 Definitions

- 1 The following definitions apply to this Clause:
- 2 A call signature is the name of a return type followed by a parenthesized comma-separated list of zero or more argument types.
- 3 A callable type is a function object type (23.14) or a pointer to member.
- 4 A callable object is an object of a callable type.
- 5 A call wrapper type is a type that holds a callable object and supports a call operation that forwards to that object.
- 6 A call wrapper is an object of a call wrapper type.
- 7 A target object is the callable object held by a call wrapper.

## 23.14.3 Requirements

Define INVOKE(f, t1, t2, ..., tN) as follows:

- (1.1) — (t1, *f)(t2, ..., tN) when f is a pointer to a member function of a class T and is_base_of_v<T, decay_t<decltype(t1)>> is true;
- (1.2) — (t1.get() .*f)(t2, ..., tN) when f is a pointer to a member function of a class T and decay_t<decltype(t1)> is a specialization of reference_wrapper;
- (1.3) — ((*t1).*f)(t2, ..., tN) when f is a pointer to a member function of a class T and t1 does not satisfy the previous two items;
- (1.4) — t1.*f when N == 1 and f is a pointer to data member of a class T and is_base_of_v<T, decay_t<decltype(t1)>> is true;
- (1.5) — t1.get() .*f when N == 1 and f is a pointer to data member of a class T and decay_t<decltype(t1)> is a specialization of reference_wrapper;
- (1.6) — (t1.*f) when N == 1 and f is a pointer to data member of a class T and t1 does not satisfy the previous two items;
- (1.7) — f(t1, t2, ..., tN) in all other cases.

- 2 Define INVOKE<R>(f, t1, t2, ..., tN) as static_cast<void>(INVOKE(f, t1, t2, ..., tN)) if R is cv void, otherwise INVOKE(f, t1, t2, ..., tN) implicitly converted to R.

- 3 Every call wrapper (23.14.2) shall be MoveConstructible. A forwarding call wrapper is a call wrapper that can be called with an arbitrary argument list and delivers the arguments to the wrapped callable object as references. This forwarding step shall ensure that value arguments are delivered as rvalue references and lvalue arguments are delivered as lvalue references. A simple call wrapper is a forwarding call wrapper that is CopyConstructible and CopyAssignable and whose copy constructor, move constructor, and assignment operator do not throw exceptions. [Note: In a typical implementation forwarding call wrappers have an overloaded function call operator of the form

```cpp
template<class ... UnboundArgs>
R operator()(UnboundArgs&&... unbound_args) cv-qual;
```
— end note]

## 23.14.4 Function template invoke [func.invoke]

```cpp
template<class F, class... Args>
invoke_result_t<F, Args...> invoke(F&& f, Args&&... args)
    noexcept(is_nothrow_invocable_v<F, Args...>);
```

- 1 Returns: INVOKE(std::forward<F>(f), std::forward<Args>(args)...) (23.14.3).

## 23.14.4.5 Class template reference_wrapper [refwrap]

```cpp
namespace std {
template<class T> class reference_wrapper {
public:
    // types:
    using type = T;

    // construct/copy/destroy
    reference_wrapper(T&) noexcept;
    reference_wrapper(const reference_wrapper& x) noexcept; // do not bind to temporary objects
    reference_wrapper(const reference_wrapper& x) noexcept;

    // assignment
    reference_wrapper& operator=(const reference_wrapper& x) noexcept;

    // access
    operator T& () const noexcept;
    T& get() const noexcept;

    // invocation
    template<class... ArgTypes>
    invoke_result_t<T&, ArgTypes...> operator()(ArgTypes&&...) const;
};

template<class T>
reference_wrapper(reference_wrapper<T>) -> reference_wrapper<T>;
}
```

- 1 reference_wrapper<T> is a CopyConstructible and CopyAssignable wrapper around a reference to an object or function of type T.

- 2 reference_wrapper<T> shall be a trivially copyable type (6.9).

## 23.14.5.1 reference_wrapper construct/copy/destroy [refwrap.const]

```cpp
reference_wrapper(T& t) noexcept;
```

- 1 Effects: Constructs a reference_wrapper object that stores a reference to t.

```cpp
reference_wrapper(const reference_wrapper& x) noexcept;
```

- 2 Effects: Constructs a reference_wrapper object that stores a reference to x.get().

## 23.14.5.2 reference_wrapper assignment [refwrap.assign]

```cpp
reference_wrapper& operator=(const reference_wrapper& x) noexcept;
```

Postconditions: *this stores a reference to x.get().

## 23.14.5.3 reference_wrapper access

```cpp
operator T& () const noexcept;
```

- 1 Returns: The stored reference.

```cpp
T& get() const noexcept;
```

- 2 Returns: The stored reference.

## 23.14.5.4 reference_wrapper invocation

```cpp
template <class... ArgTypes>
invoke_result_t<T&, ArgTypes...>
operator()(ArgTypes&&... args) const;
```

- 1 Returns: INVOKE(get(), std::forward<ArgTypes>(args)...). (23.14.3)

## 23.14.5.5 reference_wrapper helper functions

```cpp
template <class T> reference_wrapper<T> ref(T& t) noexcept;
```

- 1 Returns: reference_wrapper<T>(t).

```cpp
template <class T> reference_wrapper<T> ref(reference_wrapper<T> t) noexcept;
```

- 2 Returns: ref(t.get()).

```cpp
template <class T> reference_wrapper<const T> cref(const T& t) noexcept;
```

- 3 Returns: reference_wrapper<const T>(t).

```cpp
template <class T> reference_wrapper<const T> cref(reference_wrapper<T> t) noexcept;
```

- 4 Returns: cref(t.get()).

## 23.14.6 Arithmetic operations

- 1 The library provides basic function object classes for all of the arithmetic operators in the language (8.6, 8.7).

## 23.14.6.1 Class template plus

```cpp
template <class T = void> struct plus {
constexpr T operator()(const T& x, const T& y) const;
};
```

```cpp
constexpr T operator()(const T& x, const T& y) const;
```

- 1 Returns: x + y.

```cpp
template <> struct plus<void> {
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) + std::forward<U>(u));
using is_transparent = unspecified;
};
```

```cpp
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) + std::forward<U>(u));
```

- 2 Returns: std::forward<T>(t) + std::forward<U>(u).

## 23.14.6.2 Class template minus

```cpp
template <class T = void> struct minus {
constexpr T operator()(const T& x, const T& y) const;
};
```

```cpp
constexpr T operator()(const T& x, const T& y) const;
```

- 1 Returns: x - y.

```cpp
template <> struct minus<void> {
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) - std::forward<U>(u));
using is_transparent = unspecified;
};
```

```cpp
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) - std::forward<U>(u));
```

- 2 Returns: std::forward<T>(t) - std::forward<U>(u).

## 23.14.6.3 Class template multiplies

```cpp
template <class T = void> struct multiplies {
constexpr T operator()(const T& x, const T& y) const;
};
```

```cpp
constexpr T operator()(const T& x, const T& y) const;
```

- 1 Returns: x * y.

```cpp
template <> struct multiplies<void> {
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) * std::forward<U>(u));
using is_transparent = unspecified;
};
```

```cpp
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) * std::forward<U>(u));
```

- 2 Returns: std::forward<T>(t) * std::forward<U>(u).

## 23.14.6.4 Class template divides

```cpp
template <class T = void> struct divides {
constexpr T operator()(const T& x, const T& y) const;
};
```

```cpp
constexpr T operator()(const T& x, const T& y) const;
```

- 1 Returns: x / y.

```cpp
template <> struct divides<void> {
template <class T, class U> constexpr auto operator()(T&& t, U&& u) const
-> decltype(std::forward<T>(t) / std::forward<U>(u));
using is_transparent = unspecified;
};
```
