```
```cpp
size_type string::find_last_of (const char* chars, size_type idx,
                                 size_type chars_len) const
size_type string::find_last_not_of (const char* chars, size_type idx,
                                     size_type chars_len) const
```
```

+   - These functions search for the last character that is or is not also an element of the chars_len characters of the character array chars, starting at index idx.
+   - These functions return the index of that character when successful or string::npos if they fail.
+   - Note that chars must have at least chars_len characters. The characters may have arbitrary values. Thus, '\0' has no special meaning.

```
```cpp
size_type string::find_last_of (char c) const
size_type string::find_last_of (char c, size_type idx) const
size_type string::find_last_not_of (char c) const
size_type string::find_last_not_of (char c, size_type idx) const
```
```

+   - These functions search for the last character that has or does not have the value c (starting at index idx).
+   - These functions return the index of that character when successful or string::npos if they fail.

# # 13.3.9 Substrings and String Concatenation

```
```cpp
string string::substr () const
string string::substr (size_type idx) const
string string::substr (size_type idx, size_type len) const
```
```

+   - All forms return a substring of at most len characters of the string *this (starting with index idx).
+   - If len is missing, all remaining characters are used.
+   - If idx and len are missing, a copy of the string is returned.
+   - All forms throw out_of_range if idx > size().

```
```cpp
string operator+ (const string& str1, const string& str2)
string operator+ (string&& str1, const string& str2)
string operator+ (const string& str1, string&& str2)
string operator+ (const string& str1, const char* cstr)
string operator+ (string&& str, const char* cstr)
string operator+ (const char* cstr, const string& str)
string operator+ (const char* cstr, string&& str)
string operator+ (const string& str, char c)
```
```