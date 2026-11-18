[ Note: Unlike basic_string::data() and string literals, data() may return a pointer to a buffer that is not null-terminated. Therefore it is typically a mistake to pass data() to a function that takes just a const charT* and expects a null-terminated string. — end note ]

# 24.4.2.5 Modifiers

```
constexpr void remove_prefix(size_type n);
```

+   1 Requires: n <= size().
+   2 Effects: Equivalent to: data_ += n; size_ -= n;

```
constexpr void remove_suffix(size_type n);
```

+   3 Requires: n <= size().
+   4 Effects: Equivalent to: size_ -= n;

```
constexpr void swap(basic_string_view& s) noexcept;
```

+   5 Effects: Exchanges the values of *this and s.

# 24.4.2.6 String operations

```
size_type copy(char* s, size_type n, size_type pos = 0) const;
```

+   1 Let rlen be the smaller of n and size() - pos.
+   2 Throws: out_of_range if pos > size().
+   3 Requires: [s, s + rlen) is a valid range.
+   4 Effects: Equivalent to traits::copy(s, data() + pos, rlen).
+   5 Returns: rlen.
+   6 Complexity: O(rlen).

```
constexpr basic_string_view substr(size_type pos = 0, size_type n = npos) const;
```

+   7 Let rlen be the smaller of n and size() - pos.
+   8 Throws: out_of_range if pos > size().
+   9 Effects: Determines rlen, the effective length of the string to reference.
+   10 Returns: basic_string_view(data() + pos, rlen).

```
constexpr int compare(basic_string_view str) const noexcept;
```

+   11 Let rlen be the smaller of size() and str.size().
+   12 Effects: Determines rlen, the effective length of the strings to compare. The function then compares the two strings by calling traits::compare(data(), str.data(), rlen).
+   13 Complexity: O(rlen).
+   14 Returns: The nonzero result if the result of the comparison is nonzero. Otherwise, returns a value as indicated in Table 66.

```
constexpr int compare(size_type pos1, size_type n1, basic_string_view str) const;
```

+   15 Effects: Equivalent to: return substr(pos1, n1).compare(str);

```
constexpr int compare(size_type pos1, size_type n1, basic_string_view str, size_type pos2, size_type n2) const;
```

+   16 Effects: Equivalent to: return substr(pos1, n1).compare(str.substr(pos2, n2));