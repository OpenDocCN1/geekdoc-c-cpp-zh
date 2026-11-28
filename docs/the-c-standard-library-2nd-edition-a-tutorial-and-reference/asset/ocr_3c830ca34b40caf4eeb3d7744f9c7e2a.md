# 13.3.6 Generating C-Strings and Character Arrays

```
const char* string::c_str() const
```

```
const char* string::data() const
```

+   - Returns the contents of the string as a character array, including a trailing end-of-string character '\0'. Thus, this is a valid C-string for strings.
+   - The return value is owned by the string. Thus, the caller must neither modify nor free or delete the return value.
+   - The return value is valid only as long as the string exists and as long as only constant functions are called for it.
+   - Before C++11, the return value of data() was guaranteed to contain all characters of the string without any trailing '\0' character. Thus, the return value of data() was not a valid C-string.

```
size_type string::copy (char* buf, size_type buf_size) const
```

```
size_type string::copy (char* buf, size_type buf_size, size_type idx) const
```

+   - Both forms copy at most buf_size characters of the string (beginning with index idx, if passed) into the character array buf.
+   - They return the number of characters copied.
+   - No null character is appended. Thus, the contents of buf might not be a valid C-string after the call.
+   - The caller must ensure that buf has enough memory; otherwise, the call results in undefined behavior.
+   - Throws out_of_range if idx > size().

# 13.3.7 Modifying Operations

# Assignments

```
string& string::operator = (const string& str)
```

```
string& string::assign (const string& str)
```

+   - Copy assignment operator.
+   - Both operations assign the value of string str.
+   - They return *this.

```
string& string::operator = (string&& str)
```

```
string& string::assign (string&& str)
```

+   - Move assignment operator.
+   - Move the contents of str to *this.
+   - The contents of str are undefined afterward.
+   - Return *this.
+   - Available since C++11.