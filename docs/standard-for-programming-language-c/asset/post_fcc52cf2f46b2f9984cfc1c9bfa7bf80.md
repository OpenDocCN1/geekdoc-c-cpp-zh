
be backslashes rather than forward slashes, but that does not affect path equality. — end example]

> [Note: If symlink following semantics are desired, use the operational function relative(). — end note]

> [Note: If normalization (27.10.4.12) is needed to ensure consistent matching of elements, apply lexically_normal() to *this, base, or both. — end note]

```
path lexically_proximate(const path& base) const;
```

- 4 Returns: If the value of lexically_relative(base) is not an empty path, return it. Otherwise return *this.

> [Note: If symlink following semantics are desired, use the operational function proximate(). — end note]

> [Note: If normalization (27.10.4.12) is needed to ensure consistent matching of elements, apply lexically_normal() to *this, base, or both. — end note]

## 27.10.8.5 path iterators [path.itr]

- 1 Path iterators iterate over the elements of pathstring in the generic format (27.10.8.1).

- 2 A path::iterator is a constant iterator satisfying all the requirements of a bidirectional iterator (24.2.6) except that, for dereferenceable iterators a and b of type path::iterator with a == b, there is no requirement that *a and *b are bound to the same object. Its value_type is path.

- 3 Calling any non-const member function of a path object invalidates all iterators referring to elements of that object.

- 4 For the elements of pathstring in the generic format, the forward traversal order is as follows:

- (4.1) — The root-name element, if present.

- (4.2) — The root-directory element, if present. [Note: The generic format is required to ensure lexicographical comparison works correctly. — end note]

- (4.3) — Each successive filename element, if present.

- (4.4) — dot, if one or more trailing non-root slash characters are present.

- 5 The backward traversal order is the reverse of forward traversal.

```
iterator begin() const;
```

- 6 Returns: An iterator for the first present element in the traversal list above. If no elements are present, the end iterator.

```
iterator end() const;
```

- 7 Returns: The end iterator.

## 27.10.8.6 path non-member functions [path.non-member]

```
void swap(path& lhs, path& rhs) noexcept;
```

- 1 Effects: Equivalent to: lhs.swap(rhs);

```
size_t hash_value(const path& p) noexcept;
```

- 2 Returns: A hash value for the path p. If for two paths, p1 == p2 then hash_value(p1) == hash_value(p2).

```
bool operator<(const path& lhs, const path& rhs) noexcept;
```

- 3 Returns: lhs.compare(rhs) < 0.

```
bool operator<=(const path& lhs, const path& rhs) noexcept;
```

- 4 Returns: !(rhs < lhs).

```
bool operator>(const path& lhs, const path& rhs) noexcept;
```

- 5 Returns: rhs < lhs.

```
bool operator>=(const path& lhs, const path& rhs) noexcept;
```

- 6 Returns: !(lhs < rhs).

```
bool operator==(const path& lhs, const path& rhs) noexcept;
```

- 7 Returns: !(lhs < rhs) && !(rhs < lhs).

```
8 [Note: Path equality and path equivalence have different semantics.
(8.1) — Equality is determined by the path non-member operator==, which considers the two path's lexical representations only. [Example: path("foo") == "bar" is never true. — end example]
(8.2) — Equivalence is determined by the equivalent() non-member function, which determines if two paths resolve (27.10.4.18) to the same file system entity. [Example: equivalent("foo", "bar") will be true when both paths resolve to the same file. — end example]
```

Programmers wishing to determine if two paths are "the same" must decide if "the same" means "the same representation" or "resolve to the same actual file", and choose the appropriate function accordingly. — end note]

```
bool operator!=(const path& lhs, const path& rhs) noexcept;
```

- 9 Returns: !(lhs == rhs).

```
path operator/(const path& lhs, const path& rhs);
```

- 10 Effects: Equivalent to: return path(lhs) /= rhs;

### 27.10.8.6.1 path inserter and extractor [path.io]

```
template <class charT, class traits>
basic_ostream<charT, traits>&
operator<<(basic_ostream<charT, traits>& os, const path& p);
1 Effects: Equivalent to: os << quoted(p.string<charT, traits>()); [Note: The quoted function is described in 27.7.8. — end note]
2 Returns: os.
```

```
template <class charT, class traits>
basic_istream<charT, traits>&
operator>>(basic_istream<charT, traits>& is, path& p);
3 Effects: Equivalent to:
basic_string<charT, traits> tmp;
is >> quoted(tmp);
p = tmp;
4 Returns: is.
```

### 27.10.8.6.2 path factory functions [path.factory]

```
template <class Source>
path u8path(const Source& source);
template <class InputIterator>
path u8path(InputIterator first, InputIterator last);
```

Requires: The source and (first, last) sequences are UTF-8 encoded. The value type of Source and InputIterator is char.

- Returns:
  - If value_type is char and the current native narrow encoding (27.10.4.10) is UTF-8, return path(source) or path(first, last); otherwise,
  - if value_type is wchar_t and the native wide encoding is UTF-16, or if value_type is char16_t or char32_t, convert source or [first, last) to a temporary, tmp, of type string_type and return path(tmp); otherwise,
  - convert source or [first, last) to a temporary, tmp, of type u32string and return path(tmp).

Remarks: Argument format conversion (27.10.8.2.1) applies to the arguments for these functions. How Unicode encoding conversions are performed is unspecified.

[Example: A string is to be read from a database that is encoded in UTF-8, and used to create a directory using the native encoding for filenames:

```
namespace fs = std::filesystem;
std::string utf8_string = read_utf8_data();
fs::create_directory(fs::u8path(utf8_string));
```

For POSIX-based operating systems with the native narrow encoding set to UTF-8, no encoding or type conversion occurs.

For POSIX-based operating systems with the native narrow encoding not set to UTF-8, a conversion to UTF-32 occurs, followed by a conversion to the current native narrow encoding. Some Unicode characters may have no native character set representation.

For Windows-based operating systems a conversion from UTF-8 to UTF-16 occurs. — end example]

## 27.10.9 Class filesystem_error [class.filesystem_error]

```
namespace std { namespace filesystem {
class filesystem_error : public system_error {
public:
filesystem_error(const string& what_arg, error_code ec);
filesystem_error(const string& what_arg,
const path& p1, error_code ec);
filesystem_error(const string& what_arg,
const path& p1, const path& p2, error_code ec);

const path& p1() const noexcept;
const path& p2() const noexcept;
const char* what() const noexcept override;
};
}}
```

1 The class filesystem_error defines the type of objects thrown as exceptions to report file system errors from functions described in this subclause.

### 27.10.9.1 filesystem_error members [filesystem_error.members]

1 Constructors are provided that store zero, one, or two paths associated with an error.

```
filesystem_error(const string& what_arg, error_code ec);
```

- 2 Postconditions: The postconditions of this function are indicated in Table 119.

Table 119 — filesystem_error(const string&, error_code) effects

| Expression | Value |
|---|---|
| runtime_error::what() | what_arg.c_str() |
| code() | ec |
| path1().empty() | true |
| path2().empty() | true |

```
filesystem_error(const string& what_arg, const path& p1, error_code ec);
```

- 3 Postconditions: The postconditions of this function are indicated in Table 120.

Table 120 — filesystem_error(const string&, const path&, error_code) effects

| Expression | Value |
|---|---|
| runtime_error::what() | what_arg.c_str() |
| code() | ec |
| path1() | Reference to stored copy of p1 |
| path2().empty() | true |

```
filesystem_error(const string& what_arg, const path& p1, const path& p2, error_code ec);
```

- 4 Postconditions: The postconditions of this function are indicated in Table 121.

Table 121 — filesystem_error(const string&, const path&, const path&, error_code) effects

| Expression | Value |
|---|---|
| runtime_error::what() | what_arg.c_str() |
| code() | ec |
| path1() | Reference to stored copy of p1 |
| path2() | Reference to stored copy of p2 |

```
const path& path1() const noexcept;
```

- 5 Returns: A reference to the copy of p1 stored by the constructor, or, if none, an empty path.

```
const path& path2() const noexcept;
```

- 6 Returns: A reference to the copy of p2 stored by the constructor, or, if none, an empty path.

```
const char* what() const noexcept override;
```

- 7 Returns: A string containing runtime_error::what(). The exact format is unspecified. Implementations are encouraged but not required to include path1.native_string() if not empty, path2.native_string() if not empty, and system_error::what() strings in the returned string.

## 27.10.10 Enumerations

### 27.10.10.1 Enum class file_type

- 1 This enum class specifies constants used to identify file types, with the meanings listed in Table 122.
