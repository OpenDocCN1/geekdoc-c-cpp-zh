```
const wide_string& wide_err = wide_string();
```

Effects: The first constructor shall store pcvt in cvtstate, byte_err_string, and wide_err_string. The second constructor shall store pcvt in cvtptr, state, cvtstate, and default values in byte_err_string and wide_err_string; moreover the stored state shall be retained between calls to from_bytes and to_bytes. The third constructor shall store new Codecvt in cvtptr, state_type() in cvtstate, byte_err in byte_err_string, and wide_err in wide_err_string.

```
'wstring_convert();
```

Effects: The destructor shall delete cvtptr.

# 22.3.3.2.3 Buffer conversions

Class template wbuffer_convert looks like a wide stream buffer, but performs all its I/O through an underlying byte stream buffer that you specify when you construct it. Like class template wstring_convert, it lets you specify a code conversion facet to perform the conversions, without affecting any streams or locales.

# Class template wbuffer_convert synopsis

```
namespace std {
template<class Codecvt,
         class Elem = wchar_t,
         class Tr = std::char_traits<Elem> >
class wbuffer_convert :
    public std::basic_streambuf<Elem, Tr> {
public:
    typedef typename Codecvt::state_type state_type;
    wbuffer_convert(std::streambuf *bytebuf = 0,
                    Codecvt *pcvt = new Codecvt,
                    state_type state = state_type());
    std::streambuf *rdbuf() const;
    std::streambuf *rdbuf(std::streambuf *bytebuf);
    state_type state() const;
private:
    std::streambuf *bufptr;    // exposition only
    Codecvt *cvptr;            // exposition only
    state_type cvtstate;       // exposition only
};
}
```

The class template describes a stream buffer that controls the transmission of elements of type Elem, whose character traits are described by the class Tr, to and from a byte stream buffer of type std::streambuf. Conversion between a sequence of Elem values and multibyte sequences is performed by an object of class Codecvt<Elem, char, std::mbstate_t>, which shall meet the requirements of the standard code conversion facet std::codecvt<Elem, char, std::mbstate_t>.

An object of this class template stores:

+   — buftpr — a pointer to its underlying byte stream buffer

§ 22.3.3.2.3