```
}
    Note that I say export here
export template<class T>
inline decltype(auto) Normalize(const T& arg)
{
    // Handle bools first, we like their string representation.
    if constexpr(std::is_same_v<std::decay_t<T>, bool>) {
        return ConvertToBoolString(arg);  Again, namespace is gone
    } else if constexpr(std::is_integral_v<T>) {
        return std::to_string(arg);
    } else {
        return (arg);
    }
}
```

First, I start declaring that this file is a named module strcat in 1. Next, as in a header file, I import the required headers, <type_traits> and <string>, for this module. Here I use header unit for best performance.

Then in 2, we see ConvertToBoolString again. The implementation is unchanged, except that the function is no longer in a dedicated namespace. Why? Simply because the namespace is no longer necessary. As I stated before, the name of this namespace wasn't helpful. The intention was to mark the elements in this namespace private. With modules and without saying export for a symbol, we get this meaning, which the compiler automatically understands and obeys for free. Not having to come up with a name for a namespace here leaves us this energy for the really important names. In terms of clean code, I think this approach is also better. We manage to reduce this code to its essence.

Moving on to 3, we see Normalize, which like ConvertToBoolString, is unchanged, except that the function declaration starts with export. By that, we tell the compiler, and our fellow developers, that Normalize is a function that this module exports for use in importing modules or files. Everything that is not marked export is unusable outside our module.