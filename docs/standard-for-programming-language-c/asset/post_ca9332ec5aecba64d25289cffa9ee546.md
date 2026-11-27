
without completing its actions, otherwise it does not throw anything and treat as an error.

## 27.7.5.1.1 basic_ostream constructors

```
explicit basic_ostream(basic_streambuf<charT, traits>* sb);
```

- 1. Effects: Constructs an object of class basic_ostream, initializing the base class subobject with basic_ios<charT, traits>::init(sb) (27.5.5.2).

- 2. Postconditions: rdbuf() == sb.

```
basic_ostream(basic_ostream&& rhs);
```

- 3. Effects: Move constructs from the rvalue rhs. This is accomplished by default constructing the base class and calling basic_ios<charT, traits>::move(rhs) to initialize the base class.

```
virtual ~basic_ostream();
```

- 4. Effects: Destroys an object of class basic_ostream.

- 5. Remarks: Does not perform any operations on rdbuf().

## 27.7.5.1.2 Class basic_ostream assign and swap

```
basic_ostream& operator=(basic_ostream&& rhs);
```

- 1. Effects: As if by swap(rhs).

- 2. Returns: *this.

```
void swap(basic_ostream& rhs);
```

- 3. Effects: Calls basic_ios<charT, traits>::swap(rhs).

## 27.7.5.1.3 Class basic_ostream::sentry

```
namespace std {
template <class charT, class traits = char_traits<charT>>
class basic_ostream<charT, traits>::sentry {
bool ok_; // exposition only
public:
explicit sentry(basic_ostream<charT, traits>& os);
~sentry();
explicit operator bool() const { return ok_; }
sentry(const sentry&) = delete;
sentry& operator=(const sentry&) = delete;
};
```

- 1. The class sentry defines a class that is responsible for doing exception safe prefix and suffix operations.

```
explicit sentry(basic_ostream<charT, traits>& os);
```

- 2. If os.good() is nonzero, prepares for formatted or unformatted output. If os.tie() is not a null pointer, calls os.tie()->flush(). 318)

- 3. If, after any preparation is completed, os.good() is true, ok_ == true otherwise, ok_ == false. During preparation, the constructor may call setstate(failbit) (which may throw ios_base::failure (27.5.5.4)) 319)

318) The call os.tie()->flush() does not necessarily occur if the function can determine that no synchronization is necessary.

319) The sentry constructor and destructor can also perform additional implementation-dependent operations.

```
~sentry();
```

If (os.flags() & ios_base::unitbuf) && !uncaught_exceptions() && os.good() is true, calls os.rdbuf()->pubsync(). If that function returns -1, sets badbit in os.rdstate() without propagating an exception.

```
explicit operator bool() const;
```

Effects: Returns ok_.

## 27.7.5.1.4 basic_ostream seek members

Each seek member function begins execution by constructing an object of class sentry. It returns by destroying the sentry object.

```
pos_type tellp();
```

Returns: If fail() != false, returns pos_type(-1) to indicate failure. Otherwise, returns rdbuf()->pubseekoff(0, cur, out).

```
basic_ostream<charT, traits>& seekp(pos_type pos);
```

Effects: If fail() != true, executes rdbuf()->pubseekpos(pos, ios_base::out). In case of failure, the function calls setstate(failbit) (which may throw ios_base::failure).

Returns: *this.

```
basic_ostream<charT, traits>& seekp(off_type off, ios_base::seekdir dir);
```

Effects: If fail() != true, executes rdbuf()->pubseekoff(off, dir, ios_base::out). In case of failure, the function calls setstate(failbit) (which may throw ios_base::failure).

Returns: *this.

## 27.7.5.2 Formatted output functions

## 27.7.5.2.1 Common requirements

Each formatted output function begins execution by constructing an object of class sentry. If this object returns true when converted to a value of type bool, the function endeavors to generate the requested output. If the generation fails, then the formatted output function does setstate(ios_base::failbit), which might throw an exception. If an exception is thrown during output, then ios_base::badbit is turned on in *this's error state. If (exceptions()&badbit) != 0 then the exception is rethrown. Whether or not an exception is thrown, the sentry object is destroyed before leaving the formatted output function. If no exception is thrown, the result of the formatted output function is *this.

The descriptions of the individual formatted output functions describe how they perform output and do not mention the sentry object.

If a formatted output function of a stream os determines padding, it does so as follows. Given a charT character sequence seq where charT is the character type of the stream, if the length of seq is less than os.width(), then enough copies of os.fill() are added to this sequence as necessary to pad to a width of os.width() characters. If (os.flags() & ios_base::adjustfield) == ios_base::left is true, the fill characters are placed after the character sequence; otherwise, they are placed before the character sequence.

## 27.7.5.2.2 Arithmetic inserters

```
operator<<(bool val);
operator<<(short val);
operator<<(unsigned short val);
```

320) without causing an ios::failure to be thrown.

```
operator<<(int val);
operator<<(unsigned int val);
operator<<(long val);
operator<<(unsigned long val);
operator<<(long long val);
operator<<(unsigned long long val);
operator<<(float val);
operator<<(double val);
operator<<(long double val);
operator<<(const void* val);
```

Effects: The classes num_get<> and num_put<> handle locale-dependent numeric formatting and parsing. These inserter functions use the imbued locale value to perform numeric formatting. When val is of type bool, long, unsigned long, long long, unsigned long long, double, long double, or const void*, the formatting conversion occurs as if it performed the following code fragment:

```
bool failed = use_facet<
num_put<charT, ostreambuf_iterator<charT, traits>>>
>(getloc()).put(*this, *this, fill(), val).failed();
```

When val is of type short the formatting conversion occurs as if it performed the following code fragment:

```
ios_base::fmtflags baseflags = ios_base::flags() & ios_base::basefield;
bool failed = use_facet<
num_put<charT, ostreambuf_iterator<charT, traits>>>
>(getloc()).put(*this, *this, fill()),
baseflags == ios_base::oct | baseflags == ios_base::hex
? static_cast<long>(static_cast<unsigned short>(val))
: static_cast<long>(val)).failed();
```

When val is of type int the formatting conversion occurs as if it performed the following code fragment:

```
ios_base::fmtflags baseflags = ios_base::flags() & ios_base::basefield;
bool failed = use_facet<
num_put<charT, ostreambuf_iterator<charT, traits>>>
>(getloc()).put(*this, *this, fill()),
baseflags == ios_base::oct | baseflags == ios_base::hex
? static_cast<long>(static_cast<unsigned int>(val))
: static_cast<long>(val)).failed();
```

When val is of type unsigned short or unsigned int the formatting conversion occurs as if it performed the following code fragment:

```
bool failed = use_facet<
num_put<charT, ostreambuf_iterator<charT, traits>>>
>(getloc()).put(*this, *this, fill()),
static_cast<unsigned long>(val)).failed();
```

When val is of type float the formatting conversion occurs as if it performed the following code fragment:

```
bool failed = use_facet<
num_put<charT, ostreambuf_iterator<charT, traits>>>
>(getloc()).put(*this, *this, fill(),
static_cast<double>(val)).failed();
```

The first argument provides an object of the ostreambuf_iterator<> class which is an iterator for class basic_ostream<>. It bypasses ostreams and uses streambufs directly. Class locale relies on these types as its interface to iostreams, since for flexibility it has been abstracted away from direct dependence on ostream. The second parameter is a reference to the base class subobject of type ios_base. It provides formatting specifications such as field width, and a locale from which to obtain other facets. If failed is true then does setstate(ios_base::badbit), which may throw an exception, and returns.

## 27.7.5.2.3 basic_ostream::operator<<

```
basic_ostream<charT, traits>& operator<<(basic_ostream<charT, traits>& (*pf)(basic_ostream<charT, traits>&));
```

- 1. Effects: None. Does not behave as a formatted output function (as described in 27.7.5.2.1).

- 2. Returns: *this.

```
basic_ostream<charT, traits>& operator<<(basic_ios<charT, traits>& (*pf)(basic_ios<charT, traits>&));
```

- 3. Effects: Calls pf(*this). This inserter does not behave as a formatted output function (as described in 27.7.5.2.1).

- 4. Returns: *this.

```
basic_ostream<charT, traits>& operator<<(ios_base& (*pf)(ios_base&));
```

- 5. Effects: Calls pf(*this). This inserter does not behave as a formatted output function (as described in 27.7.5.2.1).

- 6. Returns: *this.

```
basic_ostream<charT, traits>& operator<<(basic_streambuf<charT, traits>* sb);
```

- 7. Effects: Behaves as an unformatted output function (27.7.5.3). After the sentry object is constructed, if sb is null calls setstate(badbit) (which may throw ios_base::failure).

- 8. Gets characters from sb and inserts them in *this. Characters are read from sb and inserted until any of the following occurs:

- (8.1) end-of-file occurs on the input sequence;
- (8.2) inserting in the output sequence fails (in which case the character to be inserted is not extracted);
- (8.3) an exception occurs while getting a character from sb.

- 9. If the function inserts no characters, it calls setstate(failbit) (which may throw ios_base::failure (27.5.5.4)). If an exception was thrown while extracting a character, the function sets failbit in error state, and if failbit is on in exceptions() the caught exception is rethrown.

- 10. Returns: *this.

```
basic_ostream<charT, traits>& operator<<(nullptr_t);
```

- 11. Effects: Equivalent to:
- return *this << s;

- 12. where s is an implementation-defined NTCTS (17.3.15).

## 27.7.5.2.4 Character inserter function templates

321) See, for example, the function signature endl(basic_ostream) (27.7.5.4).
322) See, for example, the function signature dec(ios_base) (27.5.6.3).
