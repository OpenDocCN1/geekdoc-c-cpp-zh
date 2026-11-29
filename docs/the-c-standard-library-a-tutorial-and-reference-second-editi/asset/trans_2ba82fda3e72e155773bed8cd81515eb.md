

- 当从共享指针创建弱指针失败时，会抛出类 `bad_weak_ptr` 的异常，该类定义在 `<memory>` 中。详情请参见第 5.2.2 节，第 89 页。
- 当函数包装器对象被调用但没有目标时，会抛出类 `bad_function_call` 的异常，该类定义在 `<functional>` 中。详情请参见第 5.4.4 节，第 133 页。

此外，针对库的 I/O 对象，在 `<ios>` 中提供了一个名为 `ios_base::failure` 的特殊异常类。当流因错误或文件结束而改变状态时，可能会抛出该类的异常。自 C++11 起，该类派生自 `system_error`；在 C++11 之前，它直接派生自类 `exception`。该异常类的确切行为在第 15.4.4 节，第 762 页中有描述。

从概念上讲，`bad_alloc` 可以被视为系统错误。但是，出于历史原因及其重要性，如果错误表示内存不足条件，实现被鼓励抛出 `bad_alloc` 而不是 `system_error` 异常。

通常，运行时错误类定义在 `<stdexcept>` 中。但是，类 `system_error` 定义在 `<system_error>` 中。

## 标准库抛出的异常

如前所述，几乎所有异常类都可以由 C++ 标准库抛出。特别是，每当分配存储时，可能会抛出 `bad_alloc` 异常。

此外，因为库功能可能使用应用程序员提供的代码，函数可能间接抛出任何异常。

标准库的任何实现也可能提供额外的异常类，作为兄弟类或派生类。但是，使用这些非标准类会使代码不可移植，因为你不能在不破坏代码的情况下使用另一个标准库实现。因此，你应始终只使用标准异常类。

## 异常类的头文件

异常类定义在许多不同的头文件中。因此，为了能够处理库可能抛出的所有异常，你需要包含：

```
#include <exception>     // for classes exception and bad_exception
#include <stdexcept>     // for most logic and runtime error classes
#include <system_error>  // for system errors (since C++11)
#include <new>           // for out-of-memory exceptions
#include <ios>           // for I/O exceptions
#include <future>        // for errors with async() and futures (since C++11)
#include <typeinfo>      // for bad_cast and bad_typeid
```

## 4.3.2 异常类的成员

要在 catch 子句中处理异常，可以使用异常类提供的接口。对于所有类，都提供了 what()；对于某些类，也提供了 code()。

## 成员 what()

对于所有标准异常类，除了类型本身之外，只能使用一个成员来获取其他信息：虚成员函数 what()，它返回一个以空字符结尾的字节字符串：

```
namespace std {
    class exception {
    public:
        virtual const char* what() const noexcept;
        ... 
    };
}
```

what() 返回的字符串内容由实现定义。请注意，该字符串可能是一个以空字符结尾的多字节字符串，适合转换并显示为 wstring（参见第 13.2.1 节，第 664 页）。what() 返回的 C 字符串在获取它的异常对象被销毁或向异常对象赋予新值之前保持有效。

## 错误代码与错误条件

对于异常类 system_error 和 future_error，有一个额外成员用于获取异常详细信息。但是，在深入细节之前，我们必须介绍错误代码和错误条件之间的区别：

- **错误代码** 是轻量级对象，封装可能特定于实现的错误代码值。但是，某些错误代码值是标准化的。
- **错误条件** 是提供错误描述可移植抽象的对象。

根据上下文，对于异常，C++ 标准库有时指定错误代码，有时指定错误条件。事实上，

- 类 std::errc 为 std::system_error 异常提供错误条件，对应在 <cerrno> 或 <errno.h> 中定义的标准系统错误编号。
- 类 std::io_errc 为自 C++11 起由流类抛出的 std::ios_base::failure 异常提供错误代码（参见第 15.4.4 节，第 762 页）。
- 类 std::future_errc 为并发库抛出的 std::future_error 异常提供错误代码（参见第 18 章）。

表 4.1 和 4.2 列出了 C++ 标准库为 system_error 异常指定的错误条件值。这些是作用域枚举（参见第 3.1.13 节，第 32 页），因此必须使用前缀 std::errc::。这些条件的值必须具有在 <cerrno> 或 <errno.h> 中定义的相应 errno 值。这 *不是* 错误代码；错误代码通常是特定于实现的。

| 错误条件 | Errno 值 |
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

表 4.2. system_errors 的错误条件，第 2 部分

表 4.3 列出了 C++ 标准库为 future_error 类型异常指定的错误代码值。这些是作用域枚举（参见第 3.1.13 节，第 32 页），因此必须使用前缀 std::future_error::。$^1$

为 ios_base::failure 异常指定的唯一错误代码是 std::io_error::stream。

| 错误代码 | 含义 |
| :--- | :--- |
| broken_promise | 共享状态已被放弃 |
| future_already_retrieved | get_future() 已被调用 |
| promise_already_satisfied | 共享状态已有值/异常或已被调用 |
| no_state | 无共享状态 |

表 4.3. future_errors 的错误代码

$^1$ 请注意，在 C++11 标准中，未来错误的错误代码被显式定义，future_error::broken_promise 的值为 0。但是，因为错误代码 0 通常表示“无错误”，这是一个设计错误。修复方法是将所有未来错误代码值定义为特定于实现的。

