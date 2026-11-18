

5 抛出：如 30.10.7 中所规定。

## 30.10.15.14 文件大小 [fs.op.file_size]

```
uintmax_t file_size(const path& p);
uintmax_t file_size(const path p, error_code& ec) noexcept;
```

1 返回：
(1.1) — 如果 exists(p) 为 false，则报告错误（30.10.7）。
(1.2) — 否则，如果 is_regular_file(p)，则 p 所解析的文件的字节大小，仿佛通过 POSIX stat() 获得的 POSIX stat 结构体成员 st_size 的值来确定。
(1.3) — 否则，结果由实现定义。
带有 ec 参数的签名在发生错误时返回 static_cast<uintmax_t>(-1)。

2 抛出：如 30.10.7 中所规定。

## 30.10.15.15 硬链接计数 [fs.op.hard_lk_ct]

```
uintmax_t hard_link_count(const path& p);
uintmax_t hard_link_count(const path& p, error_code& ec) noexcept;
```

1 返回：p 的硬链接数量。带有 ec 参数的签名在发生错误时返回 static_cast<uintmax_t>(-1)。
2 抛出：如 30.10.7 中所规定。

## 30.10.15.16 是否为块文件 [fs.op.is_block_file]

```
bool is_block_file(file_status s) noexcept;
```

1 返回：s.type() == file_type::block。

```
bool is_block_file(const path& p);
bool is_block_file(const path& p, error_code& ec) noexcept;
```

2 返回：分别为 is_block_file(status(p)) 或 is_block_file(status(p, ec))。带有 ec 参数的签名在发生错误时返回 false。
3 抛出：如 30.10.7 中所规定。

## 30.10.15.17 是否为字符文件 [fs.op.is_char_file]

```
bool is_character_file(file_status s) noexcept;
```

1 返回：s.type() == file_type::character。

```
bool is_character_file(const path& p);
bool is_character_file(const path& p, error_code& ec) noexcept;
```

2 返回：分别为 is_character_file(status(p)) 或 is_character_file(status(p, ec))。带有 ec 参数的签名在发生错误时返回 false。
3 抛出：如 30.10.7 中所规定。

## 30.10.15.18 是否为目录 [fs.op.is_directory]

```
bool is_directory(file_status s) noexcept;
```

1 返回：s.type() == file_type::directory。

```
bool is_directory(const path& p);
bool is_directory(const path& p, error_code& ec) noexcept;
```

返回：分别为 is_directory(status(p)) 或 is_directory(status(p, ec))。带有 ec 参数的签名在发生错误时返回 false。

抛出：如 30.10.7 中所规定。

## 30.10.15.19 是否为空 [fs.op.is_empty]

```
bool is_empty(const path& p);
bool is_empty(const path& p, error_code& ec) noexcept;
```

效果：

- (1) — 确定 file_status s，仿佛通过 status(p) 或 status(p, ec) 分别确定。
  - (1.1) — 对于带有 ec 参数的签名，如果发生错误则返回 false。
  - (1.2) — 否则，如果 is_directory(s)：
    - (1.3) — 创建变量 itr，仿佛通过 directory_iterator itr(p) 或 directory_iterator itr(p, ec) 分别创建。
      - (1.3.1) — 对于带有 ec 参数的签名，如果发生错误则返回 false。
      - (1.3.2) — 否则，返回 itr == directory_iterator()。
    - (1.4) — 否则：
      - (1.4.1) — 确定 uintmax_t sz，仿佛通过 file_size(p) 或 file_size(p, ec) 分别确定。
      - (1.4.2) — 对于带有 ec 参数的签名，如果发生错误则返回 false。
      - (1.4.3) — 否则，返回 sz == 0。

2 抛出：如 30.10.7 中所规定。

## 30.10.15.20 是否为 FIFO [fs.op.is_fifo]

```
bool is_fifo(file_status s) noexcept;
```

1 返回：s.type() == file_type::fifo。

```
bool is_fifo(const path& p);
bool is_fifo(const path& p, error_code& ec) noexcept;
```

2 返回：分别为 is_fifo(status(p)) 或 is_fifo(status(p, ec))。带有 ec 参数的签名在发生错误时返回 false。
3 抛出：如 30.10.7 中所规定。

## 30.10.15.21 是否为其他 [fs.op.is_other]

```
bool is_other(file_status s) noexcept;
```

1 返回：exists(s) && !is_regular_file(s) && !is_directory(s) && !is_symlink(s)。

```
bool is_other(const path& p);
bool is_other(const path& p, error_code& ec) noexcept;
```

2 返回：分别为 is_other(status(p)) 或 is_other(status(p, ec))。带有 ec 参数的签名在发生错误时返回 false。
3 抛出：如 30.10.7 中所规定。

## 30.10.15.22 是否为常规文件 [fs.op.is_regular_file]

```
bool is_regular_file(file_status s) noexcept;
```

1 返回：s.type() == file_type::regular。

```
bool is_regular_file(const path& p);
```

2 返回：is_regular_file(status(p))。

3 抛出：如果 status(p) 会抛出 filesystem_error，则抛出 filesystem_error。

```
bool is_regular_file(const path& p, error_code& ec) noexcept;
```

4 效果：仿佛通过 status(p, ec) 设置 ec。[注：file_type::none 和 file_type::unknown 情况会将 ec 设置为错误。要区分各种情况，请直接调用 status 函数。— 结束注]

5 返回：is_regular_file(status(p, ec))。如果发生错误则返回 false。

## 30.10.15.23 是否为套接字 [fs.op.is_socket]

```
bool is_socket(file_status s) noexcept;
```

1 返回：s.type() == file_type::socket。

```
bool is_socket(const path& p);
```

```
bool is_socket(const path& p, error_code& ec) noexcept;
```

2 返回：分别为 is_socket(status(p)) 或 is_socket(status(p, ec))。带有 ec 参数的签名在发生错误时返回 false。
3 抛出：如 30.10.7 中所规定。

## 30.10.15.24 是否为符号链接 [fs.op.is_symlink]

```
bool is_symlink(file_status s) noexcept;
```

1 返回：s.type() == file_type::symlink。

```
bool is_symlink(const path& p);
```

```
bool is_symlink(const path& p, error_code& ec) noexcept;
```

2 返回：分别为 is_symlink(symlink_status(p)) 或 is_symlink(symlink_status(p, ec))。带有 ec 参数的签名在发生错误时返回 false。
3 抛出：如 30.10.7 中所规定。

## 30.10.15.25 最后写入时间 [fs.op.last_write_time]

```
file_time_type last_write_time(const path& p);
```

```
file_time_type last_write_time(const path& p, error_code& ec) noexcept;
```

1 返回：p 的最后数据修改时间，仿佛通过 POSIX stat() 获得的 POSIX stat 结构体成员 st_mtime 的值来确定。带有 ec 参数的签名在发生错误时返回 file_time_type::min()。

2 抛出：如 30.10.7 中所规定。

```
void last_write_time(const path& p, file_time_type new_time);
```

```
void last_write_time(const path& p, file_time_type new_time, error_code& ec) noexcept;
```

3 效果：将 p 所解析的文件的最后数据修改时间设置为 new_time，仿佛通过 POSIX futimens()。

4 抛出：如 30.10.7 中所规定。

5 [注：未指定 last_write_time(p) == new_time 的后条件，因为对于时间粒度较粗的文件系统可能不成立。— 结束注]

## 30.10.15.26 权限 [fs.op.permissions]

```
void permissions(const path& p, perms prms, perm_options opts=perm_options::replace);
void permissions(const path& p, perms prms, error_code& ec) noexcept;
void permissions(const path& p, perms prms, perm_options opts, error_code& ec);
```

1 要求：opts 中必须恰好存在 perm_options 常量 replace、add 或 remove 之一。
2 备注：第二个签名表现得仿佛它有一个额外的 perm_options opts 参数，其值为 perm_options::replace。
3 效果：将 opts 指定的操作应用于 p 所解析的文件，或者如果 p 是符号链接且 opts 中设置了 perm_options::no_follow，则应用于文件 p 本身。该操作仿佛通过 POSIX fchmodat() 应用。
4 [注：概念上权限被视为位，但实际实现可能使用其他机制。— 结束注]
5 抛出：如 30.10.7 中所规定。

## 30.10.15.27 最近路径 [fs.op.proximate]

```
path proximate(const path& p, error_code& ec);
```

1 返回：proximate(p, current_path(), ec)。
2 抛出：如 30.10.7 中所规定。

```
path proximate(const path& p, const path& base = current_path());
path proximate(const path& p, const path& base, error_code& ec);
```

3 返回：对于第一种形式：
  - weakly_canonical(p).lexically_proximate(weakly_canonical(base));
  对于第二种形式：
  - weakly_canonical(p, ec).lexically_proximate(weakly_canonical(base, ec));
  - 或在第一个错误发生时返回 path()（如果有的话）。
4 抛出：如 30.10.7 中所规定。

## 30.10.15.28 读取符号链接 [fs.op.read_symlink]

```
path read_symlink(const path& p);
path read_symlink(const path& p, error_code& ec);
```

1 返回：如果 p 解析为符号链接，则返回包含该符号链接内容的 path 对象。带有 ec 参数的签名在发生错误时返回 path()。
2 抛出：如 30.10.7 中所规定。[注：如果 p 不解析为符号链接，则为错误。— 结束注]

## 30.10.15.29 相对路径 [fs.op.relative]

```
path relative(const path& p, error_code& ec);
```

1 返回：relative(p, current_path(), ec)。
2 抛出：如 30.10.7 中所规定。

