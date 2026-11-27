
```
template <class charT, class traits = char_traits<charT>,
          class Allocator = allocator<charT>>
class basic_ostringstream;

template <class charT, class traits = char_traits<charT>,
          class Allocator = allocator<charT>>
class basic_stringstream;

template <class charT, class traits = char_traits<charT>>
class basic_filebuf;

template <class charT, class traits = char_traits<charT>>
class basic_ifstream;

template <class charT, class traits = char_traits<charT>>
class basic_ofstream;

template <class charT, class traits = char_traits<charT>>
class basic_fstream;

template <class charT, class traits = char_traits<charT>>
class basic_istreambuf_iterator;

template <class charT, class traits = char_traits<charT>>
class basic_ostreambuf_iterator;

using ios      = basic_ios<char>;
using wios     = basic_ios<wchar_t>;

using streambuf  = basic_streambuf<char>;
using istream    = basic_istream<char>;
using ostream    = basic_ostream<char>;
using iostream   = basic_iostream<char>;

using stringbuf   = basic_stringbuf<char>;
using istringstream = basic_istringstream<char>;
using ostringstream = basic_ostringstream<char>;
using stringstream  = basic_stringstream<char>;

using filebuf   = basic_filebuf<char>;
using ifstream  = basic_ifstream<char>;
using ofstream  = basic_ofstream<char>;
using fstream   = basic_fstream<char>;

using wstreambuf  = basic_streambuf<wchar_t>;
using wistream    = basic_istream<wchar_t>;
using wostream    = basic_ostream<wchar_t>;
using wiostream   = basic_iostream<wchar_t>;

using wstringbuf   = basic_stringbuf<wchar_t>;
using wistringstream = basic_istringstream<wchar_t>;
using wostringstream = basic_ostringstream<wchar_t>;
using wstringstream  = basic_stringstream<wchar_t>;

using wfilebuf   = basic_filebuf<wchar_t>;
using wifstream  = basic_ifstream<wchar_t>;
using wofstream  = basic_ofstream<wchar_t>;
using wfstream   = basic_fstream<wchar_t>;

template <class state> class fpos;

using streampos = fpos<char_traits<char>::state_type>;
using wstreampos = fpos<char_traits<wchar_t>::state_type>;
}
```

- 1 Default template arguments are described as appearing both in <iosfwd> and in the synopsis of other headers but it is well-formed to include both <iosfwd> and one or more of the other headers. 287)

### 27.3.2 Overview

- 1 The class template specialization basic_ios<charT, traits> serves as a virtual base class for the class templates basic_istream, basic_ostream, and class templates derived from them. basic_iostream is a class template derived from both basic_istream<charT, traits> and basic_ostream<charT, traits>.
- 2 The class template specialization basic_streambuf<charT, traits> serves as a base class for class templates basic_stringbuf and basic_filebuf.
- 3 The class template specialization basic_istream<charT, traits> serves as a base class for class templates basic_istringstream and basic_ifstream.
- 4 The class template specialization basic_ostream<charT, traits> serves as a base class for class templates basic_ostringstream and basic_ofstream.
- 5 The class template specialization basic_iostream<charT, traits> serves as a base class for class templates basic_stringstream and basic_fstream.
- 6 Other typedef-names define instances of class templates specialized for char or wchar_t types.
- 7 Specializations of the class template fpos are used for specifying file position information.
- 8 The types streampos and wstreampos are used for positioning streams specialized on char and wchar_t respectively.
- 9 [Note: This synopsis suggests a circularity between streampos and char_traits<char>. An implementation can avoid this circularity by substituting equivalent types. One way to do this might be
  template<class stateT> class fpos { ... }; // depends on nothing
  using _STATE = ... ; // implementation private declaration of stateT
  using streampos = fpos<_STATE>;
  template<> struct char_traits<char> {
  using pos_type = streampos;
  } — end note]

## 27.4 Standard iostream objects

### 27.4.1 Header <iostream> synopsis

```
#include <ios> // see 27.5.1
#include <streambuf> // see 27.6.1
#include <istream> // see 27.7.1
#include <ostream> // see 27.7.2

namespace std {
extern istream cin;
extern ostream cout;
extern ostream cerr;
extern ostream clog;
extern wistream wcin;
extern wostream wcout;
extern wostream wcerr;
extern wostream wclog;
}
```

287) It is the implementation's responsibility to implement headers so that including <iosfwd> and other headers does not violate the rules about multiple occurrences of default arguments.

### 27.4.2 Overview [iostream.objects.overview]

1 In this Clause, the type name FILE refers to the type FILE declared in <cstdio> (27.11.1).

2 The header <iostream> declares objects that associate objects with the standard C streams provided for by the functions declared in <cstdio> (27.11), and includes all the headers necessary to use these objects.

3 The objects are constructed and the associations are established at some time prior to or during the first time an object of class ios_base::Init is constructed, and in any case before the body of main (3.6.1) begins execution.288) The objects are not destroyed during program execution.289) The results of including <iostream> in a translation unit shall be as if <iostream> defined an instance of ios_base::Init with static storage duration.

4 Mixing operations on corresponding wide- and narrow-character streams follows the same semantics as mixing such operations on FILEs, as specified in the C standard library.

5 Concurrent access to a synchronized (27.5.3.4) standard iostream object's formatted and unformatted input (27.4.4.1) and output (27.7.5.1) functions or a standard C stream by multiple threads shall not result in a data race (1.10). [ Note: Users must still synchronize concurrent use of these objects and streams by multiple threads if they wish to avoid interleaved characters. — end note ] See also: ISO C 7.21.2.

### 27.4.3 Narrow stream objects [narrow.stream.objects]

```
istream cin;
```

1 The object cin controls input from a stream buffer associated with the object stdin, declared in <cstdio> (27.11.1).

2 After the object cin is initialized, cin.tie() returns &cout. Its state is otherwise the same as required for basic_ios<char>::init (27.5.5.2).

```
ostream cout;
```

3 The object cout controls output to a stream buffer associated with the object stdout, declared in <cstdio> (27.11.1).

```
ostream cerr;
```

4 The object cerr controls output to a stream buffer associated with the object stderr, declared in <cstdio> (27.11.1).

5 After the object cerr is initialized, cerr.flags() & unitbuf is nonzero and cerr.tie() returns &cout. Its state is otherwise the same as required for basic_ios<char>::init (27.5.5.2).

```
ostream clog;
```

6 The object clog controls output to a stream buffer associated with the object stderr, declared in <cstdio> (27.11.1).

288) If it is possible for them to do so, implementations are encouraged to initialize the objects earlier than required.

289) Constructors and destructors for static objects can access these objects to read input from stdin or write output to stdout or stderr.

### 27.4.4 Wide stream objects

```
wistream wcin;
```

The object wcin controls input from a stream buffer associated with the object stdin, declared in <cstdio> (27.11.1).

After the object wcin is initialized, wcin.tie() returns &wcout. Its state is otherwise the same as required for basic_ios<wchar_t>::init (27.5.5.2).

```
wostream wcout;
```

The object wcout controls output to a stream buffer associated with the object stdout, declared in <cstdio> (27.11.1).

```
wostream wcerr;
```

The object wcerr controls output to a stream buffer associated with the object stderr, declared in <cstdio> (27.11.1).

After the object wcerr is initialized, wcerr.flags() & unitbuf is nonzero and wcerr.tie() returns &wcout. Its state is otherwise the same as required for basic_ios<wchar_t>::init (27.5.5.2).

```
wostream wclog;
```

The object wclog controls output to a stream buffer associated with the object stderr, declared in <cstdio> (27.11.1).

## 27.5 Iostreams base classes

### 27.5.1 Header <ios> synopsis

```
#include <iosfwd> // see 27.3.1

namespace std {
using streamoff = implementation-defined;
using streamsize = implementation-defined;
template <class stateT> class fpos;

class ios_base;
template <class charT, class traits = char_traits<charT>>
class basic_ios;
}
// 27.5.6, manipulators
ios_base& boolalpha (ios_base& str);
ios_base& noboolalpha(ios_base& str);
ios_base& showbase (ios_base& str);
ios_base& noshowbase (ios_base& str);
ios_base& showpoint (ios_base& str);
ios_base& noshowpoint(ios_base& str);
ios_base& showpos (ios_base& str);
ios_base& noshowpos (ios_base& str);
ios_base& skipws (ios_base& str);
ios_base& noskipws (ios_base& str);
ios_base& uppercase (ios_base& str);
```
