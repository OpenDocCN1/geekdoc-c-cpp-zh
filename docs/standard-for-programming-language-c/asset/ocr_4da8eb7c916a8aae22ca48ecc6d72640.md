```
const_iterator end() const;
const_iterator cend() const;
```

14 Returns: A terminating iterator that enumerates over all the sub-expressions stored in *this.

# 28.10.5 match_results formatting [re.results.form]

```
template <class OutputIterator>
OutputIterator format(
OutputIterator out,
const char_type* fmt_first, const char_type* fmt_last,
regex_constants::match_flag_type flags = regex_constants::format_default) const;
```

+   1 Requires: ready() == true and OutputIterator shall satisfy the requirements for an Output Iterator ([24.2.4]).

+   2 Effects: Copies the character sequence [fmt_first, fmt_last) to OutputIterator out. Replaces each format specifier or escape sequence in the copied range with either the character(s) it represents or the sequence of characters within *this to which it refers. The bitmasks specified in flags determine which format specifiers and escape sequences are recognized.

+   3 Returns: out.

```
template <class OutputIterator, class ST, class SA>
OutputIterator format(
OutputIterator out,
const basic_string<char_type, ST, SA>& fmt,
regex_constants::match_flag_type flags = regex_constants::format_default) const;
```

+   4 Effects: Equivalent to:
+   return format(out, fmt.data(), fmt.data() + fmt.size(), flags);

```
template <class ST, class SA>
basic_string<char_type, ST, SA> format(
const basic_string<char_type, ST, SA>& fmt,
regex_constants::match_flag_type flags = regex_constants::format_default) const;
```

+   5 Requires: ready() == true.

+   6 Effects: Constructs an empty string result of type basic_string<char_type, ST, SA> and calls:
+   format(back_inserter(result), fmt, flags);

+   7 Returns: result.

```
string_type format(
const char_type* fmt,
regex_constants::match_flag_type flags = regex_constants::format_default) const;
```

+   8 Requires: ready() == true.

+   9 Effects: Constructs an empty string result of type string_type and calls:
+   format(back_inserter(result), fmt, fmt + char_traits<char_type>::length(fmt), flags);

+   10 Returns: result.

# 28.10.6 match_results allocator [re.results.all]

```
allocator_type get_allocator() const;
```

+   1 Returns: A copy of the Allocator that was passed to the object's constructor or, if that allocator has been replaced, a copy of the most recent replacement.