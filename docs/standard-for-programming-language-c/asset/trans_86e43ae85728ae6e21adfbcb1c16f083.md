

| 常量 | 含义 |
| :--- | :--- |
| none | 文件类型尚未确定，或在尝试确定类型时发生错误。 |
| not_found | 伪类型，指示文件未找到。[ 注：在确定文件类型时，文件未找到不被视为错误。— 结束注 ] |
| regular | 普通文件 |
| directory | 目录文件 |
| symlink | 符号链接文件 |
| block | 块特殊文件 |
| character | 字符特殊文件 |
| fifo | FIFO 或管道文件 |
| socket | 套接字文件 |
| implementation-defined | 支持除上述 file_type 类型之外的文件系统文件类型的实现，应提供实现定义的 file_type 常量，以单独标识每种附加文件类型 |
| unknown | 文件存在但无法确定其类型 |

## 27.10.10.2 枚举类 copy_options [enum.copy_options]

枚举类类型 copy_options 是一种掩码类型（17.4.2.1.4），用于指定控制复制操作语义的掩码常量。这些常量按选项组指定，其含义列于表 123 中。常量 none 在每个选项组中显示，仅用于说明目的；实现应仅提供单一定义。为某个选项组传递多个常量调用库函数会导致未定义行为。

## 27.10.10.3 枚举类 perms [enum.perms]

枚举类类型 perms 是一种掩码类型（17.4.2.1.4），用于指定标识文件权限的掩码常量，其含义列于表 124 中。

## 27.10.10.4 枚举类 directory_options [enum.directory_options]

枚举类类型 directory_options 是一种掩码类型（17.4.2.1.4），用于指定标识目录遍历选项的掩码常量，其含义列于表 125 中。

## 27.10.11 类 file_status [class.file_status]

```
namespace std::filesystem {
class file_status {
public:
// constructors and destructor
// 27.10.11.1, constructors
explicit file_status(file_type ft = file_type::none,
perms prms = perms::unknown) noexcept;
file_status(const file_status&) noexcept = default;
file_status(file_status&&) noexcept = default;
~file_status();
// assignments:
file_status& operator=(const file_status&) noexcept = default;
file_status& operator=(file_status&&) noexcept = default;
```

### 表 123 — 枚举类 copy_options

| 控制 copy_file 函数对现有目标文件影响的选项组 |
| 常量 | 含义 |
| none | （默认）错误；文件已存在。 |
| skip_existing | 不覆盖现有文件，也不报告错误。 |
| overwrite_existing | 覆盖现有文件。 |
| update_existing | 如果现有文件比替换文件旧，则覆盖现有文件。 |

| 控制 copy 函数对子目录影响的选项组 |
| 常量 | 含义 |
| none | （默认）不复制子目录。 |
| recursive | 递归复制子目录及其内容。 |

| 控制 copy 函数对符号链接影响的选项组 |
| 常量 | 含义 |
| none | （默认）跟随符号链接。 |
| copy_symlinks | 将符号链接作为符号链接复制，而不是复制它们所指向的文件。 |
| skip_symlinks | 忽略符号链接。 |

| 控制 copy 函数选择复制形式的选项组 |
| 常量 | 含义 |
| none | （默认）复制内容。 |
| directories_only | 仅复制目录结构，不复制非目录文件。 |
| create_symlinks | 创建符号链接而不是文件副本。除非目标路径位于当前目录中，否则源路径应为绝对路径。 |
| create_hard_links | 创建硬链接而不是文件副本。 |

```
// 27.10.11.3, modifiers
void type(file_type ft) noexcept;
void permissions(perms prms) noexcept;

// 27.10.11.2, observers
file_type type() const noexcept;
perms permissions() const noexcept;
};
```

1 类型为 file_status 的对象存储有关文件类型和权限的信息。

## 27.10.11.1 file_status 构造函数

```
explicit file_status() noexcept;
```

- 1 后置条件：type() == file_type::none 且 permissions() == perms::unknown。

```
explicit file_status(file_type ft, perms prms = perms::unknown) noexcept;
```

- 2 后置条件：type() == ft 且 permissions() == prms。

## 27.10.11.2 file_status 观察者

```
file_type type() const noexcept;
```

返回：最近一次调用构造函数、operator= 或 type(file_type) 函数的后置条件中指定的 type() 的值。

```
perms permissions() const noexcept;
```

返回：最近一次调用构造函数、operator= 或 permissions(perms) 函数的后置条件中指定的 permissions() 的值。

### 表 124 — 枚举类 perms

| 名称 | 值（八进制） | POSIX 宏 | 定义或注释 |
| :--- | :--- | :--- | :--- |
| none | 0 | | 文件未设置任何权限。 |
| owner_read | 0400 | S_IRUSR | 所有者读取权限 |
| owner_write | 0200 | S_IWUSR | 所有者写入权限 |
| owner_exec | 0100 | S_IXUSR | 所有者执行/搜索权限 |
| owner_all | 0700 | S_IRWXU | 所有者读取、写入、执行/搜索；owner_read \| owner_write \| owner_exec |
| group_read | 040 | S_IRGRP | 组读取权限 |
| group_write | 020 | S_IWGRP | 组写入权限 |
| group_exec | 010 | S_IXGRP | 组执行/搜索权限 |
| group_all | 070 | S_IRWXG | 组读取、写入、执行/搜索；group_read \| group_write \| group_exec |
| others_read | 04 | S_IROTH | 其他用户读取权限 |
| others_write | 02 | S_IWOTH | 其他用户写入权限 |
| others_exec | 01 | S_IXOTH | 其他用户执行/搜索权限 |
| others_all | 07 | S_IRWXO | 其他用户读取、写入、执行/搜索；others_read \| others_write \| others_exec |
| all | 0777 | | owner_all \| group_all \| others_all |
| set_uid | 04000 | S_ISUID | 执行时设置用户 ID |
| set_gid | 02000 | S_ISGID | 执行时设置组 ID |
| sticky_bit | 01000 | S_ISVTX | 依赖于操作系统。 |
| mask | 07777 | | all \| set_uid \| set_gid \| sticky_bit |
| unknown | 0xFFFF | | 权限未知，例如在未指定权限的情况下创建 file_status 对象时。 |
| add_perms | 0x10000 | | permissions() 将按位或 perm 参数的权限位到文件的当前权限位。 |
| remove_perms | 0x20000 | | permissions() 将按位与 perm 参数的权限位的补码到文件的当前权限位。 |
| symlink_nofollow | 0x40000 | | permissions() 将更改符号链接的权限。 |

### 表 125 — 枚举类 directory_options

| 名称 | 含义 |
| :--- | :--- |
| none | （默认）跳过目录符号链接，权限被拒绝视为错误。 |
| follow_directory_symlink | 跟随而非跳过目录符号链接。 |
| skip_permission_denied | 跳过原本会导致权限被拒绝的目录。 |

## 27.10.11.3 file_status 修改器 [file_status.mods]

```
void type(file_type ft) noexcept;
```

- 1 后置条件：type() == ft。

```
void permissions(perms prms) noexcept;
```

- 2 后置条件：permissions() == prms。

## 27.10.12 类 directory_entry [class.directory_entry]

```
namespace std { namespace filesystem {
class directory_entry {
public:
// 27.10.12.1, constructors and destructor
explicit directory_entry(const path& p);
directory_entry() noexcept = default;
directory_entry(const directory_entry&) = default;
directory_entry(directory_entry&&) noexcept = default;
~directory_entry();

// assignments:
directory_entry& operator=(const directory_entry&) = default;
directory_entry& operator=(directory_entry&&) noexcept = default;

// 27.10.12.2, modifiers
void assign(const path& p);
void replace_filename(const path& p);

// 27.10.12.3, observers
const path& path() const noexcept;
operator const path&() const noexcept;
file_status status() const;
file_status status(error_code& ec) const noexcept;
file_status symlink_status() const;
file_status symlink_status(error_code& ec) const noexcept;

bool operator<(const directory_entry& rhs) const noexcept;
bool operator>(const directory_entry& rhs) const noexcept;
bool operator<=(const directory_entry& rhs) const noexcept;
bool operator>=(const directory_entry& rhs) const noexcept;
bool operator==(const directory_entry& rhs) const noexcept;
bool operator!=(const directory_entry& rhs) const noexcept;

private:
path pathobject; // exposition only
};
```

