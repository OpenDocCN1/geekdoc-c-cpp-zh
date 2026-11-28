+   - Both operations return *this.
+   - Both operations throw length_error if the resulting size exceeds the maximum number of characters.
+   - Available since C++11.

```
void string::swap (string& str)
void swap (string& str1, string& str2)
```

+   - Both forms swap the value of two strings, either of *this and str or of str1 and str2.
+   - You should prefer these functions over copy assignment, if possible, because they are faster. In fact, they are guaranteed to have constant complexity. See Section 13.2.8, page 674, for details.

# Appending Characters

```
string& string::operator += (const string& str)
string& string::append (const string& str)
```

+   - Both operations append the characters of str.
+   - They return *this.
+   - Both operations throw length_error if the resulting size exceeds the maximum number of characters.

```
string& string::append (const string& str, size_type str_idx, size_type str_num)
```

+   - Appends at most str_num characters of str, starting with index str_idx.
+   - Returns *this.
+   - Throws out_of_range if str_idx > str.size().
+   - Throws length_error if the resulting size exceeds the maximum number of characters.

```
string& string::operator += (const char* cstr)
string& string::append (const char* cstr)
```

+   - Both operations append the characters of the C-string cstr.
+   - They return *this.
+   - Note that passing a null pointer (nullptr or NULL) results in undefined behavior.
+   - Both operations throw length_error if the resulting size exceeds the maximum number of characters.

```
string& string::append (const char* chars, size_type chars_len)
```

+   - Appends chars.len characters of the character array chars.
+   - Returns *this.
+   - Note that chars must have at least chars.len characters. The characters may have arbitrary values. Thus, '\0' has no special meaning.
+   - Throws length_error if the resulting size exceeds the maximum number of characters.