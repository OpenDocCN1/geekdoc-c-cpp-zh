```
basic_string& replace(const_iterator i1, const_iterator i2,
                          const basic_string& str);
basic_string& replace(const_iterator i1, const_iterator i2, const charT* s,
                          size_type n);
basic_string& replace(const_iterator i1, const_iterator i2, const charT* s);
basic_string& replace(const_iterator i1, const_iterator i2,
                          size_type n, charT c);
template<class InputIterator>
basic_string& replace(const_iterator i1, const_iterator i2,
                          InputIterator j1, InputIterator j2);
basic_string& replace(const_iterator, const_iterator, initializer_list<charT>);
size_type copy(charT* s, size_type n, size_type pos = 0) const;
void swap(basic_string& str);
// 21.4.7, string operations:
const charT* c_str() const noexcept;
const charT* data() const noexcept;
allocator_type get_allocator() const noexcept;
size_type find(const basic_string& str, size_type pos = 0) const noexcept;
size_type find(const charT* s, size_type pos, size_type n) const;
size_type find(const charT* s, size_type pos = 0) const;
size_type find(charT c, size_type pos = 0) const noexcept;
size_type rfind(const basic_string& str, size_type pos = npos) const noexcept;
size_type rfind(const charT* s, size_type pos, size_type n) const;
size_type rfind(const charT* s, size_type pos = npos) const;
size_type rfind(charT c, size_type pos = npos) const noexcept;
size_type find_first_of(const basic_string& str,
                            size_type pos = 0) const noexcept;
size_type find_first_of(const charT* s,
                            size_type pos, size_type n) const;
size_type find_first_of(const charT* s, size_type pos = 0) const;
size_type find_first_of(charT c, size_type pos = 0) const noexcept;
size_type find_last_of(const basic_string& str,
                           size_type pos = npos) const noexcept;
size_type find_last_of(const charT* s,
                           size_type pos, size_type n) const;
size_type find_last_of(const charT* s, size_type pos = npos) const;
size_type find_last_of(charT c, size_type pos = npos) const noexcept;
size_type find_first_not_of(const basic_string& str,
                                size_type pos = 0) const noexcept;
size_type find_first_not_of(const charT* s, size_type pos,
                                size_type n) const;
size_type find_first_not_of(const charT* s, size_type pos = 0) const;
size_type find_first_not_of(charT c, size_type pos = 0) const noexcept;
size_type find_last_not_of(const basic_string& str,
                               size_type pos = npos) const noexcept;
size_type find_last_not_of(const charT* s, size_type pos,
                               size_type n) const;
size_type find_last_not_of(const charT* s,
                               size_type pos = npos) const;
```