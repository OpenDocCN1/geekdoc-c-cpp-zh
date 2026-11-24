# Table 10.1: Member functions of std::source_location

| Method | Functionality | Macro |
| :--- | :--- | :--- |
| current() | A static member that creates a new source_location object with the information from where it is called. | N/A |
| column() a | The column number where the object was created. | N/A |
| file_name() | The file name where the object was created. | __FILE_NAME__ |
| function_name() | The function name where the object was created. | __FUNCTION__ |
| line() | The line number where the object was created. | __LINE__ |

a This is an implementation-defined value and can be zero (0) regardless of the real column number.

```
std::string_view fmt,
    const auto&... args)
{
    std::clog << std::format("{{}}({}):{{}}: ",
        static_cast<unsigned int>(level),
        functionName,
        line)
    << std::vformat(fmt, std::make_format_args(args...))
    << '\n';
}
#define LOG(level, fmt, ...) \\
    Log(level, __FUNCTION__, __LINE__, fmt, _VA_ARGS__)
```

We can see that Log takes a log-level and the source information in the form of function name and line number. These parameters are followed by a format string and the format arguments. std::format is used to format the output and std::clog to manage the output. We are still in the same situation as before with Assert. A macro is needed to obtain the source information, or users have to fill in this infor-