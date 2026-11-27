+   (5.4) — pptr() - pbase() == rhs_p.pptr() - rhs_p.pbase()
+   (5.5) — epptr() - pbase() == rhs_p.epptr() - rhs_p.pbase()
+   (5.6) — if (ebase()) ebase() != rhs.a_ebase()
+   (5.7) — if (gptr()) gptr() != rhs.a_gptr()
+   (5.8) — if (egptr()) egptr() != rhs.a_egptr()
+   (5.9) — if (pbase()) pbase() != rhs.a_pbase()
+   (5.10) — if (pptr()) pptr() != rhs.a_pptr()
+   (5.11) — if (epptr()) epptr() != rhs.a_epptr()

# 27.8.2.2 Assign and swap [stringbuf.assign]

```
basic_stringbuf operator=(basic_stringbuf&& rhs);
```

1 Effects: After the move assignment *this has the observable state it would have had if it had been move constructed from rhs (see 27.8.2.1).

2 Returns: *this.

```
void swap(basic_stringbuf& rhs);
```

3 Effects: Exchanges the state of *this and rhs.

```
template <class charT, class traits, class Allocator>
void swap(basic_stringbuf<charT, traits, Allocator>& x,
          basic_stringbuf<charT, traits, Allocator>& y);
```

4 Effects: As if by x.swap(y).

# 27.8.2.3 Member functions [stringbuf.members]

```
basic_string<charT, traits, Allocator> str() const;
```

1 Returns: A basic_string object whose content is equal to the basic_stringbuf underlying character sequence. If the basic_stringbuf was created only in input mode, the resultant basic_string contains the character sequence in the range [eback(), egptr()). If the basic_stringbuf was created with which & ios_base::out being nonzero then the resultant basic_string contains the character sequence in the range [pbase(), high_mark), where high_mark represents the position one past the highest initialized character in the buffer. Characters can be initialized by writing to the stream, by constructing the basic_stringbuf with a basic_string, or by calling the str(basic_string) member function. In the case of calling the str(basic_string) member function, all characters initialized prior to the call are now considered uninitialized (except for those characters re-initialized by the new basic_string). Otherwise the basic_stringbuf has been created in neither input nor output mode and a zero length basic_string is returned.

```
void str(const basic_string<charT, traits, Allocator>& s);
```

2 Effects: Copies the content of s into the basic_stringbuf underlying character sequence and initializes the input and output sequences according to mode.

3 Postconditions: If mode & ios_base::out is nonzero, pbase() points to the first underlying character and epptr() == pbase() + s.size() holds; in addition, if mode & ios_base::ate is nonzero, pptr() == pbase() + s.size() holds, otherwise pptr() == pbase() is true. If mode & ios_base::in is nonzero, eback() points to the first underlying character, and both gptr() == eback() and egptr() == eback() + s.size() hold.

# 27.8.2.4 Overridden virtual functions [stringbuf.virtuals]