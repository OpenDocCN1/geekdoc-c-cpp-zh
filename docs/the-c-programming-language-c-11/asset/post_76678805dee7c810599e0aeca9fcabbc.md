
```cpp
template<typename T>
void copy(T* p, const T* q, int n)
{
    if (std::is_pod<T>::value)
        memcpy(p, q, n);        // use optimized memory copy
    else
        for (int i = 0; i != n; ++i)
            p[i] = q[i];      // copy individual values
}
```

Here, we try to optimize the copy by using the (supposedly optimal) standard-library function `memcpy()` when we can treat the objects as “plain old data” (POD; §8.2.6). If not, we copy the objects one by one (potentially using their copy constructor). We determine whether the template argument type is a POD by the standard-library type predicate `is_pod`. The result is presented by the member `value`. This standard-library convention is similar to the way type functions present their result as a member type.

The `std::is_pod` predicate is one of the many provided by the standard library (§35.4.1). Since the rules for being a POD are tricky, `is_pod` is most likely a compiler intrinsic rather than implemented in the library as C++ code.

Like the `:type` convention, the value `:value` causes verbosity and is a departure from conventional notation that lets implementation details shine through: a function returning a `bool` should be called using `()`:

```cpp
template<typename T>
void copy(T* p, const T* q, int n)
{
    if (is_pod<T>())
        ...
}
```

Fortunately, the standard supports that for all standard-library type predicates. Unfortunately, for language-technical reasons, this resolution is not available in the context of a template argument. For example:

```cpp
template<typename T>
void do_something()
{
    Conditional<is_pod<T>(), On_heap<T>, Scoped<Y>> x; // error: is_pod<T>() is a type
    ...
}
```

In particular, `is_pod<T>` is interpreted as the type of a function taking no argument and returning an `is_pod<T>` (§iso.14.3[2]).

My solution is to add functions to provide the conventional notation in all contexts:

```cpp
template<typename T>
constexpr bool is_pod()
{
    return std::is_pod<T>::value;
}
```

I capitalize the names of these type functions to avoid confusion with the standard-library versions. In addition, I keep them in a separate namespace (Estd).

We can define our own type predicates. For example:

```cpp
template<typename T>
constexpr bool is_big()
{
    return 100 < sizeof(T);
}
```

We could use this (rather crude) notion of “big” like this:

```cpp
template<typename T>
using Obj_holder = Conditional<is_big<T>(), Scoped<T>, On_heap<T>>;
```

It is rarely necessary to define predicates that directly reflect basic properties of types because the standard library provides many of those. Examples are is_integral, is_pointer, is_empty, is_polymorphic, and is_move_assignable (§35.4.1). When we have to define such predicates, we have rather powerful techniques available. For example, we can define a type function to determine whether a class has a member of a given name and of an appropriate type (§28.4.4).

Naturally, type predicates with more than one argument can also be useful. In particular, this is how we represent relations between two types, such as is_same, is_base_of, and is_convertible. These are also from the standard library.

I use constexpr is_ functions to support the usual () calling syntax for all of these is_ functions.

### 28.2.3 Selecting a Function

A function object is an object of some type, so the techniques for selecting types and values can be used to select a function. For example:

```cpp
struct X { // if write X
    void operator()(int x) { cout << "X" << x << " "; }
    // ...
};
```

```cpp
struct Y { // if write Y
    void operator()(int y) { cout << "Y" << y << " "; }
    // ...
};
```

```cpp
void f()
{
    Conditional<(sizeof(int) > 4), X, Y>{}(7); // make an X or a Y and call it
    using Z = Conditional<is_polymorphic<X>(), X, Y>;
    Z zz; // make an X or a Y
    zz(7); // call an X or a Y
}
```

As shown, a selected function object type can be used immediately or “remembered” for later use.

Classes with member functions computing some value are the most general and flexible mechanism for computation in template metaprogramming.

**Conditional** is a mechanism for compile-time programming. In particular, this means that the condition must be a constant expression. Note the parentheses around `sizeof(int) > 4`; without those, we would have gotten a syntax error because the compiler would have interpreted the `>` as the end of the template argument list. For that reason (and others), I prefer to use `<` (less than) rather than `>` (greater than). Also, I sometimes use parentheses around conditions for readability.

### 28.2.4 Traits

The standard library relies heavily on **traits**. A trait is used to associate properties with a type. For example, the properties of an iterator are defined by its **iterator_traits** (§33.1.3):

```cpp
template<typename Iterator>
struct iterator_traits {
    using difference_type = typename Iterator::difference_type;
    using value_type = typename Iterator::value_type;
    using pointer = typename Iterator::pointer;
    using reference = typename Iterator::reference;
    using iterator_category = typename Iterator::iterator_category;
};
```

You can see a trait as a type function with many results or as a bundle of type functions.

The standard library provides **allocator_traits** (§34.4.2), **char_traits** (§36.2.2), **iterator_traits** (§33.1.3), **regex_traits** (§37.5), **pointer_traits** (§34.4.3). In addition, it provides **time_traits** (§35.2.4) and **type_traits** (§35.4.1), which confusingly are simple type functions.

Given iterator_traits for a pointer, we can talk about the **value_type** and the **difference_type** of a pointer even though pointers don't have members:

```cpp
template<typename Iter>
struct search_iter<Iter, Iter, typename iterator_traits<Iter>::value_type>
{
    typename iterator_traits<Iter>::difference_type m = q - p;
    // ...
};
```

This is a most useful and powerful technique, but:

- It is verbose.
- It often bundles otherwise weakly related type functions.
- It exposes implementation details to users.

Also, people sometimes throw in type aliases: "just in case," leading to unnecessary complexity. Consequently, I prefer to use simple type functions.

```cpp
template<typename T>
using Value_type = typename std::iterator_traits<T>::value_type;
```

```cpp
template<typename T>
using Difference_type = typename std::iterator_traits<T>::difference_type;
```

```cpp
template<typename T>
using iterator_category = typename std::iterator_traits<T>::iterator_category;
```

The example cleans up nicely:

```cpp
template<typename Iter>
iter_search(Iter p, Iter q, Value_type<Iter> val)
{
    Difference_type<Iter> m = q - p;
    ...
}
```

I suspect that traits are currently overused. Consider how to write the previous example without any mention of traits or other type functions:

```cpp
template<typename Iter, typename Val>
iter_search(Iter p, Iter q, Val val)
{
    auto x = *p; // if we don't need to name 'p's type
    auto m = q - p; // if we don't need to name q-p's type
    using value_type = decltype(*p); // if we want to name 'p's type
    using difference_type = decltype(q - p); // if we want to name q-p's type
    ...
}
```

Of course, decltype() is a type function, so all I did was to eliminate user-defined and standard-library type functions. Also, auto and decltype are new in C++11, so older code could not have been written this way.

We need a trait (or equivalent, such as decltype()) to associate a type with another type, such as a value_type with a T*. For that, a trait (or an equivalent) is indispensable for non-intrusively adding type names needed for generic programming or metaprogramming. When a trait is used simply to provide a name for something that already has a perfectly good name, such as pointer for value_type and reference for value_type&, the utility is less clear and the potential for confusion greater. Don't blindly define traits for everything “just in case.”

## 28.3 Control Structures

To do general computation at compile time, we need selection and recursion.

### 28.3.1 Selection

In addition to what is trivially done using ordinary constant expressions (§10.4), I use:

- Conditional: a way of choosing between two types (an alias for std::conditional)
- Select: a way of choosing among several types (defined in §28.3.1.3)

These type functions return types. If you want to choose among values, ? is sufficient; Conditional
