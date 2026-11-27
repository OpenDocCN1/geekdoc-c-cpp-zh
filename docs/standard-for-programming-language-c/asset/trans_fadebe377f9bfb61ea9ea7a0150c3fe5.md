

#define ECHILD see below
#define ECONNABORTED see below
#define ECONNREFUSED see below
#define ECONNRESET see below
#define EDEADLK see below
#define EDESTADDRREQ see below
#define EDOM see below
#define EEXIST see below
#define EFAULT see below
#define EFBIG see below
#define EHOSTUNREACH see below
#define EIDRM see below
#define EILSEQ see below
#define EINPROGRESS see below
#define EINTR see below
#define EINVAL see below
#define EIO see below
#define EISCONN see below
#define EISDIR see below
#define ELOOP see below
#define EMFILE see below
#define EMLINK see below
#define EMSGSIZE see below
#define ENAMETOOLONG see below
#define ENETDOWN see below
#define ENETRESET see below
#define ENETUNREACH see below
#define ENFILE see below
#define ENOBUFS see below
#define ENODATA see below
#define ENODEV see below
#define ENOENT see below
#define ENOEXEC see below
#define ENOLCK see below
#define ENOLINK see below
#define ENOMEM see below
#define ENOMSG see below
#define ENOPROTOOPT see below
#define ENOSPC see below
#define ENOSR see below
#define ENOSTR see below
#define ENOSYS see below
#define ENOTCONN see below
#define ENOTDIR see below
#define ENOTEMPTY see below
#define ENOTRECOVERABLE see below
#define ENOTSOCK see below
#define ENOTSUP see below
#define ENOTTY see below
#define ENXIO see below
#define EOPNOTSUPP see below
#define EOVERFLOW see below
#define EOWNERDEAD see below
#define EPERM see below
#define EPIPE see below
#define EPROTO see below
#define EPROTONOSUPPORT see below
#define EPROTOTYPE see below
#define ERANGE see below
#define EROFS see below
#define ESPIPE see below
#define ESRCH see below
#define ETIME see below
#define ETIMEDOUT see below
#define ETXTBSY see below
#define EWOULDBLOCK see below
#define EXDEV see below

1 此头文件中宏的含义由 POSIX 标准定义。
另见：ISO C 7.5。

## 19.5 系统错误支持 [syserr]

1 本小节描述了标准库和 C++ 程序可用于报告源自操作系统或其他低级应用程序接口的错误条件的组件。

2 本小节中描述的组件不得更改 errno（19.4）的值。实现应保留其他库提供的错误状态不变。

### 19.5.1 头文件 <system_error> 概要 [system_error.syn]

```cpp
namespace std {
class error_category;
const error_category& generic_category() noexcept;
const error_category& system_category() noexcept;

class error_code;
class error_condition;
class system_error;

template <class T>
struct is_error_code_enum : public false_type {};

template <class T>
struct is_error_condition_enum : public false_type {};

enum class errc {
address_family_not_supported, // EAFNOSUPPORT
address_in_use, // EADDRINUSE
address_not_available, // EADDRNOTAVAIL
already_connected, // EISCONN
argument_list_too_long, // E2BIG
argument_out_of_domain, // EDOM
bad_address, // EFAULT
bad_file_descriptor, // EBADF
bad_message, // EBADMSG
broken_pipe, // EPIPE
connection_aborted, // ECONNABORTED
connection_already_in_progress, // EALREADY
connection_refused, // ECONNREFUSED
connection_reset, // ECONNRESET
cross_device_link, // EXDEV
destination_address_required, // EDESTADDRREQ
device_or_resource_busy, // EBUSY
directory_not_empty, // ENOTEMPTY
executable_format_error, // ENOEXEC
file_exists, // EEXIST
file_too_large, // EFBIG
filename_too_long, // ENAMETOOLONG
function_not_supported, // ENOSYS
host_unreachable, // EHOSTUNREACH
identifier_removed, // EIDRM
illegal_byte_sequence, // EILSEQ
inappropriate_io_control_operation, // ENOTTY
interrupted, // EINTR
invalid_argument, // EINVAL
invalid_seek, // ESPIPE
io_error, // EIO
is_a_directory, // EISDIR
message_size, // EMSGSIZE
network_down, // ENETDOWN
network_reset, // ENETRESET
network_unreachable, // ENETUNREACH
no_buffer_space, // ENOBUFS
no_child_process, // ECHILD
no_link, // ENOLINK
no_lock_available, // ENOLCK
no_message_available, // ENODATA
no_message, // ENOMSG
no_protocol_option, // ENOPROTOOPT
no_space_on_device, // ENOSPC
no_stream_resources, // ENOSR
no_such_device_or_address, // ENXIO
no_such_device, // ENODEV
no_such_file_or_directory, // ENOENT
no_such_process, // ESRCH
not_a_directory, // ENOTDIR
not_a_socket, // ENOTSOCK
not_a_stream, // ENOSTR
not_connected, // ENOTCONN
not_enough_memory, // ENOMEM
not_supported, // ENOTSUP
operation_canceled, // ECANCELED
operation_in_progress, // EINPROGRESS
operation_not_permitted, // EPERM
operation_not_supported, // EOPNOTSUPP
operation_would_block, // EWOULDBLOCK
owner_dead, // EOWNERDEAD
permission_denied, // EACCES
protocol_error, // EPROTO
protocol_not_supported, // EPROTONOSUPPORT
read_only_file_system, // EROFS
resource_deadlock_would_occur, // EDEADLK
resource_unavailable_try_again, // EAGAIN
result_out_of_range, // ERANGE
state_not_recoverable, // ENOTRECOVERABLE
stream_timeout, // ETIME
text_file_busy,
        timed_out,
        too_many_files_open_in_system,
        too_many_files_open,
        too_many_links,
        too_many_symbolic_link_levels,
        value_too_large,
        wrong_protocol_type,
        };
}
```

### 19.5.3.5, 非成员函数

```cpp
error_code make_error_code(errc e) noexcept;
```

### 19.5.4.5, 非成员函数

```cpp
error_condition make_error_condition(errc e) noexcept;
```

### 19.5.5, 比较函数

```cpp
bool operator==(const error_code& lhs, const error_code& rhs) noexcept;
bool operator<(const error_code& lhs, const error_code& rhs) noexcept;
bool operator!=(const error_code& lhs, const error_code& rhs) noexcept;
bool operator>(const error_code& lhs, const error_code& rhs) noexcept;
bool operator<=(const error_code& lhs, const error_code& rhs) noexcept;
bool operator>=(const error_code& lhs, const error_code& rhs) noexcept;
bool operator==(const error_condition& lhs, const error_condition& rhs) noexcept;
bool operator!=(const error_condition& lhs, const error_condition& rhs) noexcept;
bool operator<(const error_condition& lhs, const error_condition& rhs) noexcept;
bool operator>(const error_condition& lhs, const error_condition& rhs) noexcept;
bool operator<=(const error_condition& lhs, const error_condition& rhs) noexcept;
bool operator>=(const error_condition& lhs, const error_condition& rhs) noexcept;
```

### 19.5.6, 哈希支持

```cpp
template <class T> struct hash;
template <> struct hash<error_code>;
template <> struct hash<error_condition>;
```

### 19.5, 系统错误支持

```cpp
template <class T> constexpr bool is_error_code_enum_v
        = is_error_code_enum<T>::value;
template <class T> constexpr bool is_error_condition_enum_v
        = is_error_condition_enum<T>::value;
}
```

1 每个 enum errc 常量的值应与上述概要中显示的 <cerrno> 宏的值相同。<system_error> 实现是否公开 <cerrno> 宏未指定。

2 is_error_code_enum 和 is_error_condition_enum 可针对用户定义的类型进行特例化，以指示此类类型分别有资格进行类 error_code 和类 error_condition 的自动转换；

### 19.5.2 类 error_category [syserr.errcat]

#### 19.5.2.1 类 error_category 概述 [syserr.errcat.overview]

类 `error_category` 用作基类，用于标识特定错误代码类别的源和编码。可从 `error_category` 派生类，以支持本国际标准定义之外的错误类别。此类类应按本小节规定的方式行为。[ _注_：`error_category` 对象按引用传递，若两个对象具有相同地址，则它们相等。这意味着使用自定义 `error_category` 类型的应用程序应为每种类型创建单个对象。— _注_结束 ]

```cpp
namespace std {
class error_category {
public:
  constexpr error_category() noexcept;
  virtual ~error_category();
  error_category(const error_category&) = delete;
  error_category& operator=(const error_category&) = delete;
  virtual const char* name() const noexcept = 0;
  virtual error_condition default_error_condition(int ev) const noexcept;
  virtual bool equivalent(int code, const error_condition& condition) const noexcept;
  virtual bool equivalent(const error_code& code, int condition) const noexcept;
  virtual string message(int ev) const = 0;

  bool operator==(const error_category& rhs) const noexcept;
  bool operator!=(const error_category& rhs) const noexcept;
  bool operator<(const error_category& rhs) const noexcept;
};

const error_category& generic_category() noexcept;
const error_category& system_category() noexcept;
}
```

#### 19.5.2.2 类 error_category 虚成员 [syserr.errcat.virtuals]

```cpp
virtual ~error_category();
```

- 效果：销毁类 `error_category` 的一个对象。

```cpp
virtual const char* name() const noexcept = 0;
```

- 返回：命名错误类别的字符串。

```cpp
virtual error_condition default_error_condition(int ev) const noexcept;
```

- 返回：`error_condition(ev, *this)`。

```cpp
virtual bool equivalent(int code, const error_condition& condition) const noexcept;
```

- 返回：`default_error_condition(code) == condition`。

```cpp
virtual bool equivalent(const error_code& code, int condition) const noexcept;
```

- 返回：`*this == code.category() && code.value() == condition`。

```cpp
virtual string message(int ev) const = 0;
```

- 返回：描述由 `ev` 表示的错误条件的字符串。

#### 19.5.2.3 类 error_category 非虚成员 [syserr.errcat.nonvirtuals]

§ 19.5.2.3

