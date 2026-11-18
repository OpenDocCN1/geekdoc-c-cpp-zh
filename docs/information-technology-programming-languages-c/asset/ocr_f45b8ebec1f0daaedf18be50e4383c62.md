# 30.10.15.11 Current path [fs.op.current_path]

```
path current_path();
path current_path(const error_code& ec);
```

1 Returns: The absolute path of the current working directory, whose pathname in the native format is obtained as if by POSIX getcwd(). The signature with argument ec returns path() if an error occurs.
2 Throws: As specified in 30.10.7.
3 Remarks: The current working directory is the directory, associated with the process, that is used as the starting location in pathname resolution for relative paths.
4 [Note: The current_path() name was chosen to emphasize that the returned value is a path, not just a single directory name. — end note]
5 [Note: The current path as returned by many operating systems is a dangerous global variable. It may be changed unexpectedly by a third-party or system library functions, or by another thread. — end note]

```
void current_path(const path& p);
void current_path(const path& p, error_code& ec) noexcept;
```

6 Effects: Establishes the postcondition, as if by POSIX chdir().
7 Postconditions: equivalent(p, current_path()).
8 Throws: As specified in 30.10.7.
9 [Note: The current path for many operating systems is a dangerous global state. It may be changed unexpectedly by a third-party or system library functions, or by another thread. — end note]

# 30.10.15.12 Equivalent [fs.op.equivalent]

```
bool equivalent(const path& p1, const path& p2);
bool equivalent(const path& p1, const path& p2, error_code& ec) noexcept;
```

1 Let s1 and s2 be file_status, determined as if by status(p1) and status(p2), respectively.
2 Effects: Determines s1 and s2. If (!exists(s1) && !exists(s2)) || (is_other(s1) && is_other(s2)) an error is reported (30.10.7).
3 Returns: true, if s1 == s2 and p1 and p2 resolve to the same file system entity, else false. The signature with argument ec returns false if an error occurs.
4 Two paths are considered to resolve to the same file system entity if two candidate entities reside on the same device at the same location. This is determined as if by the values of the POSIX stat structure, obtained as if by stat() for the two paths, having equal st_dev values and equal st_ino values.
5 Throws: As specified in 30.10.7.

# 30.10.15.13 Exists [fs.op.exists]

```
bool exists(file_status s) noexcept;
```

1 Returns: status_known(s) && s.type() != file_type::not_found.

```
bool exists(const path& p);
bool exists(const path& p, error_code& ec) noexcept;
```

2 Let s be a file_status, determined as if by status(p) or status(p, ec), respectively.
3 Effects: The signature with argument ec calls ec.clear() if status_known(s).
4 Returns: exists(s).