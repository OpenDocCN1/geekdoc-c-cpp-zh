
5 Throws: As specified in 30.10.7.

## 30.10.15.14 File size [fs.op.file_size]

```
uintmax_t file_size(const path& p);
uintmax_t file_size(const path p, error_code& ec) noexcept;
```

1 Returns:
(1.1) — If exists(p) is false, an error is reported (30.10.7).
(1.2) — Otherwise, if is_regular_file(p), the size in bytes of the file p resolves to, determined as if by the value of the POSIX stat structure member st_size obtained as if by POSIX stat().
(1.3) — Otherwise, the result is implementation-defined.
The signature with argument ec returns static_cast<uintmax_t>(-1) if an error occurs.

2 Throws: As specified in 30.10.7.

## 30.10.15.15 Hard link count [fs.op.hard_lk_ct]

```
uintmax_t hard_link_count(const path& p);
uintmax_t hard_link_count(const path& p, error_code& ec) noexcept;
```

1 Returns: The number of hard links for p. The signature with argument ec returns static_cast<uintmax_t>(-1) if an error occurs.
2 Throws: As specified in 30.10.7.

## 30.10.15.16 Is block file [fs.op.is_block_file]

```
bool is_block_file(file_status s) noexcept;
```

1 Returns: s.type() == file_type::block.

```
bool is_block_file(const path& p);
bool is_block_file(const path& p, error_code& ec) noexcept;
```

2 Returns: is_block_file(status(p)) or is_block_file(status(p, ec)), respectively. The signature with argument ec returns false if an error occurs.
3 Throws: As specified in 30.10.7.

## 30.10.15.17 Is character file [fs.op.is_char_file]

```
bool is_character_file(file_status s) noexcept;
```

1 Returns: s.type() == file_type::character.

```
bool is_character_file(const path& p);
bool is_character_file(const path& p, error_code& ec) noexcept;
```

2 Returns: is_character_file(status(p)) or is_character_file(status(p, ec)), respectively. The signature with argument ec returns false if an error occurs.
3 Throws: As specified in 30.10.7.

## 30.10.15.18 Is directory [fs.op.is_directory]

```
bool is_directory(file_status s) noexcept;
```

1 Returns: s.type() == file_type::directory.

```
bool is_directory(const path& p);
bool is_directory(const path& p, error_code& ec) noexcept;
```

Returns: is_directory(status(p)) or is_directory(status(p, ec)), respectively. The signature with argument ec returns false if an error occurs.

Throws: As specified in 30.10.7.

## 30.10.15.19 Is empty [fs.op.is_empty]

```
bool is_empty(const path& p);
bool is_empty(const path& p, error_code& ec) noexcept;
```

Effects:

- (1) — Determine file_status s, as if by status(p) or status(p, ec), respectively.
  - (1.1) — For the signature with argument ec, return false if an error occurred.
  - (1.2) — Otherwise, if is_directory(s):
    - (1.3) — Create a variable itr, as if by directory_iterator itr(p) or directory_iterator itr(p, ec), respectively.
      - (1.3.1) — For the signature with argument ec, return false if an error occurred.
      - (1.3.2) — Otherwise, return itr == directory_iterator().
    - (1.4) — Otherwise:
      - (1.4.1) — Determine uintmax_t sz, as if by file_size(p) or file_size(p, ec), respectively.
      - (1.4.2) — For the signature with argument ec, return false if an error occurred.
      - (1.4.3) — Otherwise, return sz == 0.

2 Throws: As specified in 30.10.7.

## 30.10.15.20 Is fifo [fs.op.is_fifo]

```
bool is_fifo(file_status s) noexcept;
```

1 Returns: s.type() == file_type::fifo.

```
bool is_fifo(const path& p);
bool is_fifo(const path& p, error_code& ec) noexcept;
```

2 Returns: is_fifo(status(p)) or is_fifo(status(p, ec)), respectively. The signature with argument ec returns false if an error occurs.

3 Throws: As specified in 30.10.7.

## 30.10.15.21 Is other [fs.op.is_other]

```
bool is_other(file_status s) noexcept;
```

1 Returns: exists(s) && !is_regular_file(s) && !is_directory(s) && !is_symlink(s).

```
bool is_other(const path& p);
bool is_other(const path& p, error_code& ec) noexcept;
```

2 Returns: is_other(status(p)) or is_other(status(p, ec)), respectively. The signature with argument ec returns false if an error occurs.

3 Throws: As specified in 30.10.7.

## 30.10.15.22 Is regular file [fs.op.is_regular_file]

```
bool is_regular_file(file_status s) noexcept;
```

1 Returns: s.type() == file_type::regular.

```
bool is_regular_file(const path& p);
```

2 Returns: is_regular_file(status(p)).

3 Throws: filesystem_error if status(p) would throw filesystem_error.

```
bool is_regular_file(const path& p, error_code& ec) noexcept;
```

4 Effects: Sets ec as if by status(p, ec). [Note: file_type::none and file_type::unknown cases set ec to error. To distinguish between cases, call the status function directly. — end note]

5 Returns: is_regular_file(status(p, ec)). Returns false if an error occurs.

## 30.10.15.23 Is socket [fs.op.is_socket]

```
bool is_socket(file_status s) noexcept;
```

1 Returns: s.type() == file_type::socket.

```
bool is_socket(const path& p);
```

```
bool is_socket(const path& p, error_code& ec) noexcept;
```

2 Returns: is_socket(status(p)) or is_socket(status(p, ec)), respectively. The signature with argument ec returns false if an error occurs.

3 Throws: As specified in 30.10.7.

## 30.10.15.24 Is symlink [fs.op.is_symlink]

```
bool is_symlink(file_status s) noexcept;
```

1 Returns: s.type() == file_type::symlink.

```
bool is_symlink(const path& p);
```

```
bool is_symlink(const path& p, error_code& ec) noexcept;
```

2 Returns: is_symlink(symlink_status(p)) or is_symlink(symlink_status(p, ec)), respectively. The signature with argument ec returns false if an error occurs.

3 Throws: As specified in 30.10.7.

## 30.10.15.25 Last write time [fs.op.last_write_time]

```
file_time_type last_write_time(const path& p);
```

```
file_time_type last_write_time(const path& p, error_code& ec) noexcept;
```

1 Returns: The time of last data modification of p, determined as if by the value of the POSIX stat structure member st_mtime obtained as if by POSIX stat(). The signature with argument ec returns file_time_type::min() if an error occurs.

2 Throws: As specified in 30.10.7.

```
void last_write_time(const path& p, file_time_type new_time);
```

```
void last_write_time(const path& p, file_time_type new_time, error_code& ec) noexcept;
```

3 Effects: Sets the time of last data modification of the file resolved to by p to new_time, as if by POSIX futimens().

4 Throws: As specified in 30.10.7.

5 [Note: A postcondition of last_write_time(p) == new_time is not specified since it might not hold for file systems with coarse time granularity. — end note]

## 30.10.15.26 Permissions [fs.op.permissions]

```
void permissions(const path& p, perms prms, perm_options opts=perm_options::replace);
void permissions(const path& p, perms prms, error_code& ec) noexcept;
void permissions(const path& p, perms prms, perm_options opts, error_code& ec);
```

1 Requires: Exactly one of the perm_options constants replace, add, or remove is present in opts.
2 Remarks: The second signature behaves as if it had an additional parameter perm_options opts with an argument of perm_options::replace.
3 Effects: Applies the action specified by opts to the file p resolves to, or to file p itself if p is a symbolic link and perm_options::no_follow is set in opts. The action is applied as if by POSIX fchmodat().
4 [Note: Conceptually permissions are viewed as bits, but the actual implementation may use some other mechanism. — end note]
5 Throws: As specified in 30.10.7.

## 30.10.15.27 Proximate [fs.op.proximate]

```
path proximate(const path& p, error_code& ec);
```

1 Returns: proximate(p, current_path(), ec).
2 Throws: As specified in 30.10.7.

```
path proximate(const path& p, const path& base = current_path());
path proximate(const path& p, const path& base, error_code& ec);
```

3 Returns: For the first form:
  - weakly_canonical(p).lexically_proximate(weakly_canonical(base));
  For the second form:
  - weakly_canonical(p, ec).lexically_proximate(weakly_canonical(base, ec));
  - or path() at the first error occurrence, if any.
4 Throws: As specified in 30.10.7.

## 30.10.15.28 Read symlink [fs.op.read_symlink]

```
path read_symlink(const path& p);
path read_symlink(const path& p, error_code& ec);
```

1 Returns: If p resolves to a symbolic link, a path object containing the contents of that symbolic link. The signature with argument ec returns path() if an error occurs.
2 Throws: As specified in 30.10.7. [Note: It is an error if p does not resolve to a symbolic link. — end note]

## 30.10.15.29 Relative [fs.op.relative]

```
path relative(const path& p, error_code& ec);
```

1 Returns: relative(p, current_path(), ec).
2 Throws: As specified in 30.10.7.
