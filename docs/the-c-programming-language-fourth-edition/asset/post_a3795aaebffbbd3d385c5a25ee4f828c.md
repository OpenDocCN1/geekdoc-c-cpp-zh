
```cpp
using kilo = ratio<1000, 1>;
using mega = ratio<1000000, 1>;
using giga = ratio<1000000000, 1>;
using tera = ratio<1000000000000, 1>;
using peta = ratio<1000000000000000, 1>;
using exa = ratio<1000000000000000000, 1>;
using zetta = ratio<1000000000000000000000, 1>;
// conditionally supported
using yotta = ratio<1000000000000000000000000, 1>;
// conditionally supported
```

For an example of use, see §35.2.1.

## 35.4 Type Functions

In `<type_traits>`, the standard library provides type functions (§28.2) to determine properties of types (type traits; §35.4.1) and to generate new types from existing ones (type generators; §35.4.2).

These type functions are primarily used at compile time to support simple, and not so simple, metaprogramming.

### 35.4.1 Type Traits

In `<type_traits>`, the standard library provides a large set of type functions that allow a programmer to determine properties of a type or a pair of types. Their names are mostly self-explanatory. The primary type predicates test fundamental properties of a type:

### Primary Type Predicates (§iso.20.9.4.1)

- `is_void<X>`: Is X void?
- `is_integral<X>`: Is X an integral type?
- `is_floating_point<X>`: Is X a floating-point type?
- `is_array<X>`: Is X a built-in array?
- `is_pointer<X>`: Is X a pointer?
- `is_lvalue_reference<X>`: Is X an lvalue reference?
- `is_rvalue_reference<X>`: Is X an rvalue reference?
- `is_member_object_pointer<X>`: Is X a pointer to a non-static data member?
- `is_member_function_pointer<X>`: Is X a pointer to a non-static member function?
- `is_enum<X>`: Is X an enum (either plain or class enum)?
- `is_union<X>`: Is X a union?
- `is_class<X>`: Is X a class (including structs, but not enums)?
- `is_function<X>`: Is X a function?

A type trait returns a value that is used as a Boolean. To access that value, use the suffix `::value`.

For example:

```cpp
template<typename T>
void f(T& a)
{
    static_assert(std::is_floating_point<T>::value, "FP type expected");
    // ...
}
```

If you tire of the `::value` notation, define a `constexpr` function (§28.2.2):

```cpp
template<typename T>
constexpr bool Is_floating_point()
{
    return std::is_floating_point<T>::value;
}
```

```cpp
template<typename T>
void f(T& a)
{
    static_assert(Is_floating_point<T>(), "FP type expected");
    // ...
}
```

Ideally, use a library that provides such functions for all standard library type traits.

Some type functions inquire about a combination of fundamental properties:

### Composite Type Predicates (§iso.20.9.4.2)

- `is_reference<X>`: Is X a reference (lvalue or rvalue reference)?
- `is_arithmetic<X>`: Is X an arithmetic type (integral or floating-point; §6.2.1)?
- `is_fundamental<X>`: Is X a fundamental type (§6.2.1)?
- `is_object<X>`: Is X an object type (not a function)?
- `is_scalar<X>`: Is X a scalar type (not a class or a function)?
- `is_compound<X>`: Is X a compound type (`!is_fundamental<X>`)?
- `is_member_pointer<X>`: Is X a pointer to a non-static data or function member?

These composite type predicates simply offer notational convenience. For example, `is_reference<X>` is true if X is either an lvalue reference or an rvalue reference.

Like the primary type predicates, type property predicates provide tests for fundamental aspects of a type:

### Type Property Predicates (§iso.20.9.4.3)

- `is_const<X>`: Is X a const?
- `is_volatile<X>`: Is X a volatile (§41.4)?
- `is_trivial<X>`: Is X a trivial type (§8.2.6)?
- `is_trivially_copyable<X>`: Can X be copied, moved, and destroyed as a simple collection of bits (§8.2.6)?
- `is_standard_layout<X>`: Is X a standard-layout type (§8.2.6)?
- `is_pod<X>`: Is X a POD (§8.2.6)?
- `is_literal_type<X>`: Does X have a `constexpr` constructor (§10.4.3)?
- `is_empty<X>`: Does X have no member that requires space in an object?
- `is_polymorphic<X>`: Does X have a virtual function?
- `is_abstract<X>`: Does X have a pure virtual function?
- `is_signed<X>`: Is X an arithmetic type and signed?
- `is_unsigned<X>`: Is X an arithmetic type and unsigned?
- `is_constructible<X, args>`: Can an X be constructed from args?
- `is_default_constructible<X>`: Can an X be constructed from `{}`?
- `is_copy_constructible<X>`: Can an X be constructed from an `X&`?
- `is_move_constructible<X>`: Can an X be constructed from an `X&&`?
- `is_assignable<X, Y>`: Can a Y be assigned to an X?
- `is_copy_assignable<X>`: Can an `X&` be assigned to an X?
- `is_move_assignable<X>`: Can an `X&&` be assigned to an X?
- `is_destructible<X>`: Can an X be destroyed (i.e., `"X() has not been deleted"`)?

For example:

```cpp
template<typename T>
class Cont {
    T* elem; // store elements in an array pointed to by elem
    int sz;  // sz elements
    // ...
    Cont(const Cont& a) // copy constructor
        : sz(a.sz), elem(new T[a.sz])
    {
        static_assert(Is_copy_constructible<T>(), "Cont::Cont(): no copy");
        if (Is_trivially_copyable<T>())
            memcpy(elem, a.elem, sz * sizeof(T)); // memcpy optimization
        else
            uninitialized_copy(a.begin(), a.end(), elem); // use copy constructors
    }
    // ...
};
```

This optimization may be unnecessary, though, because `uninitialized_copy()` is likely to already have been optimized in this way.

For a class to be empty, it can have no virtual functions, no virtual bases, and no base classes for which `!is_empty<Base>::value`.

The type property predicates don't do access checking depending on where they are used.

Instead, they consistently give the result you would expect for a use outside members and friends.

For example:

```cpp
class X {
public:
    void inside();
private:
    X& operator=(const X&);
    ~X();
};
```

```cpp
void X::inside()
{
    cout << "inside = " << is_copy_assignable<X>::value << '\n';
    cout << "inside ~: " << is_destructible<X>::value << '\n';
}
```

```cpp
void outside()
{
    cout << "outside = " << is_copy_assignable<X>::value << '\n';
    cout << "outside ~: " << is_destructible<X>::value << '\n';
}
```

Both `inside()` and `outside()` will write `00` to report that an X is neither destructible nor copy assignable. Also, if you want to eliminate an operation, use `=delete` (§17.6.4) rather than relying on private.

### Type Property Predicates (continued) (§iso.20.9.4.3)

- `is_trivially_constructible<X, args>`: Can X be constructed from args using only trivial operations?
- `is_trivially_default_constructible<X>`
- `is_trivially_copy_constructible<X>`
- `is_trivially_move_constructible<X>`
- `is_trivially_assignable<X, Y>`
- `is_trivially_copy_assignable<X>`
- `is_trivially_move_assignable<X>`
- `is_trivially_destructible<X>`

For example, consider how we might optimize the destructor for a container type:

```cpp
template<class T>
Cont::~Cont() // destructor for a container Cont
{
    if (!Is_trivially_destructible<T>())
        for (T* p = elem; p != p + sz; ++p)
            p->~T();
}
```

- `is_nothrow_constructible<X, args>`: Can X be constructed from args using only `noexcept` operations?
- `is_nothrow_default_constructible<X>`
- `is_nothrow_copy_constructible<X>`
- `is_nothrow_move_constructible<X>`
- `is_nothrow_assignable<X, Y>`
- `is_nothrow_copy_assignable<X>`
- `is_nothrow_move_assignable<X>`
- `is_nothrow_destructible<X>`
- `has_virtual_destructor<X>`: Does X have a virtual destructor?

Like `sizeof(T)`, a property query returns a numeric value related to a type argument:

### Type Property Queries (§iso.20.9.5)

- `n = alignment_of<X>`
- `n = alignof(X)`
- `n = rank<X>`: If X is an array, n is the number of dimensions; otherwise n == 0.
- `n = extent<X, N>`: If X is an array, n is the number of elements in the Nth dimension; otherwise n == 0.
- `n = extent<X>`
- `n = extent<X, 0>`

For example:

```cpp
template<typename T>
void f(T a)
{
    static_assert(Is_array<T>(), "f(): not an array");
    constexpr int dn {Extent<T, 2>()}; // the number of elements in the 2nd dimension (zero based)
    // ...
}
```

Here, I again used `constexpr` versions of the type functions returning numeric values (§28.2.2).

The type relations are predicated on two types:

### Type Relations (§iso.20.9.6)

- `is_same<X, Y>`: Is X the same type as Y?
- `is_base_of<X, Y>`: Is X a base of Y?
- `is_convertible<X, Y>`: Can an X be implicitly converted to a Y?

For example:

```cpp
template<typename T>
```
