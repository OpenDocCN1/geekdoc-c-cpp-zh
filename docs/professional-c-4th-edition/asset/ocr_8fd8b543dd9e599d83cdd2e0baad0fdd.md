It can still be called the same as before:

```
```cpp
auto t1 = make_tuple(167, "Testing", false, 2.3);
tuple_print(t1);
```
```

# Using a Compile-Time Integer Sequence with Folding

C++ supports compile-time integer sequences using `std::integer_sequence`, which is defined in `<utility>`. A common use case with template metaprogramming is to generate a compile-time sequence of indices, that is, an integer sequence of type `size_t`. For this, a helper `std::index_sequence` is available. You can use `std::index_sequence_for` to generate an index sequence of the same length as the length of a given parameter pack.

The tuple printer could be implemented using variadic templates, compile-time index sequences, and C++17 folding expressions as follows:

```
```cpp
template<typename Tuple, size_t... Indices>
void tuple_print_helper(const Tuple& t, index_sequence<Indices...>)
{
    ((cout << get<Indices>(t) << endl), ...);
}

template<typename... Args>
void tuple_print(const tuple<Args...>& t)
{
    tuple_print_helper(t, index_sequence_for<Args...>());
}
```
```

It can be called in the same way as before:

```
```cpp
auto t1 = make_tuple(167, "Testing", false, 2.3);
tuple_print(t1);
```
```

With this call, the unary right fold expression in the `tuple_print_helper()` function template expands to the following:

```
```cpp
((cout << get<0>(t) << endl),
 (cout << get<1>(t) << endl),
 (cout << get<2>(t) << endl),
 (cout << get<3>(t) << endl)));
```
```

# Type Traits

Type traits allow you to make decisions based on types at compile time. For example, you can write a template that requires a type that is derived from a certain type, or a type that is convertible to a certain type, or a type that is integral, and so on. The C++ standard defines several helper classes for this. All type traits-related functionality is defined in the `<type_traits>` header file. Type traits are divided into separate categories. The following list gives a few examples of the available type traits in each category. Consult a Standard Library Reference, see Appendix B, for a complete list.