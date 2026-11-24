Because the last case, s, differs in the number of arguments, we need a dedicated call to std::format_to there, which we see in the if-branch. Then, in the else-branch we deal with the empty curly braces and p. These two formats differ only in the presence or absence of the plus sign. The plus sign is why we need 7 instead of 6 characters for the p format. We keep the code short by introducing a variable fmt holding the format string. fmt contains either the default format or the one with the plus sign.

And here is how we can use our custom formatter for StockIndex with std::format:

```
```cpp
for(const auto& index : GetIndices()) {
    std::cout << std::format("{}\n", index);
}

for(const auto& index : GetIndices()) {
    std::cout << std::format("{:s}\n", index);
}

for(const auto& index : GetIndices()) {
    std::cout << std::format("{:p}\n", index);
}
```
```

In my opinion, this is so much better than tampering via ominous functions with the iostream, risking corrupting the stream if we do not reset the configuration.

Re-adding the L option to obtain the current system locale to format the floating-point number is possible as well:

```
```cpp
template<>
struct std::formatter<StockIndex> {
    enum class IndexFormat { Normal, Short, WithPlus };
    IndexFormat indexFormat{IndexFormat::Normal};
    // A new member to track whether the formatting is localized
    bool localized = false;

    constexpr auto parse(format_parse_context& ctx)
    {
```
```