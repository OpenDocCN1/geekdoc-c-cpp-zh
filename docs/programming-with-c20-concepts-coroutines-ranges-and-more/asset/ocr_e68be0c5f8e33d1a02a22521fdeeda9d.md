What do we need to build such a function? Something like we've previously seen with FixStringContainer and a function that counts the identifiers. To make this implementation fit into a book, we use some simplifications. We assume printf-like identifiers starting with a percent sign. We further define that there are no escapes for the format string. With these requirements, we can build the following class template FormatString:

```
```cpp
template<fixed_string Str> // A Takes the fixed string as NTTP
struct FormatString {
    // B Store the string for easy access
    static constexpr auto fmt = Str;

    // C Use ranges to count all the percent signs.
    static constexpr auto numArgs =
        std::ranges::count(fmt.data(), '%');

    // D For usability provide a conversion operator
    operator const auto *() const { return fmt.data(); }
};
```
```

What do we have in these few lines of code? First, we see again fixed_string as NTTP, in A. The class template FormatString then stores an instance of fixed_string in the form of a static constexpr variable as static member, as shown in B. With the reduced specification for format specifiers, all we have to do to get the number of specifiers provided in a string is to count the percent signs. What better to use than an algorithm from the STL. Does using ranges also sound good to you? Well, then we use them. As we can see in C, numArgs is used to count the number of percent signs in a string.

We see something that is not important for now, but there for the sake of usability, the conversion operator, as shown in D. This is a good base. Now, how does the print function look?

# 9.4.1 A first print function

Our print function must be a variadic function template, that is for sure. print takes the format string as first argument, as usual. Just that in our case, this is not