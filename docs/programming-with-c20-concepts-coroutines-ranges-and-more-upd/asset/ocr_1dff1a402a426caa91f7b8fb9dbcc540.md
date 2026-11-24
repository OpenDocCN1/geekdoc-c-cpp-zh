run-time with the compile-time code that leverages the throw triggered in case of a formatting error, which yields a compile-time error.

This is an example of how various independent-looking features come together. The power of constexpr helps us to force the constructor into a compile-time execution. Then, the dynamic allocations during compile-time allow a `constexpr std::string`. Such a compile-time `std::string` will enable us to share the formatter code in compile-time. Absolutely no need for a dedicated check function.

One caveat I wish to point out lies in 6. The whole thing only works with default constructible types. A close look reveals that in 6 I'm using Args to create all necessary parameters via braced initialization.

# 12.5.3 is_constant_evaluated doesn't make it compile-time

Coming from the last section, we learned to use `std::is_constant_evaluated` only in a regular if. This brings another caveat. We cannot call a constexpr function in the `std::is_constant_evaluated` path. Consider the example in Listing 12.21.

```
```cpp
constexpr int CompileTime(int i)
{
    return i;
}

constexpr int Dual(int i)
{
    if(std::is_constant_evaluated()) {
        return CompileTime(i) + 1;
    } else {
        return 42;
    }
}
```
```

We have a constexpr function Dual. Inside of this function, a `std::is_constant_evaluated()` is used to determine the mode. The desire is to call CompileTime() during compile-time. This is a constexpr function and, therefore, must be executed at compile-time. At first glance, the code looks reasonable, but if you feed this to your compiler, it will reject the code. The thing is how the machinery