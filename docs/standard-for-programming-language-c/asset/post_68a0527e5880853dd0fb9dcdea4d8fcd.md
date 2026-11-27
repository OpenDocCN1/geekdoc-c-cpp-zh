
the put buffer is non-empty. “Write any unshift sequence” means, if width < 0 then call a_codecvt.unshift(state, xbuf, xbuf+XSIZE, xbuf_end) and output the resulting unshift sequence. The function determines one of three values for the argument whence, of type int, as indicated in Table 118.

## Table 118 — seekoff effects

| way Value | stdio Equivalent |
|---|---|
| basic_ios::beg | SEEK_SET |
| basic_ios::cur | SEEK_CUR |
| basic_ios::end | SEEK_END |

Returns: A newly constructed pos_type object that stores the resultant stream position, if possible. If the positioning operation fails, or if the object cannot represent the resultant stream position, returns pos_type(off_type(-1)).

```
pos_type seekpos(pos_type sp, ios_base::openmode which = ios_base::in | ios_base::out) override;
```

Alters the file position, if possible, to correspond to the position stored in sp (as described below). Altering the file position performs as follows:

- 1. if (om & ios_base::out) != 0, then update the output sequence and write any unshift sequence;
- 2. set the file position to sp as if by a call to fsetpos;
- 3. if (om & ios_base::in) != 0, then update the input sequence;

where om is the open mode passed to the last call to open(). The operation fails if is_open() returns false.

If sp is an invalid stream position, or if the function positions neither sequence, the positioning operation fails. If sp has not been obtained by a previous successful call to one of the positioning functions (seekoff or seekpos) on the same file the effects are undefined.

Returns: sp on success. Otherwise returns pos_type(off_type(-1)).

```
int sync() override;
```

Effects: If a put area exists, calls filebuf::overflow to write the characters to the file, then flushes the file as if by calling fflush(file). If a get area exists, the effect is implementation-defined.

```
void imbue(const locale& loc) override;
```

Requires: If the file is not positioned at its beginning and the encoding of the current locale as determined by a_codecvt.encoding() is state-dependent (22.4.1.4.2) then that facet is the same as the corresponding facet of loc.

Effects: Causes characters inserted or extracted after after this call to be converted according to loc until another call of imbue.

Remarks: This may require reconversion of previously converted characters. This in turn may require the implementation to be able to reconstruct the original contents of the file.

## 27.9.3 Class template basic_ifstream [ifstream]

```
namespace std {
template <class charT, class traits = char_traits<charT>>
class basic_ifstream : public basic_istream<charT, traits> {
public:
    using char_type      = charT;
    using int_type       = typename traits::int_type;
    using pos_type       = typename traits::pos_type;
    using off_type       = typename traits::off_type;
    using traits_type    = traits;
```

```
// 27.9.3.1 constructors
basic_ifstream();
explicit basic_ifstream(const char* s,
    ios_base::openmode mode = ios_base::in);
explicit basic_ifstream(const string& s,
    ios_base::openmode mode = ios_base::in);
```

```
basic_ifstream(const basic_ifstream& rhs) = delete;
basic_ifstream(basic_ifstream&& rhs);
```

```
// 27.9.3.2 assign and swap
basic_ifstream& operator=(const basic_ifstream& rhs) = delete;
basic_ifstream& operator=(basic_ifstream&& rhs);
void swap(basic_ifstream& rhs);
```

```
// 27.9.3.3 members
basic_filebuf<charT, traits>* rdbuf() const;

bool is_open() const;
void open(const char* s, ios_base::openmode mode = ios_base::in);
void open(const string& s, ios_base::openmode mode = ios_base::in);
void close();

private:
    basic_filebuf<charT, traits> sb; // exposition only
};
```

```
template <class charT, class traits>
void swap(basic_ifstream<charT, traits>& x,
    basic_ifstream<charT, traits>& y);
```

1 The class basic_ifstream<charT, traits> supports reading from named files. It uses a basic_filebuf<charT, traits> object to control the associated sequence. For the sake of exposition, the maintained data is presented here as:

- (1.1) — sb, the filebuf object.

### 27.9.3.1 basic_ifstream constructors

```
basic_ifstream();
```

1 Effects: Constructs an object of class basic_ifstream<charT, traits>, initializing the base class with basic_ifstream(&sb) and initializing sb with basic_filebuf<charT, traits>() (27.7.4.1.1, 27.9.2.1).

```
explicit basic_ifstream(const char* s,
    ios_base::openmode mode = ios_base::in);
```

2 Effects: Constructs an object of class basic_ifstream, initializing the base class with basic_ifstream(&sb) and initializing sb with basic_filebuf<charT, traits>() (27.7.4.1.1, 27.9.2.1), then calls rdbuf()->open(s, mode | ios_base::in). If that function returns a null pointer, calls setstate(failbit).

```
explicit basic_ifstream(const string& s,
    ios_base::openmode mode = ios_base::in);
```

3 Effects: The same as basic_ifstream(s.c_str(), mode).

```
basic_ifstream(basic_ifstream&& rhs);
```

4 Effects: Move constructs from the rvalue rhs. This is accomplished by move constructing the base class, and the constructed basic_filebuf. Next basic_istream<charT, traits>::set_rdbuf(&sb) is called to install the contained basic_filebuf.

### 27.9.3.2 Assign and swap [ifstream.assign]

```
basic_ifstream& operator=(basic_ifstream&& rhs);
```

- 1 Effects: Move assigns the base and members of *this from the base and corresponding members of rhs.
- 2 Returns: *this.

```
void swap(basic_ifstream& rhs);
```

- 3 Effects: Exchanges the state of *this and rhs by calling basic_istream<charT, traits>::swap(rhs) and sb.swap(rhs.sb).

```
template <class charT, class traits>
void swap(basic_ifstream<charT, traits>& x,
    basic_ifstream<charT, traits>& y);
```

- 4 Effects: As if by x.swap(y).

### 27.9.3.3 Member functions [ifstream.members]

```
basic_filebuf<charT, traits>* rdbuf() const;
```

- 1 Returns: const_cast<basic_filebuf<charT, traits>*>(&sb).

```
bool is_open() const;
```

- 2 Returns: rdbuf()->is_open().

```
void open(const char* s, ios_base::openmode mode = ios_base::in);
```

- 3 Effects: Calls rdbuf()->open(s, mode | ios_base::in). If that function does not return a null pointer calls clear(), otherwise calls setstate(failbit) (which may throw ios_base::failure) (27.5.5.4).

```
void open(const string& s, ios_base::openmode mode = ios_base::in);
```

- 4 Effects: Calls open(s.c_str(), mode).

```
void close();
```

- 5 Effects: Calls rdbuf()->close() and, if that function returns a null pointer, calls setstate(failbit) (which may throw ios_base::failure) (27.5.5.4).

## 27.9.4 Class template basic_ofstream [ofstream]

```
namespace std {
template <class charT, class traits = char_traits<charT>>
class basic_ofstream : public basic_ostream<charT, traits> {
public:
    using char_type = charT;
    using int_type = typename traits::int_type;
    using pos_type = typename traits::pos_type;
    using off_type = typename traits::off_type;
    using traits_type = traits;
```

### 27.9.4.1 constructors

```
basic_ofstream();
explicit basic_ofstream(const char* s,
ios_base::openmode mode = ios_base::out);
explicit basic_ofstream(const string& s,
ios_base::openmode mode = ios_base::out);
basic_ofstream(const basic_ofstream& rhs) = delete;
basic_ofstream(basic_ofstream&& rhs);
```

### 27.9.4.2 assign and swap

```
basic_ofstream& operator=(const basic_ofstream& rhs) = delete;
basic_ofstream& operator=(basic_ofstream&& rhs);
void swap(basic_ofstream& rhs);
```

### 27.9.4.3 members

```
basic_filebuf<charT, traits>* rdbuf() const;
bool is_open() const;
void open(const char* s, ios_base::openmode mode = ios_base::out);
void open(const string& s, ios_base::openmode mode = ios_base::out);
void close();
private:
basic_filebuf<charT, traits> sb; // exposition only
};
```

```
template <class charT, class traits>
void swap(basic_ofstream<charT, traits>& x,
basic_ofstream<charT, traits>& y);
}
```

1 The class basic_ofstream<charT, traits> supports writing to named files. It uses a basic_filebuf<charT, traits> object to control the associated sequence. For the sake of exposition, the maintained data is presented here as:

- (1.1) — sb, the filebuf object.

### 27.9.4.1 basic_ofstream constructors

basic_ofstream();

- 1 Effects: Constructs an object of class basic_ofstream<charT, traits>, initializing the base class with basic_ofstream(&sb) and initializing sb with basic_filebuf<charT, traits>() (27.7.5.1.1, 27.9.2.1).

```
explicit basic_ofstream(const char* s,
ios_base::openmode mode = ios_base::out);
```

- 2 Effects: Constructs an object of class basic_ofstream<charT, traits>, initializing the base class with basic_ofstream(&sb) and initializing sb with basic_filebuf<charT, traits>() (27.7.5.1.1, 27.9.2.1), then calls rdbuf()->open(s, mode | ios_base::out). If that function returns a null pointer, calls setstate(failbit).
