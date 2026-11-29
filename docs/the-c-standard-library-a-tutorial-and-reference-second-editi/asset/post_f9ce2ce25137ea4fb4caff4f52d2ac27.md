
istream& getline (istream& strm, string& str)
istream& getline (istream& strm, string& str, char delim)

- Read the characters of the next line from `strm` into the string `str`.
- All characters, including leading whitespaces, are extracted until any of the following happens:
  - `strm.good()` is false (which might cause an appropriate exception)
  - `delim` or `strm.widen('\n')` is extracted
  - `str.max_size()` characters are stored
- The line delimiter is extracted but not appended.
- The internal memory is reallocated accordingly.
- `istream` is the stream type `basic_istream<char>` according to the character type (see Section 15.2.1, page 748).
- The overloads for rvalue references are available since C++11.

### 13.3.11 Numeric Conversions

```cpp
int stoi (const string& str, size_t* idxRet = nullptr, int base = 10)
long stol (const string& str, size_t* idxRet = nullptr, int base = 10)
unsigned long stoul (const string& str, size_t* idxRet = nullptr, int base = 10)
long long stoll (const string& str, size_t* idxRet = nullptr, int base = 10)
unsigned long long stoull (const string& str, size_t* idxRet = nullptr, int base = 10)
float stof (const string& str, size_t* idxRet = nullptr, int base = 10)
double stod (const string& str, size_t* idxRet = nullptr, int base = 10)
long double stold (const string& str, size_t* idxRet = nullptr, int base = 10)
```

- Convert `str` to the corresponding return type.
- `str` might be a string of type `string` or `wstring`.
- Skip leading whitespace.
- If `idxRet`!=`nullptr`, it returns the index of the first character not processed for the conversion.
- `base` allows you to specify a base number.
- Might throw `std::invalid_argument` if no conversion is possible and `std::out_of_range` if the converted value is outside the range of representable values for the return type.

```cpp
string to_string (Type val)
wstring to_wstring (Type val)
```

- Converts `val` to a string or `wstring`.
- Valid types for `val` are `int`, `unsigned int`, `long`, `unsigned long`, `long long`, `unsigned long long`, `float`, `double`, or `long double`.

### 13.3.12 Generating Iterators

```cpp
iterator string::begin ()
const_iterator string::begin () const
const_iterator string::cbegin ()
```

All forms return a random-access iterator for the beginning of the string (the position of the first character).

- If the string is empty, the call is equivalent to end() or cend().

```cpp
iterator string::end ()
const_iterator string::end () const
const_iterator string::cend ()
```

All forms return a random-access iterator for the end of the string (the position after the last character).

- Note that the character at the end is not defined. Thus, *s.end() and *s.cend() result in undefined behavior.
- If the string is empty, the call is equivalent to begin() or cbegin().

```cpp
reverse_iterator string::rbegin ()
const_reverse_iterator string::rbegin () const
const_reverse_iterator string::crbegin ()
```

All forms return a random-access iterator for the beginning of a reverse iteration over the string (the position of the last character).

- If the string is empty, the call is equivalent to rend() or crend().
- For details about reverse iterators, see Section 9.4.1, page 448.

```cpp
reverse_iterator string::rend ()
const_reverse_iterator string::rend () const
const_reverse_iterator string::crend ()
```

All forms return a random-access iterator for the end of the reverse iteration over the string (the position before the first character).

- Note that the character at the reverse end is not defined. Thus, *s.rend() and *s.crend() result in undefined behavior.
- If the string is empty, the call is equivalent to rbegin() or crbegin().
- For details about reverse iterators, see Section 9.4.1, page 448.

### 13.3.13 Allocator Support

Strings provide the usual members of classes with allocator support.

```cpp
string::allocator_type
```

- The type of the allocator.
- Third template parameter of class `basic_string<>`.
- For type `string`, it is equivalent to `allocator<char>`.

```cpp
allocator_type string::get_allocator() const
```

- Returns the memory model of the string.

Strings also provide all constructors with optional allocator arguments. The following are all the string constructors, including their optional allocator arguments, according to the standard:[1]

```cpp
namespace std {
  template <typename charT,
            typename traits = char_traits<charT>,
            typename Allocator = allocator<charT> >
  class basic_string {
  public:
    // default constructor
    explicit basic_string(const Allocator& a = Allocator());

    // copy and move constructor (with allocator)
    basic_string(const basic_string& str);
    basic_string(basic_string&& str);
    basic_string(const basic_string& str, const Allocator&);
    basic_string(basic_string&& str, const Allocator&);

    // constructor for substrings
    basic_string(const basic_string& str,
                 size_type str_idx = 0,
                 size_type str_num = npos,
                 const Allocator& a = Allocator());

    // constructor for C-strings
    basic_string(const charT* cstr,
                 const Allocator& a = Allocator());
  };
}
```

[1] The copy constructor with allocator, the move constructors, and the constructor for initializer list are available since C++11.

```cpp
// constructor for character arrays
basic_string(const charT* chars, size_type chars_len,
             const Allocator& a = Allocator());

// constructor for num occurrences of a character
basic_string(size_type num, charT c,
             const Allocator& a = Allocator());

// constructor for a range of characters
template <typename InputIterator>
basic_string(InputIterator beg, InputIterator end,
             const Allocator& a = Allocator());

// constructor for an initializer list
basic_string(initializer_list<charT>,
             const Allocator& a = Allocator());
```

These constructors behave as described in Section 13.3.2, page 694, with the additional ability that you can pass your own memory model object. If the string is initialized by another string, the allocator also gets copied.12 See Chapter 19 for more details about allocators.

12 The original standard states that the default allocator is used when a string gets copied. However, this does not make much sense, so this is the proposed resolution to fix this behavior.

## Chapter 14

## Regular Expressions

This chapter introduces the library for regular expressions. That library allows you to use wildcards and patterns to search and replace characters in strings.

- Match the whole input against a regular expression
- Search for patterns that match a regular expression
- Tokenize a character according to a token separator specified as a regular expression
- Replace in the first or all subsequences that match a regular expression

For all these operations, you can use different grammars, which are used to define a regular expression.

I begin this chapter by introducing the various operations, then discussing different grammars, and finally listing the regex operations in detail.

### 14.1 The Regex Match and Search Interface

First, let's look at how we can check whether a sequence of characters matches or partially matches a specific regular expression:

```cpp
// regex/regex1.cpp

#include <regex>
#include <iostream>
using namespace std;

void out (bool b)
{
    cout << (b ? "found" : "not found") << endl;
}
```

```cpp
int main()
{
    //find XML/HTML-tagged value (using default syntax):
    regex reg1("<.*>.*</.*>");
    bool found = regex_match ("<tag>value</tag>", // data
                              reg1);              // regular expression
    out(found);

    //find XML/HTML-tagged value (tags before and after the value must match):
    regex reg2("<(.*)>.*</\\1>");
    found = regex_match ("<tag>value</tag>", // data
                         reg2);              // regular expression
    out(found);

    //find XML/HTML-tagged value (using grep syntax):
    regex reg3("<(.*)>.*</\\1>", regex_constants::grep);
    found = regex_match ("<tag>value</tag>", // data
                         reg3);              // regular expression
    out(found);

    // use C-string as regular expression (needs explicit cast to regex):
    found = regex_match ("<tag>value</tag>", // data
                         regex("<(.*)>.*</\\1>")); // regular expression
    out (found);
    cout << endl;

    //regex_match() versus regex_search():
    found = regex_match ("XML tag: <tag>value</tag>",
                         regex("<(.*)>.*</\\1>")); // fails to match
    out(found);
    found = regex_match ("XML tag: <tag>value</tag>",
                         regex(".*<(.*)>.*</\\1>.*")); // matches
    out(found);
    found = regex_search ("XML tag: <tag>value</tag>",
                          regex("<(.*)>.*</\\1>")); // matches
    out(found);
    found = regex_search ("XML tag: <tag>value</tag>",
                          regex(".*<(.*)>.*</\\1>.*")); // matches
    out(found);
}
```

First, we include the necessary header file and global identifiers in namespace std:
#include <regex>
using namespace std;
