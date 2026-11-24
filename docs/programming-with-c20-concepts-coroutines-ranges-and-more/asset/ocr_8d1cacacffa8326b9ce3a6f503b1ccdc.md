```
// The real constructor is omitted here because it
// doesn't matter

~optional() requires(not std::is_trivially_destructible_v<T>)
{
    if(has_value) { value.as() ->~T(); }
}

~optional() = default;

optional(
    const optional& requires std::is_copy_constructible_v<T>
    = default;

private:
    storage_t<T> value;
    bool has_value{};
};
```

# 1.12.4 Conditional methods

What we have seen so far for the copy operations and the destructor works for all methods, including special members like the default constructor, as long as we have a class template.

# 1.13 Concepts ordering

From time to time, we run into cases where we need to know which function or method the compiler selects, and the compiler needs to have a way of reaching that decision. We already have seen a case in the last listing. In the final solution, only one of the two destructors is constrained, the one which is active for a non-trivially destructible type. The defaulted destructor is unconstrained. So how does the compiler decide which one to pick? The rule is that the lookup in the overload-set for a match starts with the most constrained function and walks its way down to the least