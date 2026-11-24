
```cpp
} else if((it == end) && (*it == 'p')) {
    indexFormat = IndexFormat::WithPlus;
    ++it;
}
// Check if reached the end of the range
if(it == end && *it == '}') {
    throw format_error("invalid format");
}
// Return an iterator past the end of the parsed range
return it;
}

auto format(const StockIndex& index, format_context& ctx)
{
    if(IndexFormat::Short == indexFormat) {
        return std::format_to(ctx.out(),
            "{:10} {:>8.2f}",
            index.name(),
            index.points());
    } else {
        const std::string fmt =
            (IndexFormat::WithPlus == indexFormat)
            ? "{:10} {:>8.2f} {:+7.2f} {:+.2f}%"
            : "{:10} {:>8.2f} {:>6.2f} {:.2f}%";

        return std::format_to(ctx.out(),
            fmt,
            index.name(),
            index.points(),
            index.pointsDiff(),
            index.pointsPercent());
    }
}
};
```

Because the last case, s, differs in the number of arguments, we need a dedicated call to std::format_to there, which we see in the if-branch. Then, in the else-branch we deal with the empty curly braces and p. These two formats differ only in the presence or absence of the plus sign. The plus sign is why we need 7 instead of 6 characters for the p format. We keep the code short by introducing a variable fmt holding the format string. fmt contains either the default format or the one with the plus sign.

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

In my opinion, this is so much better than tampering via ominous functions with the iostream, risking corrupting the stream if we do not reset the configuration.

Re-adding the L option to obtain the current system locale to format the floating-point number is possible as well:

```cpp
template<>
struct std::formatter<StockIndex> {
    enum class IndexFormat { Normal, Short, WithPlus };
    IndexFormat indexFormat{IndexFormat::Normal};
    // A new member to track whether the formatting is localized
    bool localized = false;

    constexpr auto parse(format_parse_context& ctx)
    {
        auto it = ctx.begin();

        // Helper to search for a character
        auto isChar = [&](char c) {
            if((it != ctx.end()) && (*it == c)) {
                ++it;
                return true;
            }
            return false;
        };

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
}

auto format(const StockIndex& index, format_context& ctx)
// Add localized
const auto locFloat = localized ? "L" : "";
const auto plus = (IndexFormat::WithPlus == indexFormat) ? "+" : "";

if(IndexFormat::Short == indexFormat) {
    const auto fmt =
        std::format("{:10} {:>{8}.2{f}}", locFloat);
    return std::format_to(
        ctx.out(), fmt, index.name(), index.points());
} else {
    const auto fmt =
        std::format("{:10} {:>{8}.0{f}} {:>{1}7.2{0}f} "
                    "{:({1}.2{0}f)}%",
                    locFloat,
                    plus);
    return std::format_to(ctx.out(),
        fmt,
        index.name(),
        index.points(),
        index.pointsDiff(),
        index.pointsPercent());
}
};
```

Writing the custom formatter is still straightforward, just this time a bit more code. As the approach is to generate different format strings and simply call std::format_to for all the different combinations, we need to cover all that.

We can now invoke our custom formatter with L for local dependent formatting, or p to have a plus sign before the number, and s controls if the format is short.

```cpp
for(const auto& index : GetIndices()) {
    std::cout << std::format("{:Ls}\n", index);
}

for(const auto& index : GetIndices()) {
    std::cout << std::format("{:Lp}\n", index);
}
```

## 5.4 Referring to a format argument

For the next element of `std::format`, suppose we have a couple of shares we need to format. Each share has a name, a current price, and a price delta to the last report. All prices are in EURO. As before, we like to have a share per line. The output then should look like the following:

| Apple | €119.26 | €+23.40 |
| Alphabet | €1777.02 | €-18.21 |
| Facebook | €276.95 | €+5.32 |
| Tesla | €408.50 | €-31.50 |

These are also the data we will use. We only need to alter our previous version slightly and end up with this:

```cpp
for(const auto& share : GetShares()) {
    std::cout << std::format("{:10} {:>8.2f} {:>+8.2f}\n",
                               share.name(),
                               share.price(),
                               share.priceDelta());
}
```

I know that the task is trivial. However, one thing often bothered me in the past, the duplication of the EURO sign. Luckily `std::format` takes care of this as well. Did you notice that I never told you why the format specifier starts with a colon? What can be before the colon? An argument index is the answer. We are no longer bound to provide the arguments in the same order as the format string lists them. We can mix and, more importantly, reuse them! Have a look at how that changes our former implementation:

```cpp
for(const auto& share : GetShares()) {
    std::cout << std::format(
        "{0}{1:10} {0}{2:>8.2f} {0}{3:>+8.2f}\n",
        "€",
        share.name(),
        share.price(),
        share.priceDelta());
}
```

We can see that I reused the argument as index 0, the EURO sign, for the price as well as the price delta. I also made the EURO sign the first argument and added the matching indices to the other format specifiers.

Now, as soon as we start using an argument index for only one of the format specifiers, we need to provide argument indices for all the format specifiers. It makes sense, I think. We’re telling the library to do something out of order. It is only fair to be responsible for the full order.

## 5.5 Using a custom buffer

With both iostream and printf, one option was to write a formatted string into an existing buffer. There were special types like std::stringstream or snprintf, which do the job for these formatting options.

### 5.5.1 Formatting into a dynamically sized buffer

With std::format, there is a std::format_to which allows us to format a string directly into a dynamic buffer, for example, a std::vector:

```cpp
std::vector<char> buffer{};
std::format_to(std::back_inserter(buffer),
               "{}, {}",
               "Hello",
               "World");
for(const auto& c : buffer) { std::cout << c; }
std::cout << '\n';
```

The bad part about this way with a dynamic buffer like std::vector is that we get a new allocation for each character. Due to the design of std::vector, the existing data has to be copied over, and the former memory is freed. When formatting a large string like this, the performance penalty will come to the surface. But there is

std::formatted_size to rescue. This function returns the number of characters the resulting string will take. Of course, without requiring allocations during the inspection. The former example now becomes this:

```cpp
const std::string fmt{"{}, {}"}; // A The format string

// Lookahead the resulting size in bytes
const auto size = std::formatted_size(fmt, "Hello", "World"); // B Preallocate the required memory

std::vector<char> buffer(size); // C Preallocate the required memory
std::format_to(buffer.begin(), fmt, "Hello", "World");
```

We first store the format string into a dedicated variable, fmt, as shown in 1. Then we use fmt together with the arguments to invoke std::formatted_size, as shown in 2. The result is then used to make the std::vector pre-allocate the required elements, shown in 3. After that, we have the same result in buffer, but with way fewer allocations and copies.

There is one caveat; we pass only buffer.begin(). std::format has no way of checking whether the size of the buffer is exceeded. There is also a std::format_to_n, which we will discuss next.

But let's stay with std::format_to for a moment. We can either write the formatted string into an empty buffer or append a string writing to an existing dynamically increasing buffer like a std::vector. For that, we use another library facility, std::back_inserter:

```cpp
std::vector<char> buffer{'H', 'e', 'l', 'l', 'o', ' ', 'W', 'o', 'r', 'l', 'd'};
std::format_to(std::back_inserter(buffer), " {}", "World");
```

The difference now is that std::back_inserter calls push_back on the container, causing an allocation in the container if needed.

### 5.5.2 Formatting into a fixed sized buffer

The former example has its value, but what if we want to avoid all memory allocations? In that case, we can use, for example, a std::array, this time together with std::format_to_n.
