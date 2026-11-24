```
constexpr bool plain_same_v =  Helper type-trait to strip the type
down
std::is_same_v<std::remove_cvref_t<T>,
    std::remove_cvref_t<U>>;

template<typename T>
constexpr static bool match(const char c)
{
    switch(c) {  Our specifier to type mapping table
    case 'd': return plain_same_v<int, T>;
    case 'c': return plain_same_v<char, T>;
    case 'f': return plain_same_v<double, T>;
    case 's':  Character strings are a bit more difficult
    return (plain_same_v<char,
    std::remove_all_extents_t<T>> and
    (plain_same_v<char,
    std::remove_all_extents_t<T>> and
    std::is_pointer_v<T>);
    default: return false;
    }
}
```

In Listing 9.13 on page 259 there is a function template that takes a type template parameter and a `const char` character as a specifier. The type-trait `plain_same_v`, in 4, is a helper that uses `std::is_same` under the hood but removes all cv-qualifiers from the types because, at this point, we care only for the base type without any other qualification. If the pair, format specifier and type, is a match, the function match returns true, otherwise false. This is where we can add other specifier-type mappings. The way how `std::format` does this check, with class templates, is much more flexible, but I like to keep this example short.

Now that we have that kind of mapping function, we need a way to get the specifier at a given index. This is a search for the percent character in the format string. We once again use the new ranges with `find` to find the needle in the format string. We do that in a loop so many times as the index provided.