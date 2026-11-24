# 4.3.1 Down with namespace details

As a first example, I want to consider the Normalize function we previously saw in Listing 4.1 on page 132. The code initially came from C++ Insights. Here is the code again for convenience.

```
namespace details {
inline std::string ConvertToBoolString(bool b)
{
    return b ? std::string("true") : std::string("false");
}
} // namespace details

template<class T>
inline decltype(auto) Normalize(const T& arg)
{
    // Handle bool first, we like their string representation.
    if constexpr(std::is_same_v<std::remove_cref_t<T>, bool>) {
        return details::ConvertToBoolString(arg);
    } else if constexpr(std::is_integral_v<T>) {
        return std::to_string(arg);
    } else {
        return (arg);
    }
}
}
```

There are more conversion functions available, and in Normalize, you can see that the function does different things when the type T is bool or something else. Let's focus on the bool case for today.

To convert a bool into a std::string, I have a function called ConvertToBoolString . If you look at the function definition of ConvertToBoolString, or better, where this definition is located, you can spot that I put ConvertToBoolString into a namespace called details. Other people have different names. Sometimes I call that namespace helper. I once saw hands_off. They all aim to carry the same