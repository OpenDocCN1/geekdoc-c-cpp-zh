```
template<fixed_string Str> // Takes the fixed string as NTPP
struct FormatString {
    // Store the string for easy access
    static constexpr auto fmt = Str;

    // Use ranges to count all the percent signs.
    static constexpr auto numArgs =
        std::ranges::count(fmt.data(), '%');

    // For usability provide a conversion operator
    operator const auto *() const { return fmt.data(); }
};
```

What do we have in these few lines of code? First, we see again `fixed_string` as NTPP, in 1. The class template `FormatString` then stores an instance of `fixed_string` in the form of a `static constexpr` variable as a static member, as shown in 2. With the reduced specification for format specifiers, all we have to do to get the number of specifiers in a string is to count the percent signs. What better to use than an algorithm from the STL. Does using ranges also sound good to you? Well, then we use them. As we can see in 3, `numArgs` counts the number of percent signs in a string.

We see something that is not important for now, but there for the sake of usability, the conversion operator, as shown in 4. This is a good base. Now, how does the print function look?

# 9.4.1 A first print function

Our print function must be a variadic function template, that is for sure. `print` takes the format string as the first argument, as usual. Just that in our case, this is not of type `const char*` but `FormatString`. That format string is followed by the optional arguments. To make our lives easier, we use the abbreviated function syntax from Concepts and declare the first parameter with auto. We have seen those in §1.9 on page 34. Otherwise, we would have to write code that deduces `FormatString`. Then, inside `print` in the first version, we simply call `printf`. This is how `print` looks: