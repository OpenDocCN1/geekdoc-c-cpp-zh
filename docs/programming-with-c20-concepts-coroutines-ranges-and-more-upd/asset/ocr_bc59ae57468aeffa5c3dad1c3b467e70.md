```
struct Format {
  std::string_view fmt;
  std::source_location loc;

  ① Constructor allowing implicit conversion
  Format(
  const char* _fmt,
  std::source_location _loc = std::source_location::current())
  : fmt(_fmt)
  , loc(_loc)
  {}
};

  ② Log now takes Format which implicitly adds source location information
  void Log(LogLevel level, Format fmt, const auto&... args)
  {
    std::clog << std::format("{{}}:{{}}:{{}} ",
    static_cast<unsigned int>(level),
    fmt.loc.function_name(),
    fmt.loc.line())
    << std::vformat(fmt.fmt,
    std::make_format_args(args...))
    << '\n';
  }
```

There is a new type Format, which contains a std::string_view and a std::source_location. The constructor of Format ① allows implicit conversion and takes std::source_location as the second argument, defaulted to source_location::current. Whenever the compiler creates a temporary object of Format with only a const char*, this object also contains the source information from where it was created.

Log now takes Format as the second argument, and std::source_location is gone from the parameter list. The inner of Log comes with a slight modification as well. We now need to use fmt, which contains the format and source information. Other than that, the code is unchanged, except that the macro is gone.