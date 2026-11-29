

| 异常类 system_error (§iso.19.5.6) | |
| :--- | :--- |
| `system_error se(ec, s);` | `se` 持有 `(ec, s)`；`ec` 是 `error_code`；`s` 是字符串或 C 风格字符串，用作错误消息的一部分 |
| `system_error se(ec);` | `se` 持有 `ec`；`ec` 是 `error_code` |
| `system_error se(n, cat, s);` | `se` 持有 `error_code(n, cat, s)`；`cat` 是 `error_category`，`n` 是表示 `cat` 中某个错误的 `int`；`s` 是字符串或 C 风格字符串，用作错误消息的一部分 |
| `system_error se(n, cat);` | `se` 持有 `error_code(n, cat)`；`cat` 是 `error_category`，`n` 是表示 `cat` 中某个错误的 `int` |
| `se.code()` | `ec` 是对 `se` 的 `error_code` 的引用；`noexcept` |
| `se.what()` | `se.what()` 返回 `se` 的错误字符串的 C 风格字符串版本；`noexcept` |

捕获 `system_error` 的代码可以获取其 `error_code`。例如：

```
try {
    // something
}
catch (system_error& err) {
    cout << "caught system_error: " << err.what() << '\n'; // error message
    auto ec = err.code();
    cout << "category: " << ec.category().name() << '\n';
    cout << "value: " << ec.value() << '\n';
    cout << "message: " << ec.message() << '\n';
}
```

当然，不属于标准库的代码也可以使用 `system_error` 对象。传递的是特定于系统的 `error_code`，而不是可能可移植的 `error_condition` (§30.4.3.4)。要从 `error_code` 获取 `error_condition`，请使用 `default_error_condition()` (§30.4.3.1)。

## 30.4.3.4 可能可移植的错误条件

可能可移植的错误码（`error_condition`）的表示方式几乎与特定于系统的 `error_code` 相同：

```
class error_condition { // potentially portable (§iso.19.5.3)
public:
    // like error_code but
    // no output operator (<<) and
    // no default_error_condition()
};
```

总体思想是，每个系统都有一组特定的（“原生”）错误码，这些错误码会被映射到可能可移植的错误码中，以便于需要在多个平台上工作的程序（通常是库）的程序员使用。

## 30.4.3.5 映射错误码

构造一个带有 `error_code` 集合和至少一个 `error_condition` 的 `error_category`，首先要定义一个枚举，其中包含所需的 `error_code` 值。例如：

```
enum class future_erc {
    broken_promise = 1,
    future_already_retrieved,
    promise_already_satisfied,
    no_state
};
```

这些值的含义完全特定于类别。这些枚举量的整数值由实现定义。

future 错误类别是标准的一部分，因此你可以在标准库中找到它。细节可能与我的描述不同。

接下来，我们需要为我们的错误码定义一个合适的类别：

```
class future_cat : error_category {   // It is to be returned from future_category()
public:
    const char* name() const noexcept override { return "future"; }
    string message(int ec) const override;
};

const error_category& future_category() noexcept
{
    static future_cat obj;
    return &obj;
}
```

从整数值到 error message() 字符串的映射有点繁琐。我们必须设计一组可能对程序员有意义的消息。这里，我并不想耍小聪明：

```
string future_cat::message(int ec) const
{
    switch (ec) {
    default:
        return "bad future_error code";
    case future_errc::broken_promise:    return "future_error: broken promise";
    case future_errc::future_already_retrieved: return "future_error: future already retrieved";
    case future_errc::promise_already_satisfied: return "future_error: promise already satisfied";
    case future_errc::no_state:          return "future_error: no state";
    }
}
```

现在我们可以从 future_errc 构造一个 error_code：

```
error_code make_error_code(future_errc e) noexcept
{
    return error_code(int(e), future_category());
}
```

对于接受单个错误值的 `error_code` 构造函数和赋值操作，要求参数必须是 `error_category` 的适当类型。例如，打算成为 `future_category()` 的 `error_code` 的 `value()` 的参数必须是 `future_errc`。特别地，我们不能随意使用任何 `int`。例如：

```c++
error_code ec1 (7);              // error
error_code ec2 (future_errc::no_state);
// OK
ec1 = 9;                         // error
ec2 = future_errc::promise_already_satisfied;
// OK
ec2 = errc::broken_pipe;
// error: wrong error category
```

为了帮助 `error_code` 的实现者，我们为我们的枚举特化 trait `is_error_code_enum`：

```c++
template<>
struct is_error_code_enum<future_errc> : public true_type { };
```

标准已经提供了通用模板：

```c++
template<typename>
struct is_error_code_enum : public false_type { };
```

这表明，任何我们不视为错误码值的东西都不是错误码值。为了让 `error_condition` 适用于我们的类别，我们必须重复我们对 `error_code` 所做的事情。例如：

```c++
error_condition make_error_condition(future_errc e) noexcept;
```

```c++
template<>
struct is_error_condition_enum<future_errc> : public true_type { };
```

对于更有趣的设计，我们可以为 `error_condition` 使用单独的 `enum`，并让 `make_error_condition()` 实现从 `future_errc` 到该枚举的映射。

## 30.4.3.6 `errc` 错误码

`system_category()` 的标准 `error_code` 由 `enum class errc` 定义，其值与 `<cerrno>` 中源自 POSIX 的内容等价：

| `enum class errc` 枚举量 (§iso.19.5) | |
| :--- | :--- |
| `address_family_not_supported` | `EAFNOSUPPORT` |
| `address_in_use` | `EADDRINUSE` |
| `address_not_available` | `EADDRNOTAVAIL` |
| `already_connected` | `EISCONN` |
| `argument_list_too_long` | `E2BIG` |
| `argument_out_of_domain` | `EDOM` |
| `bad_address` | `EFAULT` |
| `bad_file_descriptor` | `EBADF` |
| `bad_message` | `EBADMSG` |
| `broken_pipe` | `EPIPE` |
| `connection_aborted` | `ECONNABORTED` |
| `connection_already_in_progress` | `EALREADY` |
| `connection_refused` | `ECONNREFUSED` |
| `connection_reset` | `ECONNRESET` |
| `cross_device_link` | `EXDEV` |
| `destination_address_required` | `EDESTADDRREQ` |
| `device_or_resource_busy` | `EBUSY` |
| `directory_not_empty` | `ENOTEMPTY` |
| `executable_format_error` | `ENOEXEC` |
| `file_exists` | `EEXIST` |
| `file_too_large` | `EFBIG` |
| `filename_too_long` | `ENAMETOOLONG` |
| `function_not_supported` | `ENOSYS` |
| `host_unreachable` | `EHOSTUNREACH` |
| `identifier_removed` | `EIDRM` |
| `illegal_byte_sequence` | `EILSEQ` |
| `inappropriate_io_control_operation` | `ENOTTY` |
| `interrupted` | `EINTR` |
| `invalid_argument` | `EINVAL` |
| `invalid_seek` | `ESPIPE` |
| `io_error` | `EIO` |
| `is_a_directory` | `EISDIR` |
| `message_size` | `EMSGSIZE` |
| `network_down` | `ENETDOWN` |
| `network_reset` | `ENETRESET` |
| `network_unreachable` | `ENETUNREACH` |
| `no_buffer_space` | `ENOBUFS` |
| `no_child_process` | `ECHILD` |
| `no_link` | `ENOLINK` |
| `no_lock_available` | `ENOLCK` |
| `no_message` | `ENOMSG` |
| `no_message_available` | `ENODATA` |
| `no_protocol_option` | `ENOPROTOOPT` |
| `no_space_on_device` | `ENOSPC` |
| `no_stream_resources` | `ENOSR` |
| `no_such_device` | `ENODEV` |
| `no_such_device_or_address` | `ENXIO` |
| `no_such_file_or_directory` | `ENOENT` |
| `no_such_process` | `ESRCH` |
| `not_a_directory` | `ENOTDIR` |
| `not_a_socket` | `ENOTSOCK` |
| `not_a_stream` | `ENOTSER` |
| `not_connected` | `ENOTCONN` |
| `not_enough_memory` | `ENOMEM` |
| `not_supported` | `ENOTSUP` |
| `operation_canceled` | `ECANCELED` |
| `operation_in_progress` | `EINPROGRESS` |
| `operation_not_permitted` | `EPERM` |
| `operation_not_supported` | `EOPNOTSUPP` |
| `operation_would_block` | `EWOULDBLOCK` |
| `owner_dead` | `EOWNERDEAD` |
| `permission_denied` | `EACCES` |
| `protocol_error` | `EPROTO` |
| `protocol_not_supported` | `EPROTONOSUPPORT` |
| `read_only_file_system` | `EROFS` |
| `resource_deadlock_would_occur` | `EDEADLK` |
| `resource_unavailable_try_again` | `EAGAIN` |
| `result_out_of_range` | `ERANGE` |
| `state_not_recoverable` | `ENOTRECOVERABLE` |
| `stream_timeout` | `ETIME` |
| `text_file_busy` | `ETXTBSY` |
| `timed_out` | `ETIMEDOUT` |
| `too_many_files_open` | `EMFILE` |
| `too_many_files_open_in_system` | `ENFILE` |
| `too_many_links` | `EMLINK` |
| `too_many_symbolic_link_levels` | `ELOOP` |
| `value_too_large` | `EOVERFLOW` |
| `wrong_protocol_type` | `EPROTOTYPE` |

这些代码对“system”类别有效：system_category()。对于支持类 POSIX 设施的系统，它们对“generic”类别也有效：generic_category()。

POSIX 宏是整数，而 errc 枚举量的类型是 errc。例如：

```
void problem(errc e)
{
    if (e==EPIPE) { // error: no conversion of errc to int
        ...
    }
    if (e==broken_pipe) { // error: broken_pipe not in scope
        ...
    }
}
```

