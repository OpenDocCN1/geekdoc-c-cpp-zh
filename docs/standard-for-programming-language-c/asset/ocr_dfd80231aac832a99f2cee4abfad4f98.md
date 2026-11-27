1 A directory_entry object stores a path object.

# 27.10.12.1 directory_entry constructors [directory_entry.cons]

```
explicit directory_entry(const path& p);
```

+   1 Effects: Constructs an object of type directory_entry.

+   2 Postconditions: path() == p.

# 27.10.12.2 directory_entry modifiers [directory_entry.mods]

```
void assign(const path& p);
```

+   1 Postconditions: path() == p.

```
void replace_filename(const path& p);
```

+   2 Postconditions: path() == x.parent_path() / p where x is the value of path() before the function is called.

# 27.10.12.3 directory_entry observers [directory_entry.obs]

```
const path& path() const noexcept;
operator const path&() const noexcept;
```

+   1 Returns: pathobject.

```
file_status status() const;
file_status status(error_code& ec) const noexcept;
```

+   2 Returns: status(path()) or status(path(), ec), respectively.

+   3 Throws: As specified in 27.10.7.

```
file_status symlink_status() const;
file_status symlink_status(error_code& ec) const noexcept;
```

+   4 Returns: symlink_status(path()) or symlink_status(path(), ec), respectively.

+   5 Throws: As specified in 27.10.7.

```
bool operator==(const directory_entry& rhs) const noexcept;
```

+   6 Returns: pathobject == rhs.pathobject.

```
bool operator!=(const directory_entry& rhs) const noexcept;
```

+   7 Returns: pathobject != rhs.pathobject.

```
bool operator< (const directory_entry& rhs) const noexcept;
```

+   8 Returns: pathobject < rhs.pathobject.

```
bool operator<=(const directory_entry& rhs) const noexcept;
```

+   9 Returns: pathobject <= rhs.pathobject.

```
bool operator> (const directory_entry& rhs) const noexcept;
```

+   10 Returns: pathobject > rhs.pathobject.

```
bool operator>=(const directory_entry& rhs) const noexcept;
```

+   11 Returns: pathobject >= rhs.pathobject.