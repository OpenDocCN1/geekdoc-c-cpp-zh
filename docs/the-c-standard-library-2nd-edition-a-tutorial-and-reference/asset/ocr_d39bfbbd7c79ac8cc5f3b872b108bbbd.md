# Changing the Size

```
void string::resize (size_type num)
```

```
void string::resize (size_type num, char c)
```

+   • Both forms change the number of characters of *this to num. Thus, if num is not equal to size(), they append or remove characters at the end according to the new size.
+   • If the number of characters increases, the new characters are initialized by c. If c is missing, the characters are initialized by the default constructor of the character type (for string: '\0').
+   • Both forms throw length_error if num is equal to string::npos.
+   • Both forms throw length_error if the resulting size exceeds the maximum number of characters.

# Replacing Characters

```
string& string::replace (size_type idx, size_type len, const string& str)
```

```
string& string::replace (begin_iterator beg, begin_iterator end,
const string& str)
```

+   • The first form replaces at most len characters of *this, starting with index idx, with all characters of str.
+   • The second form replaces all characters of the range [beg,end) with all characters of str.
+   • Both forms return *this.
+   • Both forms throw out_of_range if idx > size().
+   • Both forms throw length_error if the resulting size exceeds the maximum number of characters.
+   • Before C++11, beg and end had type iterator.

```
string& string::replace (size_type idx, size_type len,
const string& str, size_type str_idx, size_type str_num)
```

+   • Replaces at most len characters of *this, starting with index idx, with at most str_num characters of str, starting with index str_idx.
+   • Returns *this.
+   • Throws out_of_range if idx > size().
+   • Throws out_of_range if str_idx > str.size().
+   • Throws length_error if the resulting size exceeds the maximum number of characters.

```
string& string::replace (size_type idx, size_type len, const char* cstr)
```

```
string& string::replace (const_iterator beg, const_iterator end,
const char* cstr)
```

+   • Both forms replace at most len characters of *this, starting with index idx, or all characters of the range [beg,end), respectively, with all characters of the C-string cstr.