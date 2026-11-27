Requires: s points to an array of at least traits::length(s) + 1 elements of charT.

Effects: Calls assign(s, traits::length(s)).

Returns: *this.

```
basic_string& assign(initializer_list<charT> il);
```

Effects: Calls assign(il.begin(), il.size()).

*this.

```
basic_string& assign(size_type n, charT c);
```

Effects: Equivalent to assign(basic_string(n, c)).

Returns: *this.

```
template<class InputIterator>
basic_string& assign(InputIterator first, InputIterator last);
```

Effects: Equivalent to assign(basic_string(first, last)).

Returns: *this.

# 21.3.2.6.4 basic_string::insert [string.insert]

```
basic_string&
insert(size_type pos,
const basic_string& str);
```

Effects: Equivalent to insert(pos, str.data(), str.size()));

```
basic_string&
insert(size_type pos1,
const basic_string& str,
size_type pos2, size_type n = npos);
```

Throws: out_of_range if pos1 > size() or pos2 > str.size().

Effects: Determines the effective length rlen of the string to insert as the smaller of n and str.size() - pos2 and calls insert(pos1, str.data() + pos2, rlen).

Returns: *this.

```
basic_string& insert(size_type pos, basic_string_view<charT, traits> sv);
```

Effects: Equivalent to: return insert(pos, sv.data(), sv.size()));

```
template<class T>
basic_string& insert(size_type pos1, const T& t,
size_type pos2, size_type n = npos);
```

Throws: out_of_range if pos1 > size() or pos2 > sv.size().

Effects: Creates a variable, sv, as if by basic_string_view<charT, traits> sv = t. Determines the effective length rlen of the string to assign as the smaller of n and sv.size() - pos2 and calls insert(pos1, sv.data() + pos2, rlen).

Remarks: This function shall not participate in overload resolution unless is_convertible_v<const T&, basic_string_view<charT, traits>> is true and is_convertible_v<const T&, const charT&> is false.

Returns: *this.