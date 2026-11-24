
But let's stay with std::format_to for a moment. We can either write the formatted string into an empty buffer or append a string writing to an existing dynamically increasing buffer like a std::vector. For that, we use another library facility, std::back_inserter:

```cpp
std::vector<char> buffer{'H', 'e', 'l', 'l', 'o', ',', ' ', '!'};
std::format_to(std::back_inserter(buffer), "{}", "World");
```

The difference now is that std::back_inserter calls push_back on the container, causing an allocation in the container if needed.

### 5.5.2 Formatting into a fixed sized buffer

The former example is valuable, but what if we want to avoid all memory allocations? In that case, we can use, for example, a std::array, this time together with std::format_to_n.

```cpp
std::array<char, 10> buffer{};
std::format_to_n(buffer.data(),
                 buffer.size() - 1,
                 "{}", {},
                 "Hello",
                 "World");
std::cout << buffer.data() << '\n';
```

The approach using std::format_to_n not only gives us safe formatting that stays in bounds but also ensures that there are no memory allocations. std::format_to_n is also a safe way to format a string into a pre-allocated std::vector, passing only begin() as an iterator.

In C++20, std::formatted_size isn't constexpr. Should, for example, std::formatted_size become constexpr in C++23, we could then also determine the size of the std::array we used as buffer at compile-time. Of course, only if all arguments are available at compile-time as well.

## 5.6 Writing our own logging function

Suppose we need to log some conditions of our financial system for debugging purposes. We first create what every logger needs, log levels. We use a class enum for them. Thanks to the abilities of std::format, we can provide our own formatter with a consistent and easy way of formatting the enum LogLevel.

```cpp
enum class LogLevel { Info, Warning, Error };

// Part of C++23's STL
template<typename T>
constexpr std::underlying_type_t<T> to_underlying(T value)
{
    return static_cast<std::underlying_type_t<T>>(value);
}

template<>
struct std::formatter<LogLevel> : public std::formatter<std::string_view>
{
    inline static std::array<std::string_view, 3> levelNames{ "Info"sv,
        "Warning"sv,
        "Error"sv };

    auto format(LogLevel c, auto& ctx) const
    {
        return std::formatter<std::string_view>::format(
            levelNames.at(to_underlying(c)), ctx);
    }
};
```

This time, our std::formatter is simpler than in the previous examples. The reason is that we can derive from std::formatter<const char*>. This pre-defined formatter already brings the parse method. As long as we don't need custom format specifiers, we can go with what is already there.

Our log function should be called Log, and as the first parameter, we pass the log level, followed by the format string and the format arguments. A first version can look like the code below.

```cpp
void log(LogLevel    level,
         std::string_view fmt,
         const auto&... args)
{
    std::clog << std::format("{}: "sv, level)
             << std::vformat(fmt, std::make_format_args(args...))
             << '\n';
}
```

This is a working version, easy to create, and thanks to `std::formatter`, the enum is also printed as a string. Yet, there is potential for optimizations. The way Log is currently written will likely result in a larger binary. For every combination of args, a new Log function is created by the compiler, and a `std::format` counterpart. That makes inline harder for the compiler. The good news is that `std::format` brings the tools to help us out of that misery with `std::make_format_args`.

### 5.6.1 Prefer make_format_args when forwarding an argument pack

Whenever we have an argument pack forwarded to `std::format`, we can do two things to improve our binary size. First, we use `std::make_format_args` to create a type-erased wrapper. Second, we pass the result of `std::make_format_args` to `std::vformat` or one of its alternatives (e.g. `std::vformat_to`). The `std::vformat` versions expect a single `std::format_args` as a parameter after the format string. This is the type-erased version of the arguments we created with `std::make_format_args`. Thereby `std::vformat` is no variadic template and does not depend on the argument combination. Here it is:

```cpp
void log(LogLevel    level,
         std::string_view fmt,
         std::format_args& args)
{
    std::clog << std::format("{}: "sv, level)
             << std::vformat(fmt, args) << '\n';
}

constexpr void
log(LogLevel level, std::string_view fmt, const auto&... args)
{
    vlog(level, fmt, std::make_format_args(args...));
}
```

With that addition, we help the compiler get the best binary size for us.

Now, using our Log function is similar to using std::format:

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

There is one more thing we can think about optimizing, the format string.

### 5.6.2 Create the format specifier at compile-time

In this case, the question is whether we need the format specifiers? We have to type empty curly braces all over just to get std::format to apply the default formatter for that type. How about a log function that can be used like this:

```cpp
void Use()
{
    const std::string share("Amazon");
    const double price(3'117.02);

    log(
        LogLevel::Info, "Share price", share, "very high.", price);

    errno = 4;
    log(LogLevel::Error, "Unknown stock, errno: ", errno);
}
```

We just pass the arguments in the order we want them written and omit the curly braces. What do we need to create this Log function, and is it doable? The answer is yes. It is doable. However, std::format needs two curly braces; there is no way around it. This leaves us with the task of creating the required number of curly braces. We know the number of braces we need. They are equal to sizeof...( Args), the number of elements in the parameter pack. The other good news is this value is known at compile-time. Consequently, we can write a constexpr function that generates the format string for us at compile-time. Let’s call the brace generation function makeBraces. Here is the implementation:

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
  // Create a std::array with the required size for all braces and newline
  std::array<char, Args * brace_size + offset> braces{};
  // Braces string length is array size minus newline and string-terminator
  constexpr auto bracesLength = braces.size() - offset;
  auto i{0u};
  std::for_each_n(
      braces.begin(), bracesLength, [&](auto& element) {
          element = c[i % brace_size];
          ++i;
      });
  braces[bracesLength] = '\n';  // Add the newline
  return braces;
}
```

Note that makeBraces takes a single NTTP, Args, which denotes to the number of arguments in total. That way, makeBraces is independent of the argument combination. This saves us compile time. The argument count can be easily retrieved with sizeof...(Args) at the call site. Excellent!

The implementation of Log has to be changed slightly. We need to call makeBraces:

```cpp
void vlog(LogLevel level,
    std::string_view fmt,
    std::format_args& args)
{
    std::clog << std::format("{} : ", level)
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

This allows us to rely on the default formatters for the types. It is excellent for a log function, especially for debugging logs. Variables can quickly be logged without the burden of producing a format string. However, there are probably cases where special formatting is better. How do you like std::format so far? Is there more we can do?
