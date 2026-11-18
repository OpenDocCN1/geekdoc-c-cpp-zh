# 19.4 Error numbers [errno]

The header <cerrno> is described in Table 43. Its contents are the same as the POSIX header <errno.h>, except that errno shall be defined as a macro. [Note: The intent is to remain in close alignment with the POSIX standard. — end note] A separate errno value shall be provided for each thread.

Table 43 — Header <cerrno> synopsis

| Type | Name | Name | Name | Name | Name |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Macros: | ECONNREFUSED | EIO | ENOENT | ENOTEMMPTY | ERANGE |
| E2BIG | ECONNRESET | EISCONN | ENOENT | ENOTRECOVERABLE | EROFS |
| EACCES | EDEADLK | EISDIR | ENOEXEC | ENOTSOCK | ESPIPE |
| EADDRINUSE | EDESTADDRREQ | ELOOP | ENOLCK | ENOTSUCK | ESRCH |
| EADDRNOTAVAIL | EDOM | EMFILE | ENOLINK | ENOTTY | ETIME |
| EAFNOSUPPORT | EEXIST | EMLINK | ENOMEM | ENXIO | ETIMEDOUT |
| EAGAIN | EFAULT | EMSGSIZE | ENOSMSG | EOPNOTSUPP | ETXTBSY |
| EALREADY | EFBIG | ENAMETOOLONG | ENOTROOOT | EOVERFLOW | EWOULDBLOCK |
| EBADF | EHOSTUNREACH | ENETDOWN | ENOSPC | EOWNERDEAD | EXDEV |
| EBADMSG | EIDRM | ENETRESET | ENOSR | EPERM | errno |
| EBUSY | EILSEQ | ENETUNREACH | ENOSTR | EPIPE | |
| ECANCELED | EINPROGRESS | EFILE | ENOSYS | EPROTO | |
| ECHILD | EINTR | ENOBUFS | ENOTCONN | EPROTONOSUPPORT | |
| ECONNABORTED | EINVAL | ENODATA | ENOTDIR | EPROTOTYPE | |

# 19.5 System error support [syserr]

This subclause describes components that the standard library and C++ programs may use to report error conditions originating from the operating system or other low-level application program interfaces.

Components described in this subclause shall not change the value of errno (19.4). Implementations should leave the error states provided by other libraries unchanged.

# Header <system_error> synopsis

```
namespace std {
class error_category;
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
```