[ Note: The current path for many operating systems is a dangerous global state. It may be changed unexpectedly by a third-party or system library functions, or by another thread. — end note ]

# 27.10.15.12 Equivalent

```
bool equivalent(const path& p1, const path& p2);
bool equivalent(const path& p1, const path& p2, error_code& ec) noexcept;
```

+   1 Let s1 and s2 be file_status, determined as if by status(p1) and status(p2), respectively.

+   2 Effects: Determines s1 and s2. If ([exists(s1) && exists(s2)] || (is_other(s1) && is_other(s2))) an error is reported (27.10.7).

+   3 Returns: true, if s1 == s2 and p1 and p2 resolve to the same file system entity, else false. The signature with argument ec returns false if an error occurs.

+   4 Two paths are considered to resolve to the same file system entity if two candidate entities reside on the same device at the same location. This is determined as if by the values of the POSIX stat structure, obtained as if by stat() for the two paths, having equal st_dev values and equal st_ino values.

+   5 Throws: As specified in 27.10.7.

# 27.10.15.13 Exists

```
bool exists(file_status s) noexcept;
```

+   1 Returns: status_known(s) && s.type() != file_type::not_found.

```
bool exists(const path& p);
bool exists(const path& p, error_code& ec) noexcept;
```

+   2 Let s be a file_status, determined as if by status(p) or status(p, ec), respectively.

+   3 Effects: The signature with argument ec calls ec.clear() if status_known(s).

+   4 Returns: exists(s).

+   5 Throws: As specified in 27.10.7.

# 27.10.15.14 File size

```
uintmax_t file_size(const path& p);
uintmax_t file_size(const path& p, error_code& ec) noexcept;
```

+   1 Returns: If !exists(p) || !is_regular_file(p) an error is reported (27.10.7). Otherwise, the size in bytes of the file p resolves to, determined as if by the value of the POSIX stat structure member st_size obtained as if by POSIX stat(). The signature with argument ec returns static_cast<uintmax_t>(-1) if an error occurs.

+   2 Throws: As specified in 27.10.7.

# 27.10.15.15 Hard link count

```
uintmax_t hard_link_count(const path& p);
uintmax_t hard_link_count(const path& p, error_code& ec) noexcept;
```

+   1 Returns: The number of hard links for p. The signature with argument ec returns static_cast<uintmax_t>(-1) if an error occurs.

+   2 Throws: As specified in 27.10.7.

# 27.10.15.16 Is block file

```
bool is_block_file(file_status s) noexcept;
```