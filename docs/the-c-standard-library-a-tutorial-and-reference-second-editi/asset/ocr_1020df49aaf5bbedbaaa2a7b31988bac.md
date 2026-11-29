# The Member what()

For all standard exception classes, only one member can be used to get additional information besides the type itself: the virtual member function what(), which returns a null-terminated byte string:

```
namespace std {
    class exception {
    public:
        virtual const char* what() const noexcept;
        ... 
    };
}
```

The content of the string returned by what() is implementation defined. Note that the string might be a null-terminated multibyte string that is suitable to convert and display as wstring (see Section 13.2.1, page 664). The C-string returned by what() is valid until the exception object from which it is obtained gets destroyed or a new value is assigned to the exception object.

# Error Codes versus Error Conditions

For the exception classes system_error and future_error, there is an additional member to get details about the exception. However, before going into details, we have to introduce the difference between error codes and error conditions:

+   - **Error codes** are light-weight objects that encapsulate error code values that might be implementation-specific. However, some error code values are standardized.
+   - **Error conditions** are objects that provide portable abstractions of error descriptions.

Depending on the context, for exceptions the C++ standard library sometimes specifies error code and sometimes error conditions. In fact,

+   - Class std::errc provides error conditions for std::system_error exceptions corresponding to standard system error numbers defined in <cerrno> or <errno.h>.
+   - Class std::io_errc provides an error code for std::ios_base::failure exceptions thrown by stream classes since C++11 (see Section 15.4.4, page 762).
+   - Class std::future_errc provides error codes for std::future_error exceptions thrown by the concurrency library (see Chapter 18).

Tables 4.1 and 4.2 list the error condition values that are specified by the C++ standard library for system_error exceptions. These are scoped enumerators (see Section 3.1.13, page 32), so the prefix std::errc:: has to be used. The values of these conditions are required to have the corresponding errno value defined in <cerrno> or <errno.h> This is *not* the error code; the error codes usually will be implementation-specific.