```
template<class T>
basic_string& append(const T& t, size_type pos, size_type n = npos);
```

7 Throws: out_of_range pos > sv.size()).

8 Effects: Creates a variable, sv, as if by basic_string_view<charT, traits> sv = t. Determines the effective length rlen of the string to append as the smaller of n and sv.size() - pos and calls append(sv.data() + pos, rlen).

9 Remarks: This function shall not participate in overload resolution unless is_convertible_v<const T&, basic_string_view<charT, traits>> is true and is_convertible_v<const T&, const charT*> is false.

10 Returns: *this.

```
basic_string& append(const charT* s, size_type n);
```

11 Requires: s points to an array of at least n elements of charT.

12 Throws: length_error if size() + n > max_size().

13 Effects: The function replaces the string controlled by *this with a string of length size() + n whose first size() elements are a copy of the original string controlled by *this and whose remaining elements are a copy of the initial n elements of s.

14 Returns: *this.

```
basic_string& append(const charT* s);
```

15 Requires: s points to an array of at least traits::length(s) + 1 elements of charT.

16 Effects: Calls append(s, traits::length(s)).

17 Returns: *this.

```
basic_string& append(size_type n, charT c);
```

18 Effects: Equivalent to append(basic_string(n, c)).

19 Returns: *this.

```
template<class InputIterator>
basic_string& append(InputIterator first, InputIterator last);
```

20 Requires: [first, last) is a valid range.

21 Effects: Equivalent to append(basic_string(first, last, get_allocator())).

22 Returns: *this.

```
basic_string& append(initializer_list<charT> il);
```

23 Effects: Calls append(il.begin(), il.size()).

24 Returns: *this.

```
void push_back(charT c);
```

25 Effects: Equivalent to append(static_cast<size_type>(1), c).

# 24.3.2.6.3 basic_string::assign [string.assign]

```
basic_string& assign(const basic_string& str);
```

1 Effects: Equivalent to *this = str.