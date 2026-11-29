+   • The `find()` functions search forward and return the first substring.
+   • The `rfind()` functions search backward and return the last substring.
+   • These functions return the index of the first character of the substring when successful or `string::npos` if they fail.
+   • Note that passing a null pointer (`nullptr` or `NULL`) results in undefined behavior.

```
size_type string ::find (const char* chars, size_type idx,
                         size_type chars_len) const
size_type string ::rfind (const char* chars, size_type idx,
                          size_type chars_len) const
```

+   • These functions search for the first/last substring that is equal to `chars_len` characters of the character array `chars`, starting at index `idx`.
+   • `find()` searches forward and returns the first substring.
+   • `rfind()` searches backward and returns the last substring.
+   • These functions return the index of the first character of the substring when successful or `string::npos` if they fail.
+   • Note that `chars` must have at least `chars_len` characters. The characters may have arbitrary values. Thus, '\0' has no special meaning.

# Find First of Different Characters

```
size_type string ::find_first_of (const string& str) const
size_type string ::find_first_of (const string& str, size_type idx) const
size_type string ::find_first_not_of (const string& str) const
size_type string ::find_first_not_of (const string& str, size_type idx) const
```

+   • These functions search for the first character that is or is not also an element of the string `str` (starting at index `idx`).
+   • These functions return the index of that character or substring when successful or `string::npos` if they fail.

```
size_type string ::find_first_of (const char* cstr) const
size_type string ::find_first_of (const char* cstr, size_type idx) const
size_type string ::find_first_not_of (const char* cstr) const
size_type string ::find_first_not_of (const char* cstr, size_type idx) const
```

+   • These functions search for the first character that is or is not also an element of the C-string `cstr` (starting at index `idx`).
+   • These functions return the index of that character when is successful or `string::npos` if they fail.
+   • Note that passing a null pointer (`nullptr` or `NULL`) results in undefined behavior.