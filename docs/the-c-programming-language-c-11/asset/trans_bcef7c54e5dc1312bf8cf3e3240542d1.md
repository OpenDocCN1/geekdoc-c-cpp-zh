

| Function | Description |
|---|---|
| `~error_category()` | 析构函数；虚函数；noexcept |
| `s=cat.name()` | s 是 cat 的名称；s 是 C 风格字符串；虚函数；noexcept |
| `ec=cat.default_error_condition(n)` | ec 是 cat 中 n 对应的 error_condition；虚函数；noexcept |
| `cat.equivalent(n,ec)` | ec.category()==cat 且 ec.value()==n 吗？ |
| `cat.equivalent(ec,n)` | ec 是否为 error_condition；虚函数；noexcept |
| `s=cat.message(n)` | s 是描述 cat 中错误 n 的字符串；虚函数 |
| `cat==cat2` | cat 是否与 cat2 为同一类别？noexcept |
| `cat!=cat2` | !(cat==cat2)；noexcept |
| `cat<cat2` | cat<cat2 是否基于 error_category 地址的顺序；std::less<const error_category*>()(cat,cat2)？noexcept |

由于 error_category 设计为用作基类，因此不提供拷贝或移动操作。应通过指针或引用访问 error_category。

标准库中有四个命名的错误类别：

| Function | Description |
|---|---|
| `ec=generic_category()` | ec.name()=="generic"；ec 是对 error_category 的引用 |
| `ec=system_category()` | ec.name()=="system"；ec 是对 error_category 的引用；表示系统错误；如果 ec 对应一个 POSIX 错误，则 ec.value() 等于该错误的 errno |
| `ec=future_category()` | ec.name()=="future"；ec 是对 error_category 的引用；表示来自 <future> 的错误 |
| `ec=iostream_category()` | ec.name()=="iostream"；ec 是对 error_category 的引用；表示来自 iostream 库的错误 |

这些类别是必要的，因为简单的整数错误代码在不同上下文（类别）中可能有不同含义。例如，在 POSIX 中，1 表示 "operation not permitted"（EPERM）；作为 iostream 错误，它是所有错误的通用代码（状态）；作为 future 错误，它表示 "future already retrieved"（future_already_retrieved）。

## 30.4.3.3 异常 system_error

system_error 用于报告最终源自标准库中处理操作系统部分的错误。它会传递一个 error_code，并可选地传递一个错误消息字符串：

```
class system_error : public runtime_error {
public:
    // ...
};
```

| 异常类 system_error (§iso.19.5.6) | |
|---|---|
| `system_error se (ec,s);` | `se holds (ec,s); ec is an error_code; s is a string or a C-style string intended as part of an error message` |
| `system_error se (ec);` | `se holds (ec); ec is an error_code` |
| `system_error se (n,cat,s);` | `se holds error_code(n,cat,s); cat is an error_category and n is an int representing an error in cat; s is a string or a C-style string intended as part of an error message` |
| `system_error se (n,cat);` | `se holds error_code(n,cat); cat is an error_category and n is an int representing an error in cat` |
| `const error_code& ec = se.code();` | `ec is a reference to se's error_code; noexcept` |
| `const char* p = se.what();` | `p is a C-style string version of se's error string; noexcept` |

捕获 system_error 的代码可以使用其 error_code。例如：

```
try {
    //  something
}
catch (system_error& err) {
    cout << "caught system_error " << err.what() << '\n';   //  error message
    auto ec = err.code();
    cout << "category: " << ec.category().name() << '\n';
    cout << "value: " << ec.value() << '\n';
    cout << "message: " << ec.message() << '\n';
}
```

当然，system_error 也可用于非标准库的代码。传递的是特定于系统的 error_code，而不是可能可移植的 error_condition（§30.4.3.4）。要从 error_code 获取 error_condition，请使用 default_error_condition()（§30.4.3.1）。

## 30.4.3.4 可能可移植的错误条件

可能可移植的错误代码（error_condition）与特定于系统的 error_code 几乎完全相同地表示：

```
class error_condition {   //  potentially portable (§iso.19.5.3)
public:
    //  like error_code but
    //  no output operator (<) and
    //  no default_error_condition()
};
```

其一般思想是，每个系统都有一组特定（“本地”）代码，这些代码被映射到可能可移植的代码中，以方便需要在多个平台上工作的程序（通常是库）的程序员。

## 30.4.3.5 映射错误代码

创建带有一组 error_code 和至少一个 error_condition 的 error_category，首先要定义带有所需 error_code 值的枚举。例如：

```
enum class future_errc {
    broken_promise = 1,
    future_already_retrieved,
    promise_already_satisfied,
    no_state
};
```

这些值的含义完全特定于类别。这些枚举值的整数值是实现定义的。

future 错误类别是标准的一部分，因此可以在标准库中找到。其细节可能与我描述的有所不同。

接下来，我们需要为错误代码定义一个合适的类别：

```
class future_cat : public error_category { // Intended to be returned from future_category()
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

从整数值到 error message() 字符串的映射有点繁琐。我们必须发明一组可能对程序员有意义的消息。这里，我并不想显得聪明：

```
string future_cat::message(int ec) const
{
    switch (ec) {
    default: return "bad future error code";
    future_errc::broken_promise: return "future error: broken promise";
    future_errc::future_already_retrieved: return "future error: future already retrieved";
    future_errc::promise_already_satisfied: return "future error: promise already satisfied";
    future_errc::no_state: return "future error: no state";
    }
}
```

现在我们可以根据 future_errc 创建一个 error_code：

```
error_code make_error_code(future_errc e) noexcept
{
    return error_code(int(e), future_category());
}
```

对于接受单个错误值的 error_code 构造函数和赋值，要求参数必须是 error_category 适当的类型。例如，旨在成为 future_category() 的 error_code 的 value() 的参数必须是 future_errc。特别是，我们不能只使用任何 int。例如：

```
error_code ec1 (7);        // error
error_code ec2 (future_errc::no_state); // OK

ec1 = 9;                  // error
ec2 = future_errc::promise_already_satisfied; // OK
ec2 = errc::broken_pipe;  // error: wrong error category
```

为了帮助 error_code 的实现者，我们为枚举特例化特性 is_error_code_enum：

```
template<>
struct is_error_code_enum<future_errc> : public true_type {};
```

标准已经提供了通用模板：

```
template<typename>
struct is_error_code_enum : public false_type {};
```

这表明我们不认为是错误代码值的任何东西都不是。为了让 error_condition 在我们的类别中工作，我们必须重复为 error_code 所做的操作。例如：

```
error_condition make_error_condition(future_errc e) noexcept;
```

```
template<>
struct is_error_condition_enum<future_errc> : public true_type {};
```

为了更有趣的设计，我们可以为 error_condition 使用单独的枚举，并让 make_error_condition() 实现从 future_errc 到该枚举的映射。

## 30.4.3.6 errc 错误代码

system_category() 的标准 error_code 由 enum class errc 定义，其值等同于 <cerrno> 中 POSIX 派生的内容：

| enum class errc 枚举值 | POSIX 宏 |
|---|---|
| address_family_not_supported | EAFNOSUPPORT |
| address_in_use | EADDRINUSE |
| address_not_available | EADDRNOTAVAIL |
| already_connected | EISCONN |
| argument_list_too_long | E2BIG |
| argument_out_of_domain | EDOM |
| bad_address | EFAULT |
| bad_file_descriptor | EBADF |
| bad_message | EBADMSG |
| broken_pipe | EPIPE |
| connection_aborted | ECONNABORTED |
| connection_already_in_progress | EALREADY |
| connection_refused | ECONNREFUSED |
| connection_reset | ECONNRESET |
| cross_device_link | EXDEV |
| destination_address_required | EDESTADDRREQ |
| device_or_address_busy | EBUSY |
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
| no_message | ENOMSG |
| no_message_available | ENODATA |
| no_protocol_option | ENOPROTOOPT |
| no_space_on_device | ENOSPC |
| no_stream_resources | ENOSR |
| no_such_device | ENODEV |
| no_such_device_or_address | ENXIO |
| no_such_file_or_directory | ENOENT |
| no_such_process | ESRCH |
| not_a_directory | ENOTDIR |

