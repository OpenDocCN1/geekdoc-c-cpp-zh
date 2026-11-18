
- (10.1) If r == codecvt_base::error then fail.
- (10.2) If r == codecvt_base::noconv then output characters from b up to (and not including) p.
- (10.3) If r == codecvt_base::partial then output to the file characters from xbuf up to xbuf_end, and repeat writing characters from end to p. If output fails, fail (without repeating).
- (10.4) Otherwise output from xbuf to xbuf_end, and fail if output fails. At this point if b != p and b == end (xbuf isn't large enough) then increase XSIZE and repeat from the beginning.

Returns: traits::not_eof(c) to indicate success, and traits::eof() to indicate failure. If is_open() == false, the function always fails.

```
basic_streambuf* setbuf(char_type* s, streamsize n) override;
```

Effects: If setbuf(0, 0) is called on a stream before any I/O has occurred on that stream, the stream becomes unbuffered. Otherwise the results are implementation-defined. "Unbuffered" means that pbase() and pptr() always return null and output to the file should appear as soon as possible.

```
pos_type seekoff(off_type off, ios_base::seekdir way,
ios_base::openmode which
= ios_base::in | ios_base::out) override;
```

Effects: Let width denote a_codecvt.encoding(). If is_open() == false, or off != 0 && width < 0, then the positioning operation fails. Otherwise if way == basic_ios::cur or off == 0, and if the last operation was output, then update the output sequence and write any unshift sequence. Next, seek to the new position: if width > 0, call fseek(file, width * off, whence), otherwise call fseek(file, 0, whence).

Remarks: "The last operation was output" means either the last virtual operation was overflow or the put buffer is non-empty. "Write any unshift sequence" means, if width is less than zero then call a_codecvt.unshift(state, xbuf, xbuf+XSIZE, xbuf_end) and output the resulting unshift sequence. The function determines one of three values for the argument whence, of type int, as indicated in Table 118.

| way Value | stdio Equivalent |
|---|---|
| basic_ios::beg | SEEK_SET |
| basic_ios::cur | SEEK_CUR |
| basic_ios::end | SEEK_END |

Returns: A newly constructed pos_type object that stores the resultant stream position, if possible. If the positioning operation fails, or if the object cannot represent the resultant stream position, returns pos_type(off_type(-1)).

```
pos_type seekpos(pos_type sp,
ios_base::openmode which
= ios_base::in | ios_base::out) override;
```

Alters the file position, if possible, to correspond to the position stored in sp (as described below). Altering the file position performs as follows:
1. if (om & ios_base::out) != 0, then update the output sequence and write any unshift sequence;
2. set the file position to sp as if by a call to fsetpos;
3. if (om & ios_base::in) != 0, then update the input sequence;

where om is the open mode passed to the last call to open(). The operation fails if is_open() returns false.

If sp is an invalid stream position, or if the function positions neither sequence, the positioning operation fails. If sp has not been obtained by a previous successful call to one of the positioning functions (seekoff or seekpos) on the same file the effects are undefined.

Returns: sp on success. Otherwise returns pos_type(off_type(-1)).

```
int sync() override;
```

Effects: If a put area exists, calls filebuf<charT>::overflow to write the characters to the file, then flushes the file as if by calling fflush(file). If a get area exists, the effect is implementation-defined.

```
void imbue(const locale& loc) override;
```

Requires: If the file is not positioned at its beginning and the encoding of the current locale as determined by a_codecvt.encoding() is state-dependent (25.4.1.4.2) then that facet is the same as the corresponding facet of loc.

Effects: Causes characters inserted or extracted after this call to be converted according to loc until another call of imbue.

Remarks: This may require reconversion of previously converted characters. This in turn may require the implementation to be able to reconstruct the original contents of the file.

## 30.9.3 Class template basic_ifstream [ifstream]

```
namespace std {
template <class charT, class traits = char_traits<charT>>
class basic_ifstream : public basic_istream<charT, traits> {
public:
using char_type = charT;
using int_type = typename traits::int_type;
using pos_type = typename traits::pos_type;
using off_type = typename traits::off_type;
using traits_type = traits;

// 30.9.3.1, constructors
basic_ifstream();
explicit basic_ifstream(const char* s,
ios_base::openmode mode = ios_base::in);
explicit basic_ifstream(const filesystem::path::value_type* s,
ios_base::openmode mode = ios_base::in); // wide systems only; see 30.9.1
explicit basic_ifstream(
const basic_string_view<charT, traits> s,
ios_base::openmode mode = ios_base::in);
explicit basic_ifstream(const filesystem::path& s,
ios_base::openmode mode = ios_base::in);
basic_ifstream(const basic_ifstream& rhs) = delete;
basic_ifstream(basic_ifstream&& rhs);

// 30.9.3.2, assignment and swap
basic_ifstream& operator=(const basic_ifstream& rhs) = delete;
basic_ifstream& operator=(basic_ifstream&& rhs);
void swap(basic_ifstream& rhs);

// 30.9.3.3, members
basic_filebuf<charT, traits>* rdbuf() const;
bool is_open() const;
void open(const char* s, ios_base::openmode mode = ios_base::in);
void open(const filesystem::path::value_type* s,
         ios_base::openmode mode = ios_base::in); // wide systems only; see 30.9.1
void open(const string& s, ios_base::openmode mode = ios_base::in);
void open(const filesystem::path& s, ios_base::openmode mode = ios_base::in);
void close();
private:
  basic_filebuf<charT, traits> sb; // exposition only
};
template <class charT, class traits>
void swap(basic_ifstream<charT, traits>& x,
          basic_ifstream<charT, traits>& y);
}
```

1 The class basic_ifstream<charT, traits> supports reading from named files. It uses a basic_filebuf<charT, traits> object to control the associated sequence. For the sake of exposition, the maintained data is presented here as:

- (1.1) sb, the filebuf object.

### 30.9.3.1 basic_ifstream constructors [ifstream.cons]

```
basic_ifstream();
```

1 Effects: Constructs an object of class basic_ifstream<charT, traits>, initializing the base class with basic_ifstream<charT, traits>()(sb) (30.7.4.1.1) and initializing sb with basic_filebuf<charT, traits>() (30.9.2.1).

```
explicit basic_ifstream(const char* s,
         ios_base::openmode mode = ios_base::in);
explicit basic_ifstream(const filesystem::path::value_type* s,
         ios_base::openmode mode = ios_base::in); // wide systems only; see 30.9.1
```

2 Effects: Constructs an object of class basic_ifstream<charT, traits>, initializing the base class with basic_ifstream<charT, traits>()(sb) (30.7.4.1.1) and initializing sb with basic_filebuf<charT, traits>() (30.9.2.1), then calls rdbuf()->open(s, mode | ios_base::in). If that function returns a null pointer, calls setstate(failbit).

```
explicit basic_ifstream(const string& s,
         ios_base::openmode mode = ios_base::in);
explicit basic_ifstream(const filesystem::path& s,
         ios_base::openmode mode = ios_base::in);
basic_ifstream(ios_base::openmode mode);
```

3 Effects: The same as basic_ifstream(s.c_str(), mode).

```
basic_ifstream(basic_ifstream&& rhs);
```

4 Effects: Move constructs from the rvalue rhs. This is accomplished by move constructing the base class, and the contained basic_filebuf. Next basic_ifstream<charT, traits>::set_rdbuf(&sb) is called to install the contained basic_filebuf.

### 30.9.3.2 Assign and swap [fstream.assign]

```
basic_ifstream& operator=(basic_ifstream&& rhs);
```

1 Effects: Move assigns the base and corresponding members of *this from the base and corresponding members of rhs.

2 Returns: *this.

```
void swap(basic_ifstream& rhs);
```

3 Effects: Exchanges the state of *this and rhs by calling basic_istream<charT, traits>::swap(rhs) and sb.swap(rhs.sb).

```
template<class charT, class traits>
void swap(basic_ifstream<charT, traits>& x,
       basic_ifstream<charT, traits>& y);
```

4 Effects: As if by x.swap(y).

### 30.9.3.3 Member functions

```
basic_filebuf<charT, traits>* rdbuf() const;
```

1 Returns: const_cast<basic_filebuf<charT, traits>*>(&sb).

```
bool is_open() const;
```

2 Returns: rdbuf()->is_open().

```
void open(const char* s, ios_base::openmode mode = ios_base::in);
void open(const filesystem::path::value_type* s,
       ios_base::openmode mode = ios_base::in); // wide systems only; see 30.9.1
```

3 Effects: Calls rdbuf()->open(s, mode | ios_base::in). If that function does not return a null pointer calls clear(), otherwise calls setstate(failbit) (which may throw ios_base::failure) (30.5.5.4).

```
void open(const string& s, ios_base::openmode mode = ios_base::in);
void open(const filesystem::path& s, ios_base::openmode mode = ios_base::in);
```

4 Effects: Calls open(s.c_str(), mode).

```
void close();
```

5 Effects: Calls rdbuf()->close() and, if that function returns a null pointer, calls setstate(failbit) (which may throw ios_base::failure) (30.5.5.4).

## 30.9.4 Class template basic_ofstream

```
namespace std {
template<class charT, class traits = char_traits<charT>>
class basic_ofstream : public basic_ostream<charT, traits> {
public:
    using char_type = charT;
    using int_type = typename traits::int_type;
    using pos_type = typename traits::pos_type;
    using off_type = typename traits::off_type;
    using traits_type = traits;
```

```
// 30.9.4.1, constructors
```

```
basic_ofstream();
explicit basic_ofstream(const char* s,
                      ios_base::openmode mode = ios_base::out);
explicit basic_ofstream(const filesystem::path::value_type* s,
                      ios_base::openmode mode = ios_base::out); // wide systems only; see 30.9.1
explicit basic_ofstream(const string& s,
                      ios_base::openmode mode = ios_base::out);
```
