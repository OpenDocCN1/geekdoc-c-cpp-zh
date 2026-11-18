
```
template <class charT, class traits>
 void swap(basic_filebuf<charT, traits>& x,
 basic_filebuf<charT, traits>& y);
 }
```

The class basic_filebuf<charT, traits> associates both the input sequence and the output sequence with a file.

The restrictions on reading and writing a sequence controlled by an object of class basic_filebuf<charT, traits> are the same as for reading and writing with the C standard library FILEs.

In particular:

- (3.1) — If the file is not open for reading the input sequence cannot be read.
- (3.2) — If the file is not open for writing the output sequence cannot be written.
- (3.3) — A joint file position is maintained for both the input sequence and the output sequence.

An instance of basic_filebuf behaves as described in 30.9.2 provided that traits::pos_type is fpos<traits::state_type>. Otherwise the behavior is undefined.

In order to support file I/O and multibyte/wide character conversion, conversions are performed using members of a facet, referred to as a_codecvt in following sections, obtained as if by const codecvt<charT, char, typename traits::state_type>* a_codecvt = use_facet<codecvt<charT, char, typename traits::state_type>>(getloc());

### 30.9.2.1 basic_filebuf constructors

```
basic_filebuf();
```

Effects: Constructs an object of class basic_filebuf<charT, traits>, initializing the base class with basic_streambuf<charT, traits>() (30.6.3.1).

Postconditions: is_open() == false.

```
basic_filebuf(basic_filebuf&& rhs);
```

Effects: Move constructs from the rvalue rhs. It is implementation-defined whether the sequence pointers in *this (egptr(), gptr(), pbase(), pptr(), epptr()) obtain the values which rhs had. Whether they do or not, *this and rhs reference separate buffers (if any at all) after the construction. Additionally *this references the file which rhs did before the construction, and rhs references no file after the construction. The openmode, locale and any other state of rhs is also copied.

Postconditions: Let rhs_p refer to the state of rhs just prior to this construction and let rhs_a refer to the state of rhs just after this construction.

- (4.1) — is_open() == rhs_p.is_open()
- (4.2) — rhs_a.is_open() == false
- (4.3) — gptr() - eback() == rhs_p.gptr() - rhs_p.eback()
- (4.4) — egptr() - eback() == rhs_p.egptr() - rhs_p.eback()
- (4.5) — pptr() - pbase() == rhs_p.pptr() - rhs_p.pbase()
- (4.6) — epptr() - pbase() == rhs_p.epptr() - rhs_p.pbase()
- (4.7) — if (eback()) eback() == rhs_a.eback()
- (4.8) — if (gptr()) gptr() != rhs_a.gptr()
- (4.9) — if (egptr()) egptr() != rhs_a.egptr()
- if (pbase()) pbase() != rhs_a.pbase()
- if (pptr()) pptr() != rhs_a.pptr()
- if (epptr()) epptr() != rhs_a.epptr()

virtual ~basic_filebuf();

5 Effects: Destroys an object of class basic_filebuf<charT, traits>. Calls close(). If an exception occurs during the destruction of the object, including the call to close(), the exception is caught but not rethrown (see 20.5.5.12).

### 30.9.2.2 Assign and swap

```
basic_filebuf& operator=(basic_filebuf&& rhs);
```

1 Effects: Calls close() then move assigns from rhs. After the move assignment *this has the observable state it would have had if it had been move constructed from rhs (see 30.9.2.1).

2 Returns: *this.

```
void swap(basic_filebuf& rhs);
```

3 Effects: Exchanges the state of *this and rhs.

```
template <class charT, class traits>
void swap(basic_filebuf<charT, traits>& x,
       basic_filebuf<charT, traits>& y);
```

4 Effects: As if by x.swap(y).

### 30.9.2.3 Member functions

```
bool is_open() const;
```

1 Returns: true if a previous call to open succeeded (returned a non-null value) and there has been no intervening call to close.

```
basic_filebuf* open(const char* s, ios_base::openmode mode);
basic_filebuf* open(const filesystem::path::value_type* s,
       ios_base::openmode mode); // wide systems only; see 30.9.1
```

2 Effects: If is_open() != false, returns a null pointer. Otherwise, initializes the filebuf as required. It then opens a file, if possible, whose name is the NTBS (as if by calling fopen(s, modstr)). The NTBS modstr is determined from mode & ~ios_base::ate as indicated in Table 117. If mode is not some combination of flags shown in the table then the open fails.

3 If the open operation succeeds and (mode & ios_base::ate) != 0, positions the file to the end (as if by calling fseek(file, 0, SEEK_END)).327

4 If the repositioning operation fails, calls close() and returns a null pointer to indicate failure.

5 Returns: this if successful, a null pointer otherwise.

```
basic_filebuf* open(const string& s, ios_base::openmode mode);
basic_filebuf* open(const filesystem::path& s, ios_base::openmode mode);
```

6 Returns: open(s.c_str(), mode);

327) The macro SEEK_END is defined, and the function signatures fopen(const char*, const char*) and fseek(FILE*, long, int) are declared, in <cstdio> (30.11.1).

### Table 117 — File open modes

| ios_base flag combination | stdio equivalent |
|---|---|
| binary in out trunc app | |
| + | "w" |
| + + | "a" |
| + + + | "a" |
| + + + | "w" |
| + + + | "r" |
| + + + | "r+" |
| + + + + | "w+" |
| + + + + | "a+" |
| + + + + | "a+" |
| + + + + | "w+" |
| + + | "ab" |
| + + + | "ab" |
| + + + | "ab" |
| + + + | "rb" |
| + + + | "rb" |
| + + + | "r+b" |
| + + + | "r+b" |
| + + + + | "a+b" |
| + + + + | "a+b" |

```
basic_filebuf* close();
```

Effects: If is_open() == false, returns a null pointer. If a put area exists, calls overflow(traits::eof()) to flush characters. If the last virtual member function called on *this (between underflow, overflow, seekoff, and seekpos) was overflow then calls a_codecvt.unshift (possibly several times) to determine a termination sequence, inserts those characters and calls overflow(traits::eof()) again. Finally, regardless of whether any of the preceding calls fails or throws an exception, the function closes the file (as if by calling fclose(file)). If any of the calls made by the function, including fclose, fails, close fails by returning a null pointer. If one of these calls throws an exception, the exception is caught and rethrown after closing the file.

Returns: this on success, a null pointer otherwise.

Postconditions: is_open() == false.

### 30.9.2.4 Overridden virtual functions

[filebuf.virtuals]

```
streampos showmanyc() override;
```

Effects: Behaves the same as basic_streambuf::showmanyc() (30.6.3.4).

Remarks: An implementation might well provide an overriding definition for this function signature if it can determine that more characters can be read from the input sequence.

```
int_type underflow() override;
```

Effects: Behaves according to the description of basic_streambuf<charT, traits>::underflow(), with the specialization that a sequence of characters is read from the input sequence as if by reading from the associated file into an internal buffer (extern_buf) and then as if by doing:

```
char extern_buf[XSIZE];
char* extern_end;
charT intern_buf[SIZE];
charT* intern_end;
codecvt_base::result r =
a_codecvt.in(state, extern_buf, extern_buf+XSIZE, extern_end,
intern_buf, intern_buf+SIZE, intern_end);
```

This shall be done in such a way that the class can recover the position (fpos(t)) corresponding to each character between intern_buf and intern_end. If the value of r indicates that a_codecvt.in() ran out of space in intern_buf, retry with a larger intern_buf.

```
int_type uflow() override;
```

4 Effects: Behaves according to the description of basic_streambuf<charT, traits>::uflow(), with the specialization that a sequence of characters is read from the input with the same method as used by underflow.

```
int_type pbackfail(int_type c = traits::eof()) override;
```

5 Effects: Puts back the character designated by c to the input sequence, if possible, in one of three ways:

- (5.1) — If traits::eq_int_type(c, traits::eof()) returns false and if the function makes a putback position available and if traits::eq(to_char_type(c), gptr() [-1]) returns true, decrements the next pointer for the input sequence, gptr().
Returns: c.

- (5.2) — If traits::eq_int_type(c, traits::eof()) returns false and if the function makes a putback position available and if the function is permitted to assign to the putback position, decrements the next pointer for the input sequence, and stores c there.
Returns: c.

- (5.3) — If traits::eq_int_type(c, traits::eof()) returns true, and if either the input sequence has a putback position available or the function makes a putback position available, decrements the next pointer for the input sequence, gptr().
Returns: traits::not_eof(c).

6 Returns: traits::eof() to indicate failure.

7 Remarks: If is_open() == false, the function always fails.

8 The function does not put back a character directly to the input sequence.

9 If the function can succeed in more than one of these ways, it is unspecified which way is chosen. The function can alter the number of putback positions available as a result of any call.

```
int_type overflow(int_type c = traits::eof()) override;
```

10 Effects: Behaves according to the description of basic_streambuf<charT, traits>::overflow(c), except that the behavior of "consuming characters" is performed by first converting as if by:

```
charT* b = pbase();
charT* p = pptr();
charT* end;
charT xbuf[XSIZE];
char* xbuf_end;
codecvt_base::result r =
a_codecvt.out(state, b, p, end, xbuf, xbuf+XSIZE, xbuf_end);
and then
```
