

is_directory(f) &&
((options & copy_options::recursive) != copy_options::none ||
options == copy_options::none)
然后：

- 如果 !exists(t)，则 create_directory(to, from)。
- 然后，遍历 from 中的文件，仿佛通过 for (const directory_entry& x : directory_iterator(from))，并且对每次迭代
  copy(x_path(), to/x_path().filename(), options | copy_options::unspecified)
- 否则，对于带有参数 ec 的签名，ec.clear()。
- 否则，无效果。

抛出：如 27.10.7 中所规定。

备注：对于带有参数 ec 的签名，实现所调用的任何库函数（如果适用）都应具有 error_code 参数。

示例：给定此目录结构：

```
/dir1
file1
file2
dir2
file3
```

调用 copy("/dir1", "/dir3") 将产生以下结果：

```
/dir1
file1
file2
dir2
file3
/dir3
file1
file2
```

或者，调用 copy("/dir1", "/dir3", copy_options::recursive) 将产生以下结果：

```
/dir1
file1
file2
dir2
file3
/dir3
file1
file2
dir2
file3
```

— 示例结束

## 27.10.15.4 复制文件 [fs.op.copy_file]

```
bool copy_file(const path& from, const path& to);
bool copy_file(const path& from, const path& to, error_code& ec) noexcept;
```

返回：分别为 copy_file(from, to, copy_options::none) 或 copy_file(from, to, copy_options::none, ec)。

抛出：如 27.10.7 中所规定。

```cpp
bool copy_file(const path& from, const path& to, copy_options options);
bool copy_file(const path& from, const path& to, copy_options options,
               error_code& ec) noexcept;
```

要求：options 中最多包含每个 copy_options 选项组（27.10.10.2）中的一个常量。

效果：如下：

- 如果以下情况之一成立，则按 27.10.7 中规定报告文件已存在错误：
  - `is_regular_file(from)`，或
  - `exists(to) && is_regular_file(to)`，或
  - `exists(to) && equivalent(from, to)`，或
  - `exists(to) && options & (copy_options::skip_existing | copy_options::overwrite_existing | copy_options::update_existing) == copy_options::none`。
- 否则，如果满足以下条件之一，则将 from 解析到的文件的内容和属性复制到 to 解析到的文件：
  - `!exists(to)`，或
  - `exists(to) && (options & copy_options::overwrite_existing) != copy_options::none`，或
  - `exists(to) && (options & copy_options::update_existing) != copy_options::none` 且 from 比 to 更新，其判定仿佛通过使用 last_write_time 函数（27.10.15.25）。
- 否则，无效果。

返回：如果文件被复制且无错误，则为 true，否则为 false。带有参数 ec 的签名在发生错误时返回 false。

抛出：如 27.10.7 中所规定。

复杂度：最多调用一次 status(to)（直接或间接）。

## 27.10.15.5 复制符号链接

```cpp
void copy_symlink(const path& existing_symlink, const path& new_symlink);
void copy_symlink(const path& existing_symlink, const path& new_symlink,
                  error_code& ec) noexcept;
```

效果：分别等同于 function(read_symlink(existing_symlink), new_symlink) 或 function(read_symlink(existing_symlink, ec), new_symlink, ec)，其中 function 根据情况为 create_symlink 或 create_directory_symlink。

抛出：如 27.10.7 中所规定。

## 27.10.15.6 创建目录

```cpp
bool create_directories(const path& p);
bool create_directories(const path& p, error_code& ec) noexcept;
```

效果：通过为 p 中不存在的任何元素调用 create_directory() 来建立后置条件。

后置条件：is_directory(p)。

返回：如果创建了新目录，则为 true，否则为 false。带有参数 ec 的签名在发生错误时返回 false。

抛出：如 27.10.7 中所规定。

复杂度：O(n)，其中 n 是 p 中不存在的元素的数量。

## 27.10.15.7 创建目录 [fs.op.create_directory]

```
bool create_directory(const path& p);
bool create_directory(const path& p, error_code& ec) noexcept;
```

- 1 效果：通过尝试创建 p 解析到的目录来建立后置条件，仿佛通过 POSIX mkdir() 且第二个参数为 static_cast<int>(perms::all)。因为 p 解析到一个已存在的目录而导致的创建失败不应被视为错误。
- 2 后置条件：is_directory(p)。
- 3 返回：如果创建了新目录，则为 true，否则为 false。带有参数 ec 的签名在发生错误时返回 false。
- 4 抛出：如 27.10.7 中所规定。

```
bool create_directory(const path& p, const path& existing_p);
bool create_directory(const path& p, const path& existing_p, error_code& ec) noexcept;
```

- 5 效果：通过尝试创建 p 解析到的目录来建立后置条件，其属性从目录 existing_p 复制。复制的属性集取决于操作系统。因为 p 解析到一个已存在的目录而导致的创建失败不应被视为错误。[注：对于基于 POSIX 的操作系统，属性是通过原生 API stat(existing_p.c_str(), &attributes_stat) 然后是 mkdir(p.c_str(), attributes_stat.st_mode) 复制的。对于基于 Windows 的操作系统，属性是通过原生 API CreateDirectoryExW(existing_p.c_str(), p.c_str(), 0) 复制的。— 结束注]
- 6 后置条件：is_directory(p)。
- 7 返回：如果创建了新目录，则为 true，否则为 false。带有参数 ec 的签名在发生错误时返回 false。
- 8 抛出：如 27.10.7 中所规定。

## 27.10.15.8 创建目录符号链接 [fs.op.create_dir_symlink]

```
void create_directory_symlink(const path& to, const path& new_symlink);
void create_directory_symlink(const path& to, const path& new_symlink,
error_code& ec) noexcept;
```

- 1 效果：建立后置条件，仿佛通过 POSIX symlink()。
- 2 后置条件：new_symlink 解析到一个包含 to 的未指定表示的符号链接文件。
- 3 抛出：如 27.10.7 中所规定。
- 4 [注：某些操作系统要求符号链接创建标识该链接指向一个目录。可移植代码应使用 create_directory_symlink() 创建目录符号链接，而不是 create_symlink() — 结束注]
- 5 [注：某些操作系统根本不支持符号链接或仅为常规文件支持符号链接。某些文件系统（如 FAT 文件系统）无论操作系统如何都不支持符号链接。— 结束注]

## 27.10.15.9 创建硬链接 [fs.op.create_hard_link]

```
void create_hard_link(const path& to, const path& new_hard_link);
void create_hard_link(const path& to, const path& new_hard_link,
                      error_code& ec) noexcept;
```

- 1 效果：建立后置条件，仿佛通过 POSIX link()。
- 2 后置条件：
  - (2.1) exists(to) && exists(new_hard_link) && equivalent(to, new_hard_link)
  - (2.2) to 解析到的文件或目录的内容保持不变。
- 3 抛出：如 27.10.7 中所规定。
- 4 [注：某些操作系统根本不支持硬链接或仅为常规文件支持硬链接。某些文件系统（如 FAT 文件系统）无论操作系统如何都不支持硬链接。某些文件系统限制每个文件的链接数量。— 结束注]

## 27.10.15.10 创建符号链接

```
void create_symlink(const path& to, const path& new_symlink);
void create_symlink(const path& to, const path& new_symlink,
                    error_code& ec) noexcept;
```

- 1 效果：建立后置条件，仿佛通过 POSIX symlink()。
- 2 后置条件：new_symlink 解析到一个包含 to 的未指定表示的符号链接文件。
- 3 抛出：如 27.10.7 中所规定。
- 4 [注：某些操作系统根本不支持符号链接或仅为常规文件支持符号链接。某些文件系统（如 FAT 文件系统）无论操作系统如何都不支持符号链接。— 结束注]

## 27.10.15.11 当前路径

```
path current_path();
path current_path(error_code& ec);
```

- 1 返回：当前工作目录的绝对路径，仿佛通过 POSIX getcwd() 获得。带有参数 ec 的签名在发生错误时返回 path()。
- 2 抛出：如 27.10.7 中所规定。
- 3 备注：当前工作目录是与进程关联的目录，用作相对路径名解析的起始位置。
- 4 [注：选择 current_path() 名称是为了强调返回值是一个路径，而不仅仅是一个目录名。— 结束注]
- 5 [注：许多操作系统返回的当前路径是一个危险的全局变量。它可能会被第三方或系统库函数，或另一个线程意外更改。— 结束注]

```
void current_path(const path& p);
void current_path(const path& p, error_code& ec) noexcept;
```

- 6 效果：建立后置条件，仿佛通过 POSIX chdir()。
- 7 后置条件：equivalent(p, current_path())。
- 8 抛出：如 27.10.7 中所规定。

