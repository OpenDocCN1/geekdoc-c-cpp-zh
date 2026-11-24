# C++20 version, back with an aggregate.

```
template<typename T>
struct ReturnCode {
    T ReturnCode;
    int err;
};

auto Open(std::string_view fileName)
{
    return ReturnCode(open(fileName.data()), errno);
}
```

It looks exactly like the initial version we saw with the deduction guide, except that this time, the compiler provides an implicit deduction guide for us, the same way as it already did for classes.

+   - C++ designated initializers differ slightly from what is available in C.
+   - Designated initializers help us to keep a variable const and reduce code duplication by using existing default member initializers as defaults.
+   - Designated initializers from a braced initialization, which always gives us default or zero initialization for all unnamed members without default member initializers.
+   - C++ requires the designated initializers to be in the order as the members are declared in the aggregate.
+   - Designated initializers do not work with the new parenthesized initialization of aggregates. They always must be using curly braces on the outside.
+   - Designated initializers can be used to emulate named arguments in C++.
+   - C++17's deduction guides can help us omit type for class templates the same way as function templates. With C++20, the compiler generates implicit deduction guides similarly for both classes and aggregates.