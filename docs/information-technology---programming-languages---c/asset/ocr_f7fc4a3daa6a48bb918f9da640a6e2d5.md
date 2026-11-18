Effects: Move constructs from the rvalue rhs. It is implementation-defined whether the sequence pointers in *this (eback(), egptr(), epptr()), pback(), epptr()) obtain the values which rhs had. Whether they do or not, *this and rhs reference separate buffers (if any at all) after the construction. The openmode, locale and any other state of rhs is also copied.

Postconditions: Let rhs_p refer to the state of rhs just prior to this construction and let rhs_a refer to the state of rhs just after this construction.

+   - str() == rhs_p.str()
+   - pback() == rhs_p.pback() - rhs_p.eback()
+   - egptr() - eback() == rhs_p.egptr() - rhs_p.eback()
+   - pptr() - pbase() == rhs_p.pptr() - rhs_p.pbase()
+   - epptr() - pbase() == rhs_p.epptr() - rhs_p.pbase()
+   - if (eback()) eback() != rhs_a.eback()
+   - if (egptr()) egptr() != rhs_a.egptr()
+   - if (egptr()) egptr() == rhs_a.egptr()
+   - if (pbase()) pbase() != rhs_a.pbase()
+   - if (pptr()) pptr() != rhs_a.pptr()
+   - if (epptr()) epptr() != rhs_a.epptr()

# 27.8.2.2 Assign and swap

```
basic_stringbuf& operator=(basic_stringbuf&& rhs);
```

Effects: After the move assignment *this has the observable state it would have had if it had been move constructed from rhs (see 27.8.2.1).

Returns: *this.

```
void swap(basic_stringbuf& rhs);
```

Effects: Exchanges the state of *this and rhs.

```
template<class charT, class traits, class Allocator>
void swap(basic_stringbuf<charT, traits, Allocator>& x,
         basic_stringbuf<charT, traits, Allocator>& y);
```

Effects: x.swap(y).

# 27.8.2.3 Member functions

```
basic_string<char,traits,Allocator> str() const;
```

Returns: A basic_string object whose content is equal to the basic_stringbuf underlying character sequence. If the basic_stringbuf was created only in input mode, the resultant basic_string contains the character sequence in the range [eback(), egptr()). If the basic_stringbuf was created with which & ios_base::out being true then the resultant basic_string contains the character sequence in the range [pbase(), high_mark), where high_mark represents the position one past the highest initialized character in the buffer. Characters can be initialized by writing to the stream, by constructing the basic_stringbuf with a basic_string, or by calling the str(basic_string)