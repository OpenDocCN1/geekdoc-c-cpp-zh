
| Member Function | Meaning |
|---|---|
| pubimbue(loc) | Imbues the stream buffer with the locale loc |
| getloc() | Returns the current locale |
| pubseekpos(pos) | Repositions the current position to an absolute position |
| pubseekpos(pos, which) | Same as specifying the I/O direction |
| pubseekoff(offset, rpos) | Repositions the current position relative to another position |
| pubseekoff(offset, rpos, which) | Same as specifying the I/O direction |
| pubsetbuf(buf, n) | Influences buffering |

Table 15.44. Miscellaneous Public Stream Buffer Functions

if it is called as pubsetbuf(nullptr, 0), which means that no buffer is to be used. This function returns nullptr on failure and the stream buffer otherwise.

The functions pubseekoff() and pubseekpos() are used to manipulate the current position used for reading and/or writing. The position that is manipulated depends on the last argument, which is of type ios_base::openmode and which defaults to ios_base::in|ios_base::out if it is not specified. If ios_base::in is set, the read position is modified. Correspondingly, the write position is modified if ios_base::out is set. The function pubseekpos() moves the stream to an absolute position specified as the first argument, whereas the function pubseekoff() moves the stream relative to some other position. The offset is specified as the first argument. The position used as starting point is specified as the second argument and can be ios_base::cur, ios_base::beg, or ios_base::end (see Section 15.9.4, page 800, for details). Both functions return the position to which the stream was positioned or an invalid stream position. The invalid stream position can be detected by comparing the result with the object pos_type(off_type(-1)) (pos_type and off_type are types for handling stream positions; see Section 15.9.4, page 799). The current position of a stream can be obtained by using pubseekoff():
sbuf.pubseekoff(0, std::ios::cur)

## 15.13.2 Stream Buffer Iterators

An alternative way to use a member function for unformatted I/O is to use the stream buffer iterator classes. These classes provide iterators that conform to input iterator requirements and read or write individual characters from stream buffers. This fits character-level I/O into the algorithm library of the C++ standard library.

The class templates istreambuf_iterator<> and ostreambuf_iterator<> are used to read or to write individual characters from or to objects of type basic_streambuf<>, respectively. The classes are defined in the header <iterator> like this:

```
namespace std {
template <typename charT,
typename traits = char_traits<charT> >
class istreambuf_iterator;

template <typename charT,
 typename traits = char_traits<charT> >
 class ostreambuf_iterator;
}
```

These iterators are special forms of stream iterators, which are described in Section 9.4.3, page 460. The only difference is that their elements are characters.

### Output Stream Buffer Iterators

Here is how a string can be written to a stream buffer by using an ostreambuf_iterator:

```
// create iterator for buffer of output stream cout
std::ostreambuf_iterator<char> bufWriter(std::cout);

std::string hello("Hello, world\n");
std::copy(hello.begin(), hello.end(), // source: string
 bufWriter); // destination: output buffer of cout
```

The first line of this example constructs an output iterator of type ostreambuf_iterator from the object cout. Instead of passing the output stream, you could also pass a pointer to the stream buffer directly. The remainder constructs a string object and copies the characters in this object to the constructed output iterator.

Table 15.45 lists all operations of output stream buffer iterators. The implementation is similar to stream iterators (see Section 9.4.3, page 460). In addition, you can initialize the iterator with a buffer, and you can call failed() to query whether the iterator is able to write. If any prior writing of a character failed, failed() yields true. In this case, any writing with operator = has no effect.

| Expression | Effect |
| :--- | :--- |
| ostreambuf_iterator<char>(ostream) | Creates an output stream buffer iterator for ostream |
| ostreambuf_iterator<char>(buffer_ptr) | Creates an output stream buffer iterator for the buffer to which buffer_ptr refers |
| *iter = c | No-op (returns iter) |
| iter = c | Writes character c to the buffer by calling sputc(c) for it |
| ++iter | No-op (returns iter) |
| iter++ | No-op (returns iter) |
| failed() | Returns whether the output stream iterator is not able to write anymore |

Table 15.45. Operations of Output Stream Buffer Iterators

### Input Stream Buffer Iterators

Table 15.46 lists all operations of input stream buffer iterators. The implementation is similar to that for istream iterators (see Section 9.4.3, page 462). In addition, you can initialize the iterator with a buffer, and member function equal() is provided, which returns whether two input stream buffer iterators are equal. Two input stream buffer iterators are equal when they are both end-of-stream iterators or when neither is an end-of-stream iterator.

| Expression | Effect |
| :--- | :--- |
| `istreambuf_iterator<char>()` | Creates an end-of-stream iterator |
| `istreambuf_iterator<char>(istream)` | Creates an input stream buffer iterator for `istream` and might read the first character using `sgetc()` |
| `istreambuf_iterator<char>(buffer_ptr)` | Creates an input stream buffer iterator for the buffer to which `buffer_ptr` refers and might read the first character using `sgetc()` |
| `*iter` | Returns the current character, read with `sgetc()` before (reads the first character if not done by the constructor). |
| `*iter++` | Reads the next character with `sbumpc()` and returns its position |
| `iter++` | Reads the next character with `sbumpc()` but returns an iterator (proxy), where `*` yields the previous character |
| `iter1.equal(iter2)` | Returns whether both iterators are equal |
| `iter1 == iter2` | Tests `iter1` and `iter2` for equality |
| `iter1 != iter2` | Tests `iter1` and `iter2` for inequality |

Table 15.46. Operations of Input Stream Buffer Iterators

Somewhat obscure is what it means for two objects of type istreambuf_iterator to be equivalent: Two istreambuf_iterator objects are equivalent if both iterators are end-of-stream iterators or if neither of them is an end-of-stream iterator (whether the output buffer is the same doesn't matter). One possibility to get an end-of-stream iterator is to construct an iterator with the default constructor. In addition, an istreambuf_iterator becomes an end-of-stream iterator when an attempt is made to advance the iterator past the end of the stream (in other words, if sbumpc() returns traits_type::eof()). This behavior has two major implications:

- 1. A range from the current position in a stream to the end of the stream is defined by two iterators: istreambuf_iterator<charT, traits>(stream) for the current position and istreambuf_iterator<charT, traits>() for the end of the stream (stream is of type basic_istream<charT, traits> or basic_istream<charT,traits>).
- 2. It is not possible to create subranges using istreambuf_iterators.

### Example Use of Stream Buffer Iterators

The following example is the classic filter framework that simply writes all read characters with stream buffer iterators. It is a modified version of the example in Section 15.5.3, page 772:

```
// io/charcat2.cpp
#include <iostream>
#include <iterator>
using namespace std;

int main()
{
    // input stream buffer iterator for cin
    istreambuf_iterator<char> inpos(cin);

    // end-of-stream iterator
    istreambuf_iterator<char> endpos;

    // output stream buffer iterator for cout
    ostreambuf_iterator<char> outpos(cout);

    // while input iterator is valid
    while (inpos != endpos)
    {
        *outpos = *inpos; // assign its value to the output iterator
        ++inpos;
        ++outpos;
    }
}
```

You can also pass stream buffer iterators to algorithms to process all characters read from an input stream (see io/countlines.cpp for a complete example):

```
int countLines (std::istream& in)
{
    return std::count(std::istreambuf_iterator<char>(in),
                      std::istreambuf_iterator<char>(),
                      '\n');
}
```

See Section 14.6, page 732, for an example using all characters read from standard input to initialize a string.
