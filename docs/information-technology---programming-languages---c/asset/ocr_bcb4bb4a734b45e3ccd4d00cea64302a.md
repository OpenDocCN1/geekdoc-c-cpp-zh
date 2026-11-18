```
// 27.8.2.3 Get and set:
basic_string<charT, traits, Allocator> str() const;
void str(const basic_string<charT, traits, Allocator>& s);
protected:// 27.8.2.4 Overridden virtual functions:
virtual int_type underflow();
virtual int_type pbackfail(int_type c = traits::eof());
virtual int_type overflow(int_type c = traits::eof());
virtual basic_stringbuf<charT, traits>* setbuf(charT*, streamsize);

virtual pos_type seekoff(off_type off, ios_base::seekdir way,
    ios_base::openmode which =
    ios_base::in | ios_base::out);
virtual pos_type seekpos(pos_type sp,
    ios_base::openmode which =
    ios_base::in | ios_base::out);

private:
ios_base::openmode mode; // exposition only
};
template <class charT, class traits, class Allocator>
void swap(basic_stringbuf<charT, traits, Allocator>& x,
    basic_stringbuf<charT, traits, Allocator>& y);
}
```

1 The class basic_stringbuf is derived from basic_streambuf to associate possibly the input sequence and possibly the output sequence with a sequence of arbitrary characters. The sequence can be initialized from, or made available as, an object of class basic_string.

2 For the sake of exposition, the maintained data is presented here as:
— ios_base::openmode mode, has in set if the input sequence can be read, and out set if the output sequence can be written.

# 27.8.2.1 basic_stringbuf constructors [stringbuf.cons]

```
explicit basic_stringbuf(ios_base::openmode which =
    ios_base::in | ios_base::out);
```

+   1 Effects: Constructs an object of class basic_stringbuf, initializing the base class with basic_streambuf() (27.6.3.1), and initializing mode with which.

+   2 Postcondition: str() == "".

```
explicit basic_stringbuf(const basic_string<charT, traits, Allocator>& s,
    ios_base::openmode which = ios_base::in | ios_base::out);
```

+   3 Effects: Constructs an object of class basic_stringbuf, initializing the base class with basic_streambuf() (27.6.3.1), and initializing mode with which. Then calls str(s).

```
basic_stringbuf(basic_stringbuf& rhs);
```

§ 27.8.2.1