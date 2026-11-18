```
basic_string<charT,traits,Allocator>& operator=(const charT* s);
25 Returns: *this = basic_string<charT,traits,Allocator>(s).
26 Remarks: Uses traits::length().
basic_string<charT,traits,Allocator>& operator=(charT c);
27 Returns: *this = basic_string<charT,traits,Allocator>(1,c).
basic_string& operator=(initializer_list<charT> il);
28 Effects: *this = basic_string(il).
29 Returns: *this.
```

# 21.4.3 basic_string iterator support [string.iterators]

```
iterator begin() noexcept;
const_iterator begin() const noexcept;
const_iterator cbegin() const noexcept;
1 Returns: An iterator referring to the first character in the string.
iterator end() noexcept;
const_iterator end() const noexcept;
const_iterator cend() const noexcept;
2 Returns: An iterator which is the past-the-end value.
reverse_iterator rbegin() noexcept;
const_reverse_iterator rbegin() const noexcept;
const_reverse_iterator crbegin() const noexcept;
3 Returns: An iterator which is semantically equivalent to reverse_iterator(end()).
reverse_iterator rend() noexcept;
const_reverse_iterator rend() const noexcept;
const_reverse_iterator crend() const noexcept;
4 Returns: An iterator which is semantically equivalent to reverse_iterator(begin()).
```

# 21.4.4 basic string capacity [string.capacity]

```
size_type size() const noexcept;
1 Returns: A count of the number of char-like objects currently in the string.
2 Complexity: constant time.
size_type length() const noexcept;
3 Returns: size().
size_type max_size() const noexcept;
4 Returns: The size of the largest possible string.
5 Complexity: constant time.
```