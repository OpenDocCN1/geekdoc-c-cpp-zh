Postconditions: flags() and mark_count() return that.flags() and that.mark_count(), respectively.

```
```cpp
basic_regex& assign(basic_regex&& that) noexcept;
```
```

Effects: move assigns from that into *this and returns *this.

Postconditions: flags() and mark_count() return the values that that.flags() and that.mark_count(), respectively, had before assignment. that is in a valid state with unspecified value.

```
```cpp
basic_regex& assign(const charT* ptr, flag_type f = regex_constants::ECMAScript);
```
```

Returns: assign(string_type(ptr), f).

```
```cpp
basic_regex& assign(const charT* ptr, size_t len, flag_type f = regex_constants::ECMAScript);
```
```

Returns: assign(string_type(ptr, len), f).

```
```cpp
template <class string_traits, class A>
basic_regex& assign(const basic_string<charT, string_traits, A>& s, flag_type f = regex_constants::ECMAScript);
```
```

Throws: regex_error if s is not a valid regular expression.

Returns: *this.

Effects: Assigns the regular expression contained in the string s, interpreted according the flags specified in f. If an exception is thrown, *this is unchanged.

Postconditions: If no exception is thrown, flags() returns f and mark_count() returns the number of marked sub-expressions within the expression.

```
```cpp
template <class InputIterator>
basic_regex& assign(InputIterator first, InputIterator last, flag_type f = regex_constants::ECMAScript);
```
```

Requires: The type InputIterator shall satisfy the requirements for an Input Iterator (24.2.3).

Returns: assign(string_type(first, last), f).

```
```cpp
basic_regex& assign(initializer_list<charT> il, flag_type f = regex_constants::ECMAScript);
```
```

Effects: Same as assign(il.begin(), il.end(), f).

Returns: *this.

# 28.8.4 basic_regex constant operations [re.regex.operations]

```
```cpp
unsigned mark_count() const;
```
```

Effects: Returns the number of marked sub-expressions within the regular expression.

```
```cpp
flag_type flags() const;
```
```

Effects: Returns a copy of the regular expression syntax flags that were passed to the object's constructor or to the last call to assign.

§ 28.8.4