```
void create_hard_link(const path& to, const path& new_hard_link);
void create_hard_link(const path& to, const path& new_hard_link,
                      error_code& ec) noexcept;
```

+   1 Effects: Establishes the postcondition, as if by POSIX link().
+   2 Postconditions:
+   (2.1) — exists(to) && exists(new_hard_link) && equivalent(to, new_hard_link)
+   (2.2) — The contents of the file or directory to resolves to are unchanged.
+   3 Throws: As specified in 27.10.7.
+   4 [Note: Some operating systems do not support hard links at all or support them only for regular files. Some file systems (such as the FAT file system) do not support hard links regardless of the operating system. Some file systems limit the number of links per file. — end note]

# 27.10.15.10 Create symlink

```
void create_symlink(const path& to, const path& new_symlink);
void create_symlink(const path& to, const path& new_symlink,
                    error_code& ec) noexcept;
```

+   1 Effects: Establishes the postcondition, as if by POSIX symlink().
+   2 Postconditions: new_symlink resolves to a symbolic link file that contains an unspecified representation of to.
+   3 Throws: As specified in 27.10.7.
+   4 [Note: Some operating systems do not support symbolic links at all or support them only for regular files. Some file systems (such as the FAT file system) do not support symbolic links regardless of the operating system. — end note]

# 27.10.15.11 Current path

```
path current_path();
path current_path(error_code& ec);
```

+   1 Returns: The absolute path of the current working directory, obtained as if by POSIX getcwd(). The signature with argument ec returns path() if an error occurs.
+   2 Throws: As specified in 27.10.7.
+   3 Remarks: The current working directory is the directory, associated with the process, that is used as the starting location in pathname resolution for relative paths.
+   4 [Note: The current_path() name was chosen to emphasize that the returned value is a path, not just a single directory name. — end note]
+   5 [Note: The current path as returned by many operating systems is a dangerous global variable. It may be changed unexpectedly by a third-party or system library functions, or by another thread. — end note]

```
void current_path(const path& p);
void current_path(const path& p, error_code& ec) noexcept;
```

+   6 Effects: Establishes the postcondition, as if by POSIX chdir().
+   7 Postconditions: equivalent(p, current_path()).
+   8 Throws: As specified in 27.10.7.