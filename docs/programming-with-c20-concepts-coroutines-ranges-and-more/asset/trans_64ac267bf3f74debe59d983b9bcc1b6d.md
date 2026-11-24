

```cpp
std::array<char, 10> buffer;
std::format_to_n(buffer.data(),
    buffer.size() - 1,
    "{}",
    "Hello",
    "World");
std::cout << buffer.data() << '\n';
```

使用 `std::format_to_n` 的方法不仅能让我们获得在边界内的安全格式化，还能确保没有内存分配。`std::format_to_n` 也是将字符串格式化到预分配的 `std::vector` 中的安全方式，只需传递 `begin()` 作为迭代器。

在 C++20 中，`std::formatted_size` 不是 `constexpr`。例如，如果 `std::format_size` 在 C++23 中变成 `constexpr`，那么我们也可以在编译时确定用作缓冲区的 `std::array` 的大小。当然，前提是所有参数在编译时也都可用。

## 5.6 编写我们自己的日志函数

假设对于我们的金融系统，我们需要记录一些系统状态以供调试。我们首先创建每个日志记录器都需要的东西，即日志级别。我们使用类枚举来定义它们。得益于 `std::format` 的能力，我们可以提供自己的格式化程序，以一种一致且简便的方式格式化枚举 `LogLevel`。

```cpp
enum LogLevel { Info, Warning, Error };
template<>
struct std::formatter<LogLevel> : std::formatter<const char*> {
    inline static const char* LEVEL_NAMES[] = {"Info",
    "Warning",
    "Error"};

    auto format(LogLevel c, std::format_context& ctx)
    {
        return std::formatter<const char*>::format(LEVEL_NAMES[c],
                                             ctx);
    };
};
```

这次我们的 `std::formatter` 比之前的示例更简单。原因是我们可以从 `std::formatter<const char*>` 派生。这个预定义的格式化程序已经带有 parse 方法，只要我们不需要自定义格式说明符，就可以使用现有的内容。

我们的日志函数应该命名为 `Log`，第一个参数传递日志级别，接着是格式字符串和格式参数。第一个版本可以如下代码所示。

```cpp
void log(LogLevel level,
         std::string_view fmt,
         const auto&... args)
{
    std::clog << std::format("{}: ", level)
              << std::format(fmt, args...) << '\n';
}
```

这是一个可工作的版本，易于创建，并且得益于 `std::formatter`，枚举也会作为字符串打印。然而，仍有优化空间。`Log` 当前的编写方式可能会导致更大的二进制文件。对于 `args` 的每种组合，编译器都会创建一个新的 `Log` 函数及其 `std::format` 对应项。这使得编译器更难进行内联。好消息是 `std::format` 提供了工具，通过 `std::make_format_args` 帮助我们摆脱这种困境。

### 5.6.1 转发参数包时优先使用 make_format_args

每当我们有一个要转发给 `std::format` 的参数包时，可以做两件事来改善二进制文件大小。首先，我们使用 `std::make_format_args` 创建一个类型擦除包装器。其次，将 `std::make_format_args` 的结果传递给 `std::vformat` 或其替代方案之一（例如 `std::vformat_to`）。`std::vformat` 版本期望在格式字符串之后有一个 `std::format_args` 作为参数。这是我们使用 `std::make_format_args` 创建的参数的类型擦除版本。因此，`std::vformat` 不是可变模板，也不依赖于参数组合。代码如下：

```cpp
void vlog(LogLevel level,
    std::string_view fmt,
    std::format_args& args)
{
    std::clog << std::format("{}: ", level)
        << std::vformat(fmt, args) << '\n';
}

constexpr void
log(LogLevel level, std::string_view fmt, const auto&... args)
{
    vlog(level, fmt, std::make_format_args(args...));
}
```

有了这个补充，我们帮助编译器为我们获得最佳的二进制文件大小。现在，使用我们的 Log 函数与使用 std::format 类似：

```cpp
void Use()
{
    const std::string share("Amazon");
    const double price(3'117.02);

    log(LogLevel::Info,
        "Share price {} very high: {}",
        share,
        price);

    errno = 4;
    log(LogLevel::Error, "Unknown stock, errno: {}", errno);
}
```

还有一件事可以考虑优化，即格式字符串。

### 5.6.2 在编译时创建格式说明符

在这种情况下，问题是我们是否真的需要格式说明符？我们到处都要输入空花括号，只是为了让 std::format 为该类型应用默认格式化程序。那一个可以这样使用的日志函数怎么样：

```cpp
void Use()
{
    const std::string share("Amazon");
    const double price{3'117.02};

    log(LogLevel::Info, "Share price", share, "very high.", price);
    errno = 4;
    log(LogLevel::Error, "Unknown stock, errno.", errno);
}
```

我们只需按希望写入的顺序传递参数，并省略花括号。要创建这个 Log 函数需要什么，可行吗？答案是肯定的。可行。但是，std::format 需要两个花括号；无法避免。这就留给我们创建所需数量花括号的任务。我们知道需要的花括号数量。它们等于 sizeof...(Args)，即参数包中的元素数量。另一个好消息是，这个值在编译时已知。因此，我们可以编写一个 constexpr 函数，在编译时为我们生成格式字符串。让我们将花括号生成函数命名为 makeBraces。实现如下：

```cpp
template<size_t Args>
constexpr auto makeBraces()
{
    // Define a string with empty braces and a space
    constexpr std::array<char, 4> c{'{', '}'};
    // Calculate the size of c without the string-terminator
    constexpr auto brace_size = c.size() - 1;
    // Reserve 2 characters for newline and string-terminator
    constexpr auto offset{2u};

    std::array<char, Args * brace_size + offset> braces{};

    constexpr auto bracesLength = (braces.size() - offset);

    auto i{0u};
    std::for_each_n(
        braces.begin(), bracesLength, [&](auto& element) {
            element = c[i % brace_size];
            ++i;
        });

    braces[bracesLength] = '\n'; // Add the newline

    return braces;
}
```

请注意，makeBraces 接受一个单一的 NTTP Args，表示参数总数。这样，makeBraces 就独立于参数组合。这为我们节省了编译时间。参数计数可以在调用点轻松通过 sizeof...(Args) 获取。太棒了！

Log 的实现需要稍作更改。我们需要调用 makeBraces：

```cpp
void vlog(LogLevel level,
          std::string_view fmt,
          std::format_args& args)
{
    std::clog << std::format("{}: ", level)
              << std::vformat(fmt, args);
}

constexpr void log(LogLevel level, const auto&... args)
{
    // Make the format string
    constexpr auto braces = makeBraces<sizeof...(args)>();

    vlog(level,
        std::string_view(braces.data()),
        std::make_format_args(args...));
}
```

这使我们可以依赖类型的默认格式化程序。对于日志函数，尤其是调试日志，这是一件好事。变量可以快速记录，而无需承担生成格式字符串的负担。然而，可能有些情况下特殊格式更好。你目前对 std::format 的看法如何？我们还能做更多吗？

### 5.6.3 格式化时间

到目前为止我们做得很好，但没有时间戳的日志消息会是什么样子呢？根据你目前看到的内容，使用 std::format 添加时间戳有多难？答案是，小菜一碟。下面是添加时间戳的代码。

```cpp
void vlog(std::string_view fmt, std::format_args&& args)
{
    const std::time_t t = GetTime();
    std::clog << std::format("[{:%Y-%m-%d %H:%M:%S}] ",
                            *std::localtime(&t))
        << std::vformat(fmt, args);
}
```

是的，我们可以使用 chrono 类型并向这些类型提供格式说明符，以便使用 std::format 格式化输出。

```
$ ./a.out
[2020-11-18-19:09:07] Info Share price Amazon very high: 3117.02
[2020-11-18-19:09:07] Error Unknown stock, errno 4
```

