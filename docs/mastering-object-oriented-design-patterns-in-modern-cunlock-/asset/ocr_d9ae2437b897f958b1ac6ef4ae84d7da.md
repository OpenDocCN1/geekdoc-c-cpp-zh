Beyond direct template parameter constraints, concepts can also be used in the form of requires clauses. A requires clause is appended to a template declaration to add further constraints. For instance, one might wish to define a function that operates on containers supporting iteration. The following example demonstrates this approach:

```
#include <iterator>
#include <type_traits>

template<typename T>
concept Iterable = requires(T a) {
    { std::begin(a) } -> std::input_iterator;
    { std::end(a) } -> std::sentinel_for<decltype(std::begin(a))>;
};
```

```
template<Iterable Container>
auto sum_elements(const Container& container) {
    using ValueType = std::decay_t<decltype(*std::begin(container))>;
    ValueType sum{};
    for (const auto& elem : container)
        sum += elem;
    return sum;
}
```

In this case, the Iterable concept is defined using a requires expression that checks for the presence of std::begin and std::end with proper iterator and sentinel properties. The function sum_elements then uses the Iterable constraint to ensure that only appropriate container types can be passed.

The syntax of requires expressions itself supports multiple kinds of requirements: simple requirements, type requirements, compound requirements, and nested requirements. A simple requirement verifies that an expression is valid without imposing additional type constraints. Type requirements allow checking for the existence of nested types. Compound requirements not only require the validity of an expression but also its type and value properties; for example, a compound requirement can enforce that an expression is convertible to a desired type:

```
template<typename T>
concept Addable = requires(T a, T b) {
    { a + b } -> std::convertible_to<T>;
};
```