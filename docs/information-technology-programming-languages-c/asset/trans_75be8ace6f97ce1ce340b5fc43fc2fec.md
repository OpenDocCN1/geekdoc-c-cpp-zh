

```cpp
void replace_filename(const path& p, error_code& ec);
void refresh();
void refresh(error_code& ec) noexcept;
```

```
// 30.10.12.3, observers
```

```cpp
const path& path() const noexcept;
operator const path&() const noexcept;
bool exists() const;
bool exists(error_code& ec) const noexcept;
bool is_block_file() const;
bool is_block_file(error_code& ec) const noexcept;
bool is_character_file() const;
bool is_character_file(error_code& ec) const noexcept;
bool is_directory() const;
bool is_directory(error_code& ec) const noexcept;
bool is_fifo() const;
bool is_fifo(error_code& ec) const noexcept;
bool is_other() const;
bool is_other(error_code& ec) const noexcept;
bool is_regular_file() const;
bool is_regular_file(error_code& ec) const noexcept;
bool is_socket() const;
bool is_socket(error_code& ec) const noexcept;
bool is_symlink() const;
bool is_symlink(error_code& ec) const noexcept;
uintmax_t file_size() const;
uintmax_t file_size(error_code& ec) const noexcept;
uintmax_t hard_link_count() const;
uintmax_t hard_link_count(error_code& ec) const noexcept;
file_time_type last_write_time() const;
file_time_type last_write_time(error_code& ec) const noexcept;
file_status status() const;
file_status status(error_code& ec) const noexcept;
file_status symlink_status() const;
file_status symlink_status(error_code& ec) const noexcept;
```

```cpp
bool operator<(const directory_entry& rhs) const noexcept;
bool operator<=(const directory_entry& rhs) const noexcept;
bool operator==(const directory_entry& rhs) const noexcept;
bool operator>(const directory_entry& rhs) const noexcept;
bool operator>=(const directory_entry& rhs) const noexcept;
```

```cpp
private:
    path pathobj;          // exposition only
    friend class directory_iterator; // exposition only
};
```

directory_entry 对象存储一个 path 对象，并可能存储硬链接计数、状态、符号链接状态、文件大小和最后写入时间等文件属性的其他对象。

实现应在目录迭代期间存储此类其他文件属性，前提是它们的值可用，并且存储这些值将允许实现消除由 directory_entry 观察器函数（30.10.15）进行的文件系统访问。此类存储的文件属性值被称为缓存。

> [ 注：出于说明目的，类 directory_iterator（30.10.11.3）在上文显示为类 directory_entry 的友元。友元关系允许 directory_iterator 实现将已可用的属性值直接缓存到 directory_entry 对象中，而无需调用 refresh() 的开销。—— 结束注 ]

```
[ Example:
using namespace std::filesystem;
// use possibly cached last write time to minimize disk accesses
for (auto& x : directory_iterator(".")) {
    std::cout << x.path() << " " << x.last_write_time() << std::endl;
}
// call refresh() to refresh a stale cache
for (auto& x : directory_iterator(".")) {
    lengthy_function(x.path()); // cache becomes stale
    x.refresh();
    std::cout << x.path() << " " << x.last_write_time() << std::endl;
}
— end example ]
```

在不缓存最后写入时间的实现中，两个循环都会导致对 std::filesystem::last_write_time 函数的一次可能代价高昂的调用。在缓存最后写入时间的实现中，第一个循环将使用缓存值，因此不会导致对 std::filesystem::last_write_time 函数的一次可能代价高昂的调用。该代码可移植到任何实现，无论其是否采用缓存。—— 结束示例 ]

## 30.10.12.1 directory_entry 构造函数

```cpp
explicit directory_entry(const path& p);
directory_entry(const path& p, error_code& ec);
```

- 1. 效果：构造一个 directory_entry 类型的对象，然后分别调用 refresh() 或 refresh(ec)。
- 2. 后置条件：如果未发生错误，则 path() == p；否则 path() == std::filesystem::path()。
- 3. 抛出：如 30.10.7 中所述。

## 30.10.12.2 directory_entry 修改器

```cpp
void assign(const path& p);
void assign(const path& p, error_code& ec);
```

- 1. 效果：等效于 pathobject = p，然后分别调用 refresh() 或 refresh(ec)。如果发生错误，任何缓存属性的值均未指定。
- 2. 抛出：如 30.10.7 中所述。

```cpp
void replace_filename(const path& p);
void replace_filename(const path& p, error_code& ec);
```

- 3. 效果：等效于 pathobject.replace_filename(p)，然后分别调用 refresh() 或 refresh(ec)。如果发生错误，任何缓存属性的值均未指定。
- 抛出：如 30.10.7 中所述。

```cpp
void refresh();
void refresh(error_code& ec) noexcept;
```

- 4. 效果：存储 p 所解析文件的任何缓存属性的当前值。如果发生错误，则报告错误（30.10.7），并且任何缓存属性的值均未指定。
  抛出：如 30.10.7 中所述。

> [ 注：directory_iterator（30.10.13）的实现被禁止直接或间接调用 refresh 函数，因为它必须访问外部文件系统，而缓存的目标是避免不必要的文件系统访问。—— 结束注 ]

## 30.10.12.3 directory_entry 观察器 [fs.dir.entry.obs]

下文所述 directory_entry 观察器的 Returns: 元素中的非限定函数名称是指 std::filesystem 命名空间的成员。

```cpp
const path& path() const noexcept;
operator const path&() const noexcept;
```

返回：pathobject。

```cpp
bool exists() const;
bool exists(error_code& ec) const noexcept;
```

返回：分别是 exists(this->status()) 或 exists(this->status(ec))。

抛出：如 30.10.7 中所述。

```cpp
bool is_block_file() const;
bool is_block_file(error_code& ec) const noexcept;
```

返回：分别是 is_block_file(this->status()) 或 is_block_file(this->status(ec))。

抛出：如 30.10.7 中所述。

```cpp
bool is_character_file() const;
bool is_character_file(error_code& ec) const noexcept;
```

返回：分别是 is_character_file(this->status()) 或 is_character_file(this->status(ec))。

抛出：如 30.10.7 中所述。

```cpp
bool is_directory() const;
bool is_directory(error_code& ec) const noexcept;
```

返回：分别是 is_directory(this->status()) 或 is_directory(this->status(ec))。

抛出：如 30.10.7 中所述。

```cpp
bool is_fifo() const;
bool is_fifo(error_code& ec) const noexcept;
```

返回：分别是 is_fifo(this->status()) 或 is_fifo(this->status(ec))。

抛出：如 30.10.7 中所述。

```cpp
bool is_other() const;
bool is_other(error_code& ec) const noexcept;
```

返回：分别是 is_other(this->status()) 或 is_other(this->status(ec))。

抛出：如 30.10.7 中所述。

```cpp
bool is_regular_file() const;
bool is_regular_file(error_code& ec) const noexcept;
```

返回：分别是 is_regular_file(this->status()) 或 is_regular_file(this->status(ec))。

抛出：如 30.10.7 中所述。

```cpp
bool is_socket() const;
bool is_socket(error_code& ec) const noexcept;
```

返回：分别是 is_socket(this->status()) 或 is_socket(this->status(ec))。

抛出：如 30.10.7 中所述。

```cpp
bool is_symlink() const;
bool is_symlink(error_code& ec) const noexcept;
```

返回：分别是 is_symlink(this->symlink_status()) 或 is_symlink(this->symlink_status(ec))。

抛出：如 30.10.7 中所述。

```cpp
uintmax_t file_size() const;
uintmax_t file_size(error_code& ec) const noexcept;
```

返回：如果已缓存，则为文件大小属性值。否则，分别为 file_size(path()) 或 file_size(path(), ec)。

抛出：如 30.10.7 中所述。

```cpp
uintmax_t hard_link_count() const;
uintmax_t hard_link_count(error_code& ec) const noexcept;
```

返回：如果已缓存，则为硬链接计数属性值。否则，分别为 hard_link_count(path()) 或 hard_link_count(path(), ec)。

抛出：如 30.10.7 中所述。

```cpp
file_time_type last_write_time() const;
file_time_type last_write_time(error_code& ec) const noexcept;
```

返回：如果已缓存，则为最后写入时间属性值。否则，分别为 last_write_time(path()) 或 last_write_time(path(), ec)。

抛出：如 30.10.7 中所述。

```cpp
file_status status() const;
file_status status(error_code& ec) const noexcept;
```

返回：如果已缓存，则为状态属性值。否则，分别为 status(path()) 或 status(path(), ec)。

抛出：如 30.10.7 中所述。

```cpp
file_status symlink_status() const;
file_status symlink_status(error_code& ec) const noexcept;
```

返回：如果已缓存，则为符号链接状态属性值。否则，分别为 symlink_status(path()) 或 symlink_status(path(), ec)。

抛出：如 30.10.7 中所述。

```cpp
bool operator==(const directory_entry& rhs) const noexcept;
```

返回：pathobject == rhs.pathobject。

```cpp
bool operator!=(const directory_entry& rhs) const noexcept;
```

返回：pathobject != rhs.pathobject。

