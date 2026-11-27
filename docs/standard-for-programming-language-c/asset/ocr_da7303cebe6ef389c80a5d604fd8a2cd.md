# 18.8.4 Abnormal termination [exception.terminate]

# 18.8.4.1 Type terminate_handler [terminate.handler]

```
using terminate_handler = void (*)();
```

1 The type of a handler function to be called by std::terminate() when terminating exception processing.

2 Required behavior: A terminate_handler shall terminate execution of the program without returning to the caller.

3 Default behavior: The implementation's default terminate_handler calls abort().

# 18.8.4.2 set_terminate [set.terminate]

```
terminate_handler set_terminate(terminate_handler f) noexcept;
```

1 Effects: Establishes the function designated by f as the current handler function for terminating exception processing.

2 Remarks: It is unspecified whether a null pointer value designates the default terminate_handler.

3 Returns: The previous terminate_handler.

# 18.8.4.3 get_terminate [get.terminate]

```
terminate_handler get_terminate() noexcept;
```

1 Returns: The current terminate_handler. [Note: This may be a null pointer value. —end note]

# 18.8.4.4 terminate [terminate]

```
[[noreturn]] void terminate() noexcept;
```

1 Remarks: Called by the implementation when exception handling must be abandoned for any of several reasons (15.5.1). May also be called directly by the program.

2 Effects: Calls a terminate_handler function. It is unspecified which terminate_handler function will be called if an exception is active during a call to set_terminate. Otherwise calls the current terminate_handler function. [Note: A default terminate_handler is always considered a callable handler in this context. —end note]

# 18.8.5 uncaught_exceptions [uncaught.exceptions]

```
int uncaught_exceptions() noexcept;
```

1 Returns: The number of uncaught exceptions (15.5.2).

2 Remarks: When uncaught_exceptions() > 0, throwing an exception can result in a call of std::terminate() (15.5.1).

# 18.8.6 Exception propagation [propagation]

```
using exception_ptr = unspecified;
```

1 The type exception_ptr can be used to refer to an exception object.

2 exception_ptr shall satisfy the requirements of NullablePointer (17.5.3.3).

3 Two non-null values of type exception_ptr are equivalent and compare equal if and only if they refer to the same exception.

4 The default constructor of exception_ptr produces the null value of the type.

5 exception_ptr shall not be implicitly convertible to any arithmetic, enumeration, or pointer type.