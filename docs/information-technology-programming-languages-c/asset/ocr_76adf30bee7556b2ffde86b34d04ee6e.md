```
val = static_cast<int>(ival);
}
setstate(err);
```

# ## 30.7.4.2.3 basic_istream::operator>> [istream.extractors]

```
basic_istream<charT, traits>&
operator>>(basic_istream<charT, traits>& (*pf)(basic_istream<charT, traits>&));
```

+   1 Effects: None. This extractor does not behave as a formatted input function (as described in 30.7.4.2.1).

+   2 Returns: pf(*this).308

```
basic_istream<charT, traits>&
operator>>(basic_ios<charT, traits>& (*pf)(basic_ios<charT, traits>&));
```

+   3 Effects: Calls pf(*this). This extractor does not behave as a formatted input function (as described in 30.7.4.2.1).

+   4 Returns: *this.

```
basic_istream<charT, traits>&
operator>>(ios_base& (*pf)(ios_base&));
```

+   5 Effects: Calls pf(*this).309 This extractor does not behave as a formatted input function (as described in 30.7.4.2.1).

+   6 Returns: *this.

```
template<class charT, class traits>
basic_istream<charT, traits>& operator>>(basic_istream<charT, traits>& in, charT* s);
template<class charT>
basic_istream<charT, traits>& operator>>(basic_istream<charT, traits>& in, unsigned char* s);
template<class charT>
basic_istream<charT, traits>& operator>>(basic_istream<charT, traits>& in, signed char* s);
```

+   7 Effects: Behaves like a formatted input member (as described in 30.7.4.2.1) of in. After a sentry object is constructed, operator>> extracts characters and stores them into successive locations of an array whose first element is designated by s. If width() is greater than zero, n is width(). Otherwise n is the number of elements of the largest array of char_type that can store a terminating charT(). n is the maximum number of characters stored.

+   8 Characters are extracted and stored until any of the following occurs:

+   (8.1) — n-1 characters are stored;

+   (8.2) — end of file occurs on the input sequence;

+   (8.3) — letting ct be use_facet<ctype<charT>>(in.getloc()), ct.is(ct.space, c) is true.

+   9 operator>> then stores a null byte (charT()) in the next position, which may be the first position if no characters were extracted. operator>> then calls width(0).

+   10 If the function extracted no characters, it calls setstate(failbit), which may throw ios_base::failure (30.5.5.4).

+   11 Returns: in.

```
template<class charT, class traits>
basic_istream<charT, traits>& operator>>(basic_istream<charT, traits>& in, charT c);
```

> 308) See, for example, the function signature vs(basic_istream&) (30.7.4.4).
> 309) See, for example, the function signature dec(ios_base&) (30.5.6.3).