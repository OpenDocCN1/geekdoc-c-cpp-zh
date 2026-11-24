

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

由于最后一种情况 s 在参数数量上有所不同，我们需要在那里专门调用 `std::format_to`，如 if 分支所示。然后，在 else 分支中，我们处理空花括号和 p。这两种格式仅在加号的存在与否上有所不同。正是因为加号，p 格式需要 7 个字符而不是 6 个字符。我们通过引用一个保存格式字符串的变量 `fmt` 来保持代码简洁。`fmt` 包含默认格式或带加号的格式。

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

在我看来，这比通过不祥的函数篡改 iostream 要好得多，如果不重置配置，可能会损坏流。

重新添加 L 选项以获取当前系统区域设置来格式化浮点数也是可能的：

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

编写自定义格式化程序仍然很简单，只是这次代码多了一些。由于这种方法是生成不同的格式字符串，并为所有不同的组合简单地调用 `std::format_to`，我们需要覆盖所有这些情况。

现在我们可以使用 L 来调用自定义格式化程序以进行本地相关格式化，或使用 p 在数字前加上加号，而 s 控制格式是否简短。

```cpp
for(const auto& index : GetIndices()) {
    std::cout << std::format("{:Ls}\n", index);
}

for(const auto& index : GetIndices()) {
    std::cout << std::format("{:Lp}\n", index);
}
```

## 5.4 引用格式参数

作为 `std::format` 的下一个元素，假设我们有一些需要格式化的股票。每只股票都有一个名称、当前价格和相对于上次报告的价格差额。所有价格均为欧元。与之前一样，我们希望每行显示一只股票。输出应如下所示：

| Apple | €119.26 | €+23.40 |
| Alphabet | €1777.02 | €-18.21 |
| Facebook | €276.95 | €+5.32 |
| Tesla | €408.50 | €-31.50 |

这些也是我们将使用的数据。我们只需稍微修改之前的版本，最终得到如下结果：

```cpp
for(const auto& share : GetShares()) {
    std::cout << std::format("{:10} {:>8.2f} {:>+8.2f}\n",
                               share.name(),
                               share.price(),
                               share.priceDelta());
}
```

我知道这项任务很简单。然而，过去有一件事经常困扰着我，即欧元符号的重复。幸运的是，`std::format` 也处理了这个问题。你注意到我从未告诉过你格式说明符为什么以冒号开头吗？冒号前面可以是什么？答案是参数索引。我们不再受限于按照格式字符串列出的相同顺序提供参数。我们可以混合使用，更重要的是，可以重复使用它们！看看这如何改变我们之前的实现：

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

我们可以看到，我将索引为 0 的参数（即欧元符号）重复用于价格和价格差额。我还将欧元符号作为第一个参数，并为其他格式说明符添加了匹配的索引。

现在，一旦我们为某个格式说明符使用参数索引，就需要为所有格式说明符提供参数索引。我认为这很合理。我们正在告诉库按非顺序方式执行操作。只对完整顺序负责是公平的。

## 5.5 使用自定义缓冲区

对于 iostream 和 printf，一种选择是将格式化字符串写入现有缓冲区。有一些特殊类型，如 `std::stringstream` 或 `snprintf`，可以完成这些格式化选项的工作。

### 5.5.1 格式化到动态大小缓冲区

使用 `std::format`，有一个 `std::format_to`，它允许我们直接将字符串格式化到动态缓冲区，例如 `std::vector`：

```cpp
std::vector<char> buffer{};
std::format_to(std::back_inserter(buffer),
               "{}, {}",
               "Hello",
               "World");
for(const auto& c : buffer) { std::cout << c; }
std::cout << '\n';
```

使用 `std::vector` 等动态缓冲区的这种方法的缺点是，我们会为每个字符获得一次新分配。由于 `std::vector` 的设计，现有数据必须被复制，旧内存被释放。像这样格式化大字符串时，性能损失会显现出来。但是有 `std::formatted_size` 来解救。该函数返回结果字符串将占用的字符数。当然，在检查期间不需要分配。之前的示例现在变成了：

```cpp
const std::string fmt{"{}, {}"}; // A The format string

// Lookahead the resulting size in bytes
const auto size = std::formatted_size(fmt, "Hello", "World"); // B Preallocate the required memory

std::vector<char> buffer(size); // C Preallocate the required memory
std::format_to(buffer.begin(), fmt, "Hello", "World");
```

我们首先将格式字符串存储到专用变量 `fmt` 中，如 1 所示。然后我们将 `fmt` 与参数一起用于调用 `std::formatted_size`，如 2 所示。结果用于让 `std::vector` 预分配所需的元素，如 3 所示。之后，我们在 `buffer` 中得到了相同的结果，但分配和复制次数少得多。

有一个注意事项；我们只传递 `buffer.begin()`。`std::format` 无法检查缓冲区大小是否被超出。还有一个 `std::format_to_n`，我们将在下一节讨论。

但让我们暂时关注 `std::format_to`。我们可以将格式化字符串写入空缓冲区，或者将字符串追加写入像 `std::vector` 这样的现有动态增长缓冲区。为此，我们使用另一个库设施，`std::back_inserter`：

```cpp
std::vector<char> buffer{'H', 'e', 'l', 'l', 'o', ' ', 'W', 'o', 'r', 'l', 'd'};
std::format_to(std::back_inserter(buffer), " {}", "World");
```

现在的区别是，`std::back_inserter` 在容器上调用 `push_back`，如果需要会在容器中造成一次分配。

### 5.5.2 格式化到固定大小缓冲区

前一个示例有其价值，但如果我们想避免所有内存分配怎么办？在这种情况下，我们可以使用例如 `std::array`，这次与 `std::format_to_n` 一起使用。

