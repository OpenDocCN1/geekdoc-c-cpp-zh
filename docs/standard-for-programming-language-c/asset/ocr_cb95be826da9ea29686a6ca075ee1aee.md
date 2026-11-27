# **27.10.15.20 Is fifo** [fs.op.is_fifo]

```
bool is_fifo(file_status s) noexcept;
```

+   1 Returns: s.type() == file_type::fifo.

```
bool is_fifo(const path& p);
bool is_fifo(const path& p, error_code& ec) noexcept;
```

+   2 Returns: is_fifo(status(p)) or is_fifo(status(p, ec)), respectively. The signature with argument ec returns false if an error occurs.

+   3 Throws: As specified in 27.10.7.

# **27.10.15.21 Is other** [fs.op.is_other]

```
bool is_other(file_status s) noexcept;
```

+   1 Returns: exists(s) && !is_regular_file(s) && !is_directory(s) && !is_symlink(s).

```
bool is_other(const path& p);
bool is_other(const path& p, error_code& ec) noexcept;
```

+   2 Returns: is_other(status(p)) or is_other(status(p, ec)), respectively. The signature with argument ec returns false if an error occurs.

+   3 Throws: As specified in 27.10.7.

# **27.10.15.22 Is regular file** [fs.op.is_regular_file]

```
bool is_regular_file(file_status s) noexcept;
```

+   1 Returns: s.type() == file_type::regular.

```
bool is_regular_file(const path& p);
```

+   2 Returns: is_regular_file(status(p)).

+   3 Throws: filesystem_error if status(p) would throw filesystem_error.

```
bool is_regular_file(const path& p, error_code& ec) noexcept;
```

+   4 Effects: Sets ec as if by status(p, ec). [ Note: file_type::none, file_type::not_found and file_type::unknown cases set ec to error values. To distinguish between cases, call the status function directly. — end note ]

+   5 Returns: is_regular_file(status(p, ec)). Returns false if an error occurs.

# **27.10.15.23 Is socket** [fs.op.is_socket]

```
bool is_socket(file_status s) noexcept;
```

+   1 Returns: s.type() == file_type::socket.

```
bool is_socket(const path& p);
bool is_socket(const path& p, error_code& ec) noexcept;
```

+   2 Returns: is_socket(status(p)) or is_socket(status(p, ec)), respectively. The signature with argument ec returns false if an error occurs.

+   3 Throws: As specified in 27.10.7.

# **27.10.15.24 Is symlink** [fs.op.is_symlink]

```
bool is_symlink(file_status s) noexcept;
```