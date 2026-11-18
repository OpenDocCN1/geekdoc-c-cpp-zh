Throws: As specified in 30.10.7.
Complexity: At most one direct or indirect invocation of status(to).

# 30.10.15.5 Copy symlink

```
void copy_symlink(const path& existing_symlink, const path& new_symlink);
void copy_symlink(const path& existing_symlink, const path& new_symlink,
                    error_code& ec) noexcept;
```

Effects: Equivalent to function(read_symlink(existing_symlink), new_symlink) or
function(read_symlink(existing_symlink, ec), new_symlink, ec), respectively, where in each
case function is create_symlink or create_directory_symlink as appropriate.

Throws: As specified in 30.10.7.

# 30.10.15.6 Create directories

```
bool create_directories(const path& p);
bool create_directories(const path& p, error_code& ec) noexcept;
```

Effects: Establishes the postcondition by calling create_directory() for any element of p that does
not exist.

Postconditions: is_directory(p).

Returns: true if a new directory was created, otherwise false. The signature with argument ec returns
false if an error occurs.

Throws: As specified in 30.10.7.

Complexity: O(n) where n is the number of elements of p that do not exist.

# 30.10.15.7 Create directory

```
bool create_directory(const path& p);
bool create_directory(const path& p, error_code& ec) noexcept;
```

Effects: Establishes the postcondition by attempting to create the directory p resolves to, as if by
POSIX mkdir() with a second argument of static_cast<int>(perms::all). Creation failure because
p resolves to an existing directory shall not be treated as an error.

Postconditions: is_directory(p).

Returns: true if a new directory was created, otherwise false. The signature with argument ec returns
false if an error occurs.

Throws: As specified in 30.10.7.

```
bool create_directory(const path& p, const path& existing_p);
bool create_directory(const path& p, const path& existing_p, error_code& ec) noexcept;
```

Effects: Establishes the postcondition by attempting to create the directory p resolves to, with
attributes copied from directory existing_p. The set of attributes copied is operating system
dependent. Creation failure because p resolves to an existing directory shall not be treated as
an error. [Note: For POSIX-based operating systems, the attributes are those copied by native API
stat(existing_p.c_str()), &attributes_stat) followed by mkdir(p.c_str(), attributes_
stat.st_mode). For Windows-based operating systems, the attributes are those copied by native API
CreateDirectoryExW(existing_p.c_str(), p.c_str(), 0). —end note]

Postconditions: is_directory(p).