
The find() functions search forward and return the first substring.
The rfind() functions search backward and return the last substring.
These functions return the index of the first character of the substring when successful or string::npos if they fail.
Note that passing a null pointer (nullptr or NULL) results in undefined behavior.

```cpp
size_type string::find (const char* chars, size_type idx,
 size_type chars_len) const
size_type string::rfind (const char* chars, size_type idx,
 size_type chars_len) const
```

These functions search for the first/last substring that is equal to chars_len characters of the character array chars, starting at index idx.
find() searches forward and returns the first substring.
rfind() searches backward and returns the last substring.
These functions return the index of the first character of the substring when successful or string::npos if they fail.
Note that chars must have at least chars_len characters. The characters may have arbitrary values. Thus, '\0' has no special meaning.

## Find First of Different Characters

```cpp
size_type string::find_first_of (const string& str) const
size_type string::find_first_of (const string& str, size_type idx) const
size_type string::find_first_of (const char* str, size_type idx) const
size_type string::find_first_not_of (const string& str, size_type idx) const
```

- These functions search for the first character that is or is not also an element of the string str (starting at index idx).
- These functions return the index of that character or substring when successful or string::npos if they fail.

```cpp
size_type string::find_first_of (const char* cstr) const
size_type string::find_first_of (const char* cstr, size_type idx) const
size_type string::find_first_not_of (const char* cstr) const
size_type string::find_first_not_of (const char* cstr, size_type idx) const
```

- These functions search for the first character that is or is not also an element of the C-string cstr (starting at index idx).
- These functions return the index of that character when successful or string::npos if they fail.
- Note that passing a null pointer (nullptr or NULL) results in undefined behavior.

## Find Last of Different Characters

```cpp
size_type string::find_last_of (const string& str) const
size_type string::find_last_of (const string& str, size_type idx) const
size_type string::find_last_not_of (const string& str) const
size_type string::find_last_not_of (const string& str, size_type idx) const
```

- These functions search for the last character that is or is not also an element of the string str (starting at index idx).
- These functions return the index of that character or substring when successful or string::npos if they fail.

```cpp
size_type string::find_last_of (const char* cstr) const
size_type string::find_last_of (const char* cstr, size_type idx) const
size_type string::find_last_not_of (const char* cstr) const
size_type string::find_last_not_of (const char* cstr, size_type idx) const
```

- These functions search for the last character that is or is not also an element of the C-string cstr (starting at index idx).
- These functions return the index of that character when successful or string::npos if they fail.
- Note that passing a null pointer (nullptr or NULL) results in undefined behavior.

```cpp
size_type string::find_last_of (const char* chars, size_type idx,
size_type chars_len) const
size_type string::find_last_not_of (const char* chars, size_type idx,
size_type chars_len) const
```

- These functions search for the last character that is or is not also an element of the chars_len characters of the character array chars, starting at index idx.
- These functions return the index of that character when successful or string::npos if they fail.
- Note that chars must have at least chars_len characters. The characters may have arbitrary values. Thus, '\0' has no special meaning.

```cpp
size_type string::find_last_of (char c) const
size_type string::find_last_of (char c, size_type idx) const
size_type string::find_last_not_of (char c) const
size_type string::find_last_not_of (char c, size_type idx) const
```

- These functions search for the last character that has or does not have the value c (starting at index idx).
- These functions return the index of that character when successful or string::npos if they fail.

## 13.3.9 Substrings and String Concatenation

```cpp
string string::substr () const
string string::substr (size_type idx) const
string string::substr (size_type idx, size_type len) const
```

- All forms return a substring of at most len characters of the string *this (starting with index idx).
- If len is missing, all remaining characters are used.
- If idx and len are missing, a copy of the string is returned.
- All forms throw out_of_range if idx > size().

```cpp
string operator+ (const string& str1, const string& str2)
string operator+ (string&& str1, string&& str2)
string operator+ (string&& str1, const string& str2)
string operator+ (const string& str1, string&& str2)
string operator+ (const string& str, const char* cstr)
string operator+ (string&& str, const char* cstr)
string operator+ (const char* cstr, const string& str)
string operator+ (const char* cstr, string&& str)
string operator+ (const string& str, char c)
string operator+ (string&& str, char c)
string operator+ (char c, const string& str)
string operator+ (char c, string&& str)
```

- All forms concatenate all characters of both operands and return the sum.
- Whenever an argument is an rvalue reference, the move semantics are used, which means that the argument has an undefined value afterward.
- The operands may be any of the following:
  - A string
  - A C-string
  - A single character
- All forms throw length_error if the resulting size exceeds the maximum number of characters.

## 13.3.10 Input/Output Functions

```cpp
ostream& operator<< (ostream& strm, const string& str)
```

- Writes the characters of str to the stream strm.
- If strm.width() is greater than 0, at least width() characters are written, and width() is set to 0.
- ostream is the stream type basic_ostream<char> according to the character type (see Section 15.2.1, page 748).
- Before C++11, the stream type was an lvalue reference.

```cpp
istream& operator>> (istream& strm, string& str)
```

- Reads the characters of the next word from strm into the string str.
- If the skipws flag is set for strm, leading whitespaces are ignored.
- Characters are extracted until any of the following happens:
  - strm.width() is greater than 0 and width() characters are stored
  - strm.good() is false (which might cause an appropriate exception)
  - isspace(c, strm.getloc()) is true for the next character c
  - str.max_size() characters are stored
- The internal memory is reallocated accordingly.
- istream is the stream type basic_istream<char> according to the character type (see Section 15.2.1, page 748).
- Before C++11, the stream type was an lvalue reference.
