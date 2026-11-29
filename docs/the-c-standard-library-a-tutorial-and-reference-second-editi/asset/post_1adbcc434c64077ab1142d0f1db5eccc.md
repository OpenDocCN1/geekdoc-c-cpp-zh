
- An exception of class `bad_weak_ptr`, defined in `<memory>`, is thrown whenever the creation of a weak pointer out of a shared pointer fails. See Section 5.2.2, page 89, for details.
- An exception of class `bad_function_call`, defined in `<functional>`, is thrown whenever a function wrapper object gets invoked but has no target. See Section 5.4.4, page 133, for details.

In addition, for the I/O object of the library, a special exception class called `ios_base::failure` is provided in `<ios>`. An exception of this class may be thrown when a stream changes its state due to an error or end-of-file. Since C++11, this class is derived from `system_error`; before C++11, it was directly derived from class `exception`. The exact behavior of this exception class is described in Section 15.4.4, page 762.

Conceptually, `bad_alloc` can be considered a system error. However, for historical reasons and because of its importance, implementations are encouraged to throw a `bad_alloc` rather than a `system_error` exception if an error represents an out-of-memory condition.

In general, classes for runtime errors are defined in `<stdexcept>`. Class `system_error`, however, is defined in `<system_error>`.

## Exceptions Thrown by the Standard Library

As the previous description shows, almost all exception classes can be thrown by the C++ standard library. In particular, `bad_alloc` exceptions can be thrown whenever storage is allocated.

In addition, because library features might use code provided by the application programmer, functions might throw any exception indirectly.

Any implementation of the standard library might also offer additional exception classes either as siblings or as derived classes. However, the use of these nonstandard classes makes code nonportable because you could not use another implementation of the standard library without breaking your code. So, you should always use only the standard exception classes.

## Header Files for Exception Classes

The exception classes are defined in many different header files. Thus, to be able to deal with all exceptions the library might throw, you have to include:

```
#include <exception>     // for classes exception and bad_exception
#include <stdexcept>     // for most logic and runtime error classes
#include <system_error>  // for system errors (since C++11)
#include <new>           // for out-of-memory exceptions
#include <ios>           // for I/O exceptions
#include <future>        // for errors with async() and futures (since C++11)
#include <typeinfo>      // for bad_cast and bad_typeid
```

## 4.3.2 Members of Exception Classes

To handle an exception in a catch clause, you may use the interface provided by the exception classes. For all classes, what() is provided; for some classes, code() also is provided.

## The Member what()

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

## Error Codes versus Error Conditions

For the exception classes system_error and future_error, there is an additional member to get details about the exception. However, before going into details, we have to introduce the difference between error codes and error conditions:

- **Error codes** are light-weight objects that encapsulate error code values that might be implementation-specific. However, some error code values are standardized.
- **Error conditions** are objects that provide portable abstractions of error descriptions.

Depending on the context, for exceptions the C++ standard library sometimes specifies error code and sometimes error conditions. In fact,

- Class std::errc provides error conditions for std::system_error exceptions corresponding to standard system error numbers defined in <cerrno> or <errno.h>.
- Class std::io_errc provides an error code for std::ios_base::failure exceptions thrown by stream classes since C++11 (see Section 15.4.4, page 762).
- Class std::future_errc provides error codes for std::future_error exceptions thrown by the concurrency library (see Chapter 18).

Tables 4.1 and 4.2 list the error condition values that are specified by the C++ standard library for system_error exceptions. These are scoped enumerators (see Section 3.1.13, page 32), so the prefix std::errc:: has to be used. The values of these conditions are required to have the corresponding errno value defined in <cerrno> or <errno.h> This is *not* the error code; the error codes usually will be implementation-specific.

| Error Condition | Errno Value |
| :--- | :--- |
| address_family_not_supported | EAFNOSUPPORT |
| address_in_use | EADDRINUSE |
| address_not_available | EADDRNOTAVAIL |
| already_connected | EISCONN |
| argument_list_too_long | E2BIG |
| argument_out_of_domain | EDOM |
| bad_address | EFAULT |
| bad_file_descriptor | EBADF |
| broken_pipe | EPIPE |
| connection_aborted | ECONNABORTED |
| connection_already_in_progress | EALREADY |
| connection_refused | ECONNREFUSED |
| connection_reset | ECONNRESET |
| cross_device_link | EXDEV |
| destination_address_required | EDESTADDRREQ |
| device_or_resource_busy | EBUSY |
| directory_not_empty | ENOTEMPTY |
| executable_format_error | ENOEXEC |
| file_exists | EEXIST |
| file_too_large | EFBIG |
| filename_too_long | ENAMETOOLONG |
| function_not_supported | ENOSYS |
| host_unreachable | EHOSTUNREACH |
| identifier_removed | EIDRM |
| illegal_byte_sequence | EILSEQ |
| inappropriate_io_control_operation | ENOTTY |
| interrupted | EINTR |
| invalid_argument | EINVAL |
| invalid_seek | ESPIPE |
| io_error | EIO |
| is_a_directory | EISDIR |
| message_size | EMSGSIZE |
| network_down | ENETDOWN |
| network_reset | ENETRESET |
| network_unreachable | ENETUNREACH |
| no_buffer_space | ENOBUFS |
| no_child_process | ECHILD |
| no_link | ENOLINK |
| no_lock_available | ENOLCK |
| no_memory_available | ENOMEM |
| no_message | ENOMSG |
| no_protocol_option | ENOPROTOOPT |
| no_space_on_device | ENOSPC |
| no_stream_resources | ENOSR |
| no_such_device_or_address | ENXIO |
| no_such_device | ENODEV |
| no_such_file_or_directory | ENOENT |
| no_such_process | ESRCH |
| not_a_directory | ENOTDIR |
| not_a_socket | ENOTSOCK |
| not_a_stream | ENOSTR |
| not_connected | ENOTCONN |
| not_enough_memory | ENOMEM |
| not_supported | ENOTSUP |
| operation_canceled | ECANCELED |
| operation_in_progress | EINPROGRESS |
| operation_not_permitted | EPERM |
| operation_not_supported | ENOTSUPP |
| operation_would_block | EWOULDBLOCK |
| owner_dead | EOWNERDEAD |
| permission_denied | EACCES |
| protocol_error | EPROTO |
| protocol_not_supported | EPROTONOSUPPORT |
| read_only_file_system | EROFS |
| resource_deadlock_would_occur | EDEADLK |
| resource_unavailable_try_again | EAGAIN |
| result_out_of_range | ERANGE |
| state_not_recoverable | ENOTRECOVERABLE |
| stream_timeout | ETIME |
| text_file_busy | ETXTBSY |
| timed_out | ETIMEDOUT |
| too_many_files_open_in_system | EMFILE |
| too_many_files_open | EMFILE |
| too_many_links | EMFILE |
| too_many_symbolic_link_levels | ELOOP |
| value_too_large | EOVERFLOW |
| wrong_protocol_type | EPROTOTYPE |

Table 4.2. Error Conditions of system_errors, Part 2

Table 4.3 lists the error code values that are specified by the C++ standard library for exceptions of type future_error. These are scoped enumerators (see Section 3.1.13, page 32), so the prefix std::future_error:: has to be used.$^1$

The only error code specified for ios_base::failure exceptions is std::io_error::stream.

| Error Code | Meaning |
| :--- | :--- |
| broken_promise | Shared state abandoned |
| future_already_retrieved | get_future() already called |
| promise_already_satisfied | Shared state already has a value/exception or already invoked |
| no_state | No shared state |

Table 4.3. Error Codes of future_errors

$^1$ Note that in the C++11 standard, the error codes of future errors are defined explicitly with future_error::broken_promise having the value 0. But because error code 0 usually stands for "no error," this was a design mistake. The fix is that all future error code values are now defined to be implementation-specific.
