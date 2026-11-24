```
Make the format string
constexpr auto braces = makeBraces<sizeof...(args)>();

vlog(level,
    std::string_view(braces.data()),
    std::make_format_args(args...));
}
```

This allows us to rely on the default formatters for the types. For a log function, especially for debug logs, a great thing. Variables can quickly be logged without the burden of producing a format string. However, there are probably cases where special formatting is better. How do you like std::format so far? Is there more we can do?

# 5.6.3 Formatting the time

We are doing great so far, but what would be a log message without a time stamp? From what you have seen so far, how hard will adding a timestamp using std::format be? The answer is, a piece of cake. Below you see code which adds a timestamp.

```
void vlog(std::string_view fmt, std::format_args&& args)
{
    const std::time_t t = GetTime();
    std::clog << std::format("[{:%Y-%m-%d %H:%M:%S}] ",
                            *std::localtime(&t))
        << std::vformat(fmt, args);
}
```

Yes, we can use chrono types and supply format specifiers to these types to format the output with std::format.

```
$ ./a.out
[2020-11-18-19:09:07] Info Share price Amazon very high: 3117.02
[2020-11-18-19:09:07] Error Unknown stock, errno 4
```