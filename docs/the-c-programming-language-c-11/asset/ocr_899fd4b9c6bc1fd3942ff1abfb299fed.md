Classes with member functions computing some value are the most general and flexible mechanism for computation in template metaprogramming.

**Conditional** is a mechanism for compile-time programming. In particular, this means that the condition must be a constant expression. Note the parentheses around `sizeof(int)>4`; without those, we would have gotten a syntax error because the compiler would have interpreted the `>` as the end of the template argument list. For that reason (and others), I prefer to use `<` (less than) rather than `>` (greater than). Also, I sometimes use parentheses around conditions for readability.

# ## 28.2.4 Traits

The standard library relies heavily on **traits**. A trait is used to associate properties with a type. For example, the properties of an iterator are defined by its **iterator_traits** (§33.1.3):

```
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
```

You can see a trait as a type function with many results or as a bundle of type functions.

The standard library provides **allocator_traits** (§34.4.2), **char_traits** (§36.2.2), **iterator_traits** (§33.1.3), **regex_traits** (§37.5), **pointer_traits** (§34.4.3). In addition, it provides **time_traits** (§35.2.4) and **type_traits** (§35.4.1), which confusingly are simple type functions.

Given iterator_traits for a pointer, we can talk about the **value_type** and the **difference_type** of a pointer even though pointers don't have members:

```
```cpp
template<typename Iterator>
struct search_iter<Iter, Iter, typename iterator_traits<Iter>::value_type val>
{
    typename iterator_traits<Iter>::difference_type m = q - p;
    // ...
};
```
```

This is a most useful and powerful technique, but:

+   * It is verbose.
+   * It often bundles otherwise weakly related type functions.
+   * It exposes implementation details to users.

Also, people sometimes throw in type aliases: "just in case," leading to unnecessary complexity. Consequently, I prefer to use simple type functions.

Consequently, I prefer to use simple type functions.

```
```cpp
template<typename T>
using Value_type = typename std::iterator_traits<T>::value_type;
```
```

```
```cpp
template<typename T>
using Difference_type = typename std::iterator_traits<T>::difference_type;
```
```