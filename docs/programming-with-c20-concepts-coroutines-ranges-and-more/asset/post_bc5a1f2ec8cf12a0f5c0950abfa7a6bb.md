
the function name and line number where the error occurred. Those of you who already have had to implement such a log function know that getting the additional information, line number, etc., requires a trick.

## 10.5.1 Writing a custom assert function

Suppose we are about to write a custom Assert function. This assert should show the function name and line number where the assert was triggered, as well as a message to leave a clue what went wrong. Assert also has a condition, such that the assert message is only sent if that condition is not true. Below you see a possible implementation.

```cpp
// Assert function taking function, line, condition, and message
void Assert(bool condition,
            std::string_view msg,
            std::string_view function,
            int line)
{
    if(not condition) {
        std::clog << function << ':'
                << line << ' '  // followed by function and line
               << ": " << msg  // and the message
               << '\n';
    }
}
```

This implementation does the job. From a usability aspect, the code is not that great. Users have to repeat static information all over for each use like the function name and line number. We can obtain them via the pre-defined compiler macros __FUNCTION__ and __LINE__. This information needs to be repeated for each call to assert. The implementation also begs the risk of supplying false information by accident. For example, the hard-coded current line number could be passed to Assert. After a refactoring, this would lead to the wrong place. When we look at the assert the STL and the C-standard provide, we don't see these two parameters here. The reason is that assert is a macro, which adds this information for us. We can rebuild this functionality for our own Assert:

```cpp
// Macro wrapper to call Assert
#define ASSERT(condition, msg)
Assert(condition,
       msg,
       __FUNCTION__,
       __LINE__)
```

The reason why a macro is required here is because a macro is the only way we can use __FUNCTION__ and __LINE__ to get the values of the caller. The macro is replaced by the preprocessor before the compiler ever sees the source code. After this preprocessing step, the ASSERT macro is replaced with a call to Assert as we would write it. A quite helpful technique. However, this technique comes with a few drawbacks. For instance, users have to know about the ASSERT macro. They can still inadvertently use the Assert function instead. Macros are not type-safe, so various errors are possible which are hard to detect. The assert macro from the STL takes advantage of the fact that a macro is preprocessed. The STL assert has the ability to be disabled at compile-time if the define NDEBUG is not set. That way, the entire expression disappears. This is great if you like to get your assert statements removed in release mode. However, removing code after tests have run is not always acceptable. For example, the removal changes the timing of the software. In some projects, asserts stay there forever to ensure that the timing stays the same and that potential bugs result in consistent behavior. In such a case, the benefit of a macro, to vanish, becomes zero. What we would like there is just the Assert function but with the automatic insertion of the function name and line number.

Using default arguments comes to mind to solve the automatic insertion of the parameters function name and line number. There are two obstacles with this approach. First, __FUNCTION__ is only valid in a function context, not as a default parameter. Second, putting __LINE__ as a default argument in a function signature will use the function's definition line number, not the one where the function is called from. So this approach is a dead-end. This is the reason why we had to use the macro approach all these years.

## 10.5.2 Writing a custom assert function with C++20

Now we have C++20, which brings us a new include <source_location> which defines a type with the same name.

```cpp
// Assert function taking condition, message, and source location
void Assert(bool condition,
            std::string_view msg,
            std::source_location location =
                // current() is special
                std::source_location::current())
{
    if(not condition) {
        std::clog << location.function_name() << ":"
                  << location.line() << ": " << msg << '\n';
    }
}

void Use()
{
    // A call to Assert with information of Use
    Assert(1 != 2, "Not met");
}
```

What we can see at first glance is that instead of passing __FUNCTION__ and __LINE__ with two parameters in C++20, we can use source_location, which provides information for both. We can either default construct a then empty source_location object, or we can use the construction method current(). This method is the first of its kind, as it is very special in the world of C++. The std::source_location::current does what we previously needed a macro for. This function obtains information from the caller! Say that we call Assert for Use, as shown in Listing 10.13. The information that location carries is the function name Use and line number of the call to Assert in Use. This new element enables us to build the Assert function without a macro. The additional plus is that such an Assert is type-safe, and the information is contained in a single object. Besides the function name and line number, source_location also provides the file name. Table 10.1 on page 281 shows all members and their relation to the macros.

### Table 10.1: Member functions of std::source_location

| Method | Functionality | Macro |
|---|---|---|
| current() | A static member that creates a new source_location object with the information from where it is called. | N/A |
| column() a | The column number where the object was created. | N/A |
| file_name() | The name of the file where the object was created. | __FILE_NAME__ |
| function_name() | The name of the function where the object was created. | __FUNCTION__ |
| line() | The line number where the object was created. | __LINE__ |

a This is an implementation-defined value and can be zero (0) regardless of the real column number.

## 10.5.3 Writing a custom log function with C++20

Whenever we need file and line number information, std::source_location is a great tool, as we already saw in the previous section. How can we use std::source_location in a custom log function? The goal is the same as before. We want to write this log function without the need for a macro. A pre-C++20 attempt could look like the following:

```cpp
void Log(LogLevel level,
         std::string_view functionName,
         int line,
         std::string_view fmt,
         const auto&... args)
{
    std::clog << std::format("{0}:{1}:{2} ",
                             static_cast<unsigned int>(level),
                             functionName,
                             line)
    << std::vformat(fmt, std::make_format_args(args...))
    << '\n';
}

B Macro wrapper to call Log
#define LOG(level, fmt, ...)
Log(level, __FUNCTION__, __LINE__, fmt, __VA_ARGS__)
```

We can see that Log takes a log-level and the source information in the form of function name and line number. These parameters are followed by a format string and the format arguments. std::format is used to format the output and std::clog to manage the output. We are still in the same situation as before with Assert: A macro is needed to obtain the source information, or users have to fill in this information manually. However, this time we are looking at a slightly different pattern. Have a look at a possible implementation:

```cpp
A Log function taking function, line, and variadic arguments
void Log(LogLevel level,
         std::source_location location,
         std::string_view fmt,
         const auto&... args)
{
    std::clog << std::format("{}:{}:{} : ", static_cast<unsigned int>(level),
                             location.function_name(),
                             location.line())
    << std::vformat(fmt, std::make_format_args(args...))
    << '\n';
}

B Macro wrapper to call Log
#define LOG(level, fmt, ...)
Log(level, std::source_location::current(), fmt, __VA_ARGS__)
```

The difference with Assert is that Log expects a variadic number of arguments. Because of that, we cannot place std::source_location as the last parameter and
