```
template <class InputIterator>
path u8path(InputIterator first, InputIterator last);
// 30.10.9, filesystem errors
class filesystem_error;
```

```
// 30.10.12, directory entries
class directory_entry;
// 30.10.13, directory iterators
class directory_iterator;
```

```
// 30.10.13, range access for directory iterators
directory_iterator begin(directory_iterator iter) noexcept;
directory_iterator end(const directory_iterator&) noexcept;
directory_iterator end(directory_iterator&) noexcept;
```

```
// 30.10.14, recursive directory iterators
class recursive_directory_iterator;
```

```
// 30.10.14.2, range access for recursive directory iterators
recursive_directory_iterator begin(recursive_directory_iterator iter) noexcept;
recursive_directory_iterator end(const recursive_directory_iterator&) noexcept;
recursive_directory_iterator end(recursive_directory_iterator&) noexcept;
```

```
// 30.10.11, file status
class file_status;
struct space_info {
    uintmax_t capacity;
    uintmax_t free;
    uintmax_t available;
};
```

```
// 30.10.10, enumerations
enum class file_type;
enum class perms;
enum class perm_options;
enum class copy_options;
enum class directory_options;
using file_time_type = chrono::time_point<trivial-clock>;
```

```
// 30.10.15, filesystem operations
path absolute(const path& p);
path absolute(const path& p, error_code& ec);
path canonical(const path& p, const path& base = current_path());
path canonical(const path& p, error_code& ec);
path canonical(const path& p, const path& base, error_code& ec);
void copy(const path& from, const path& to);
void copy(const path& from, const path& to, error_code& ec) noexcept;
void copy(const path& from, const path& to, copy_options options);
void copy(const path& from, const path& to, copy_options options,
    error_code& ec) noexcept;
```