```
```cpp
auto it = ctx.begin();

// Helper to search for a character
auto isChar = [&](char c) {
    if((it != ctx.end()) && (*it == c)) {
        ++it;
        return true;
    }
}

return false;
};
```
```

```
```cpp
// Localized formatting
if(isChar('L')) { localized = true; }

if(isChar('s')) {
    indexFormat = IndexFormat::Short;
} else if(isChar('p')) {
    indexFormat = IndexFormat::WithPlus;
}

if(it != ctx.end() && *it != '}') {
    throw format_error("invalid format");
}

return it;
}
```
```

```
```cpp
auto format(const StockIndex& index, format_context& ctx)
(

// Add localized
    const auto locFloat(localized ? "L's" : "s");
    const auto plus
    (IndexFormat::WithPlus == indexFormat) ? "+'s" : "s";
if(IndexFormat::Short == indexFormat) {
```
```

![](bbox=[0.85, 0.1, 0.9, 0.9])