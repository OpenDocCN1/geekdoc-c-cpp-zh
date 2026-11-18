```
size_type find_first_not_of(const basic_string& str, size_type pos = 0) const noexcept;
```

+   3 Effects: Equivalent to:
+   return find_first_not_of(basic_string_view<charT, traits>(str), pos);

```
size_type find_first_not_of(const charT* s, size_type pos, size_type n) const;
```

+   4 Returns: find_first_not_of(basic_string_view<charT, traits>(s, n), pos).

```
size_type find_first_not_of(const charT* s, size_type pos = 0) const;
```

+   5 Requires: s points to an array of at least traits::length(s) + 1 elements of charT.

+   6 Returns: find_first_not_of(basic_string_view<charT, traits>(s), pos).

```
size_type find_first_not_of(charT c, size_type pos = 0) const;
```

+   7 Returns: find_first_not_of(basic_string(1, c), pos).

# 24.3.2.7.7 basic_string::find_last_not_of [string.find.last.not.of]

```
size_type find_last_not_of(basic_string_view<charT> str, traits::size_type pos = npos) const noexcept;
```

+   1 Effects: Determines the highest position xpos, if possible, such that both of the following conditions hold:

+   (1.1) — xpos <= pos and xpos < size();

+   (1.2) — traits::eq(at(xpos), sv.at(I)) for no element I of the data referenced by sv.

+   2 Returns: xpos if the function can determine such a value for xpos. Otherwise, returns npos.

```
size_type find_last_not_of(const charT* s, size_type pos, size_type n) const noexcept;
```

+   3 Effects: Equivalent to:
+   return find_last_not_of(basic_string_view<charT, traits>(str), pos);

+   4 Returns: find_last_not_of(basic_string_view<charT, traits>(s, n), pos).

```
size_type find_last_not_of(const charT* s, size_type pos = npos) const;
```

+   5 Requires: s points to an array of at least traits::length(s) + 1 elements of charT.

+   6 Returns: find_last_not_of(basic_string_view<charT, traits>(s), pos).

```
size_type find_last_not_of(charT c, size_type pos = 0) const;
```

+   7 Returns: find_last_not_of(basic_string(1, c), pos).

# 24.3.2.7.8 basic_string::substr [string.substr]

```
basic_string substr(size_type pos = 0, size_type n = npos) const;
```

+   1 Throws: out_of_range if pos > size().

+   2 Effects: Determines the effective length rlen of the string to copy as the smaller of n and size() - pos.

+   3 Returns: basic_string(data()+pos, rlen).