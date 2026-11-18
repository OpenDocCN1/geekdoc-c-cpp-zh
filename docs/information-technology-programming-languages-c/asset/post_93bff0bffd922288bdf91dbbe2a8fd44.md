
```
// 30.6.3.2.2, buffer and positioning
basic_streambuf* pubsetbuf(char_type* s, streamsize n);
pos_type pubseekoff(off_type off, ios_base::seekdir way,
ios_base::openmode which
= ios_base::in | ios_base::out);
pos_type pubseekpos(pos_type sp,
ios_base::openmode which
= ios_base::in | ios_base::out);
int pubsync();

// Get and put areas
// 30.6.3.2.3, get area
streamsize in_avail();
int_type snextc();
int_type sbumpc();
int_type sgetc();
streamsize sgetn(char_type* s, streamsize n);

// 30.6.3.2.4, putback
int_type sputbackc(char_type c);
int_type sungetc();

// 30.6.3.2.5, put area
int_type sputc(char_type c);
streamsize sputn(const char_type* s, streamsize n);

protected:
basic_streambuf();
basic_streambuf(const basic_streambuf& rhs);
basic_streambuf& operator=(const basic_streambuf& rhs);
void swap(basic_streambuf& rhs);

// 30.6.3.3.2, get area access
char_type* eback() const;
char_type* gptr() const;
char_type* egptr() const;
void gbump(int n);
void setg(char_type* gbeg, char_type* gnext, char_type* gend);

// 30.6.3.3.3, put area access
char_type* pbase() const;
char_type* pptr() const;
char_type* epptr() const;
void pbump(int n);
void setp(char_type* pbeg, char_type* pend);

// 30.6.3.3.4, virtual functions
// 30.6.3.4.1, locales
virtual void imbue(const locale& loc);

// 30.6.3.4.2, buffer management and positioning
virtual basic_streambuf* setbuf(char_type* s, streamsize n);
virtual pos_type seekoff(off_type off, ios_base::seekdir way,
ios_base::openmode which
= ios_base::in | ios_base::out);
virtual pos_type seekpos(pos_type sp,
ios_base::openmode which
= ios_base::in | ios_base::out);

virtual int sync() = 0;

// 30.6.3.4.3, get area
virtual streamsize showmanyc();
virtual streamsize xsgetn(char_type* s, streamsize n);
virtual int_type underflow();
virtual int_type uflow();

// 30.6.3.4.4, putback
virtual int_type pbackfail(int_type c = traits::eof());

// 30.6.3.4.5, put area
virtual streamsize xsputn(const char_type* s, streamsize n);
virtual int_type overflow(int_type c = traits::eof());
```

The class template basic_streambuf serves as an abstract base class for deriving various stream buffers whose objects each control two character sequences: a character input sequence and a character output sequence.

## 30.6.3.1 basic_streambuf constructors [streambuf.cons]

```
basic_streambuf();
```

- (1) Effects: Constructs an object of class basic_streambuf<charT, traits> and initializes:299

- all its pointer member objects to null pointers,

- the getloc() member to a copy the global locale, locale(), at the time of construction.

- (2) Remarks: Once the getloc() member is initialized, results of calling locale member functions, and of members of facets so obtained, can safely be cached until the next time the member imbue is called.

```
basic_streambuf(const basic_streambuf& rhs);
```

- (3) Effects: Constructs a copy of rhs.

- (4) Postconditions:

- (4.1) — eback() == rhs.eback()
- (4.2) — gptr() == rhs.gptr()
- (4.3) — egptr() == rhs.egptr()
- (4.4) — pbase() == rhs.pbase()
- (4.5) — pptr() == rhs.pptr()
- (4.6) — epptr() == rhs.epptr()
- (4.7) — getloc() == rhs.getloc()

```
~basic_streambuf();
```

- (5) Effects: None.

299) The default constructor is protected for class basic_streambuf to assure that only objects for classes derived from this class may be constructed.

## 30.6.3.2 basic_streambuf public member functions

### 30.6.3.2.1 Locales

```
locale pubimbue(const locale& loc);
```

- 1 Postconditions: loc == getloc().

- 2 Effects: Calls imbue(loc).

- 3 Returns: Previous value of getloc().

```
locale getloc() const;
```

- 4 Returns: If pubimbue() has ever been called, then the last value of loc supplied, otherwise the current global locale, locale(), in effect at the time of construction. If called after pubimbue() has been called but before pubimbue has returned (i.e., from within the call of imbue()) then it returns the previous value.

### 30.6.3.2.2 Buffer management and positioning

```
basic_streambuf* pubsetbuf(char_type* s, streamsize n);
```

- 1 Returns: setbuf(s, n).

```
pos_type pubseekoff(off_type off, ios_base::seekdir way,
ios_base::openmode which
= ios_base::in | ios_base::out);
```

- 2 Returns: seekoff(off, way, which).

```
pos_type pubseekpos(pos_type sp,
ios_base::openmode which
= ios_base::in | ios_base::out);
```

- 3 Returns: seekpos(sp, which).

```
int pubsync();
```

- 4 Returns: sync().

### 30.6.3.2.3 Get area

```
streamsize in_avail();
```

- 1 Returns: If a read position is available, returns egptr() - gptr(). Otherwise returns showmanyc() (30.6.3.4.3).

```
int_type snextc();
```

- 2 Effects: Calls sbumpc().

- 3 Returns: If that function returns traits::eof(), returns traits::eof(). Otherwise, returns sgetc().

```
int_type sbumpc();
```

- 4 Returns: If the input sequence read position is not available, returns uflow(). Otherwise, returns traits::to_int_type(*gptr()) and increments the next pointer for the input sequence.

```
int_type sgetc();
```

- 5 Returns: If the input sequence read position is not available, returns underflow(). Otherwise, returns traits::to_int_type(*gptr()).

```
streamsize sgetn(char_type* s, streamsize n);
```

- 6 Returns: xsgetn(s, n).

### 30.6.3.2.4 Putback

```
int_type sputbackc(char_type c);
```

- 1 Returns: If the input sequence putback position is not available, or if traits::eq(c, gptr()[-1]) is false, returns pbackfail(traits::to_int_type(c)). Otherwise, decrements the next pointer for the input sequence and returns traits::to_int_type(*gptr()).

```
int_type sungetc();
```

- 2 Returns: If the input sequence putback position is not available, returns pbackfail(). Otherwise, decrements the next pointer for the input sequence and returns traits::to_int_type(*gptr()).

### 30.6.3.2.5 Put area

```
int_type sputc(char_type c);
```

- 1 Returns: If the output sequence write position is not available, returns overflow(traits::to_int_type(c)). Otherwise, stores c at the next pointer for the output sequence, increments the pointer, and returns traits::to_int_type(c).

```
streamsize sputn(const char_type* s, streamsize n);
```

- 2 Returns: xsputn(s, n).

## 30.6.3.3 basic_streambuf protected member functions

### 30.6.3.3.1 Assignment

```
basic_streambuf& operator=(const basic_streambuf& rhs);
```

- 1 Effects: Assigns the data members of rhs to *this.

- 2 Postconditions:

- (2.1) — eback() == rhs.eback()
- (2.2) — gptr() == rhs.gptr()
- (2.3) — egptr() == rhs.egptr()
- (2.4) — pbase() == rhs.pbase()
- (2.5) — pptr() == rhs.pptr()
- (2.6) — epptr() == rhs.epptr()
- (2.7) — getloc() == rhs.getloc()

- 3 Returns: *this.

```
void swap(basic_streambuf& rhs);
```

- 4 Effects: Swaps the data members of rhs and *this.

### 30.6.3.3.2 Get area access

```
char_type* eback() const;
```

- 1 Returns: The beginning pointer for the input sequence.

```
char_type* gptr() const;
```

- 2 Returns: The next pointer for the input sequence.

```
char_type* egptr() const;
```

- 3 Returns: The end pointer for the input sequence.

```
void gbump(int n);
```

- 4 Effects: Adds n to the next pointer for the input sequence.

```
void setg(char_type* gbeg, char_type* gnext, char_type* gend);
```

- 5 Postconditions: gbeg == eback(), gnext == gptr(), and gend == egptr().

### 30.6.3.3.3 Put area access [streambuf.put.area]

```
char_type* pbase() const;
```

- 1 Returns: The beginning pointer for the output sequence.

```
char_type* pptr() const;
```

- 2 Returns: The next pointer for the output sequence.

```
char_type* epptr() const;
```

- 3 Returns: The end pointer for the output sequence.

```
void pbump(int n);
```

- 4 Effects: Adds n to the next pointer for the output sequence.

```
void setp(char_type* pbeg, char_type* pend);
```

- 5 Postconditions: pbeg == pbase(), pptr() == pbeg, and pend == epptr().

## 30.6.3.4 basic_streambuf virtual functions [streambuf.virtuals]

### 30.6.3.4.1 Locales [streambuf.virt.locales]

```
void imbue(const locale&);
```

- 1 Effects: Change any translations based on locale.

- 2 Remarks: Allows the derived class to be informed of changes in locale at the time they occur. Between invocations of this function a class derived from streambuf can safely cache results of calls to locale functions and to members of facets so obtained.

- 3 Default behavior: Does nothing.

### 30.6.3.4.2 Buffer management and positioning [streambuf.virt.buffer]

```
basic_streambuf* setbuf(char_type* s, streamsize n);
```

- 1 Effects: Influences stream buffering in a way that is defined separately for each class derived from basic_streambuf in this Clause (30.8.2.4, 30.9.2.4).

- 2 Default behavior: Does nothing. Returns this.

```
pos_type seekoff(off_type off, ios_base::seekdir way,
ios_base::openmode which
= ios_base::in | ios_base::out);
```
