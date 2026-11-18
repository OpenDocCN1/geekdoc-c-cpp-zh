```
```cpp
// 30.10.8.4.8, compare
int compare(const path& p) const noexcept;
int compare(const string_type& s) const;
int compare(basic_string_view<value_type> s) const;
int compare(const value_type* s) const;
```
```

```
```cpp
// 30.10.8.4.9, decomposition
path root_name() const;
path root_directory() const;
path root_path() const;
path relative_path() const;
path parent_path() const;
path filename() const;
path stem() const;
path extension() const;
```
```

```
```cpp
// 30.10.8.4.10, query
bool empty() const noexcept;
bool has_root_name() const;
bool has_root_directory() const;
bool has_root_path() const;
bool has_relative_path() const;
bool has_parent_path() const;
bool has_filename() const;
bool has_stem() const;
bool has_extension() const;
bool is_absolute() const;
bool is_relative() const;
```
```

```
```cpp
// 30.10.8.4.11, generation
path lexically_normal() const;
path lexically_relative(const path& base) const;
path lexically_proximate(const path& base) const;
```
```

```
```cpp
// 30.10.8.5, iterators
class iterator;
using const_iterator = iterator;
iterator begin() const;
iterator end() const;
};
```
```

3 value_type is a typedef for the operating system dependent encoded character type used to represent pathnames.

4 The value of the preferred_separator member is the operating system dependent preferred-separator character ([30.10.8.1]).

5 [Example: For POSIX-based operating systems, value_type is char and preferred_separator is the slash character ('/'). For Windows-based operating systems, value_type is wchar_t and preferred_separator is the backslash character (L'\\'). — end example]