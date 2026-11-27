
ios_base& nouppercase(ios_base& str);

ios_base& unitbuf (ios_base& str);
ios_base& nounitbuf (ios_base& str);

// 27.5.6.2, adjustfield
ios_base& internal (ios_base& str);
ios_base& left (ios_base& str);
ios_base& right (ios_base& str);

// 27.5.6.3, basefield
ios_base& dec (ios_base& str);
ios_base& hex (ios_base& str);
ios_base& oct (ios_base& str);

// 27.5.6.4, floatfield
ios_base& fixed (ios_base& str);
ios_base& scientific (ios_base& str);
ios_base& hexfloat (ios_base& str);
ios_base& defaultfloat (ios_base& str);

// 27.5.6.5, error reporting
enum class io_errc {
    stream = 1
};

template <> struct is_error_code_enum<io_errc> : public true_type { };
error_code make_error_code(io_errc e) noexcept;
error_condition make_error_condition(io_errc e) noexcept;
const error_category& iostream_category() noexcept;

## 27.5.2 Types

using streamoff = implementation-defined;

1 The type streamoff is a synonym for one of the signed basic integral types of sufficient size to represent the maximum possible file size for the operating system.290

using streamsize = implementation-defined;

2 The type streamsize is a synonym for one of the signed basic integral types. It is used to represent the number of characters transferred in an I/O operation, or the size of I/O buffers.291

## 27.5.3 Class ios_base

```
namespace std {
class ios_base {
public:
class failure; // see below

// 27.5.3.1.2, fmtflags
using fmtflags = T1;
```

290) Typically long long.
291) streamsize is used in most places where ISO C would use size_t. Most of the uses of streamsize could use size_t, except for the strstreambuf constructors, which require negative values. It should probably be the signed type corresponding to size_t (which is what Posix calls ssize_t).

```
static constexpr fmtflags boolalpha = unspecified;
static constexpr fmtflags dec = unspecified;
static constexpr fmtflags fixed = unspecified;
static constexpr fmtflags hex = unspecified;
static constexpr fmtflags internal = unspecified;
static constexpr fmtflags left = unspecified;
static constexpr fmtflags oct = unspecified;
static constexpr fmtflags right = unspecified;
static constexpr fmtflags scientific = unspecified;
static constexpr fmtflags showbase = unspecified;
static constexpr fmtflags showpoint = unspecified;
static constexpr fmtflags showpos = unspecified;
static constexpr fmtflags skipws = unspecified;
static constexpr fmtflags unitbuf = unspecified;
static constexpr fmtflags uppercase = unspecified;
static constexpr fmtflags adjustfield = see below;
static constexpr fmtflags basefield = see below;
static constexpr fmtflags floatfield = see below;
```

```
// 27.5.3.1.3, iostate
using iostate = T2;
static constexpr iostate badbit = unspecified;
static constexpr iostate eofbit = unspecified;
static constexpr iostate failbit = unspecified;
static constexpr iostate goodbit = see below;
```

```
// 27.5.3.1.4, openmode
using openmode = T3;
static constexpr openmode app = unspecified;
static constexpr openmode ate = unspecified;
static constexpr openmode binary = unspecified;
static constexpr openmode in = unspecified;
static constexpr openmode out = unspecified;
static constexpr openmode trunc = unspecified;
```

```
// 27.5.3.1.5, seekdir
using seekdir = T4;
static constexpr seekdir beg = unspecified;
static constexpr seekdir cur = unspecified;
static constexpr seekdir end = unspecified;
```

```
class Init;
// 27.5.3.2, fmtflags state
fmtflags flags() const;
fmtflags flags(fmtflags fmtfl);
fmtflags setf(fmtflags fmtfl);
fmtflags setf(fmtflags fmtfl, fmtflags mask);
void unsetf(fmtflags mask);
```

```
streamsize precision() const;
streamsize precision(streamsize prec);
streamsize width() const;
streamsize width(streamsize wide);
```

```
// 27.5.3.3, locales
locale imbued(const locale& loc);
locale getloc() const;

// 27.5.3.5, storage
static int xalloc();
long& iword(int index);
void*& pword(int index);

// destructor:
virtual ~ios_base();

// 27.5.3.6, callbacks:
enum event { erase_event, imbue_event, copyfmt_event };
using event_callback = void (*)(event, ios_base&, int index);
void register_callback(event_callback fn, int index);

ios_base(const ios_base&) = delete;
ios_base& operator=(const ios_base&) = delete;

static bool sync_with_stdio(bool sync = true);

protected:
ios_base();

private:
static int index; // exposition only
long* iarray; // exposition only
void** parray; // exposition only
};
```

- 1 ios_base defines several member types:
  - (1.1) — a type failure, defined as either a class derived from system_error or a synonym for a class derived from system_error;
  - (1.2) — a class Init;
  - (1.3) — three bitmask types, fmtflags, iostate, and openmode;
  - (1.4) — an enumerated type, seekdir.

- 2 It maintains several kinds of data:
  - (2.1) — state information that reflects the integrity of the stream buffer;
  - (2.2) — control information that influences how to interpret (format) input sequences and how to generate (format) output sequences;
  - (2.3) — additional information that is stored by the program for its private use.

- 3 [Note: For the sake of exposition, the maintained data is presented here as:
  - (3.1) — static int index, specifies the next available unique index for the integer or pointer arrays maintained for the private use of the program, initialized to an unspecified value;
  - (3.2) — long* iarray, points to the first element of an arbitrary-length long array maintained for the private use of the program;
  - (3.3) — void** parray, points to the first element of an arbitrary-length pointer array maintained for the private use of the program.
— end note ]

### 27.5.3.1.1 Types [ios.types]

### 27.5.3.1.1.1 Class ios_base::failure [ios::failure]

```
namespace std {
class ios_base::failure : public system_error {
public:
explicit failure(const string& msg, const error_code& ec = io_errc::stream);
explicit failure(const char* msg, const error_code& ec = io_errc::stream);
};
};
```

1 An implementation is permitted to define ios_base::failure as a synonym for a class with equivalent functionality to class ios_base::failure shown in this subclause. [Note: When ios_base::failure is a synonym for another type it shall provide a nested type failure, to emulate the injected class name. — end note] The class failure defines the base class for the types of all objects thrown as exceptions, by functions in the iostreams library, to report errors detected during stream buffer operations.

2 When throwing ios_base::failure exceptions, implementations should provide values of ec that identify the specific reason for the failure. [Note: Errors arising from the operating system would typically be reported as system_category() errors with an error value of the error number reported by the operating system. Errors arising from within the stream library would typically be reported as error_code(io_errc::stream, iostream_category()). — end note]

3 explicit failure(const string& msg, const error_code& ec = io_errc::stream);
Effects: Constructs an object of class failure by constructing the base class with msg and ec.

4 explicit failure(const char* msg, const error_code& ec = io_errc::stream);
Effects: Constructs an object of class failure by constructing the base class with msg and ec.

### 27.5.3.1.2 Type ios_base::fmtflags [ios::fmtflags]

using fmtflags = T1;

1 The type fmtflags is a bitmask type (17.4.2.1.4). Setting its elements has the effects indicated in Table 107.

2 Table fmtflags also defines the constants indicated in Table 108.

### 27.5.3.1.3 Type ios_base::iostate [ios::iostate]

using iostate = T2;

1 The type iostate is a bitmask type (17.4.2.1.4) that contains the elements indicated in Table 109.

2 Type iostate also defines the constant:
- (2.1) — goodbit, the value zero.

### 27.5.3.1.4 Type ios_base::openmode [ios::openmode]

using openmode = T3;

1 The type openmode is a bitmask type (17.4.2.1.4). It contains the elements indicated in Table 110.

### 27.5.3.1.5 Type ios_base::seekdir [ios::seekdir]

using seekdir = T4;
