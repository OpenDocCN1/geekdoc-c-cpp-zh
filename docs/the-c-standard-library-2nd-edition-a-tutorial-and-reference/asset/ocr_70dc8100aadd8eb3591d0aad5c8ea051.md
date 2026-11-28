As for the other classes, there are also type definitions for the instantiations of the two most important character types:

```
namespace std {
    typedef basic_istream<char>      istream;
    typedef basic_istream<wchar_t>   wistream;
    typedef basic_ostream<char>      ostream;
    typedef basic_ostream<wchar_t>   wostream;
    typedef basic_iostream<char>     iostream;
    typedef basic_iostream<wchar_t>  wiostream;
}
```

The types istream and ostream are the types normally used in the Western Hemisphere, where 8-bit character sets are enough.5 wchar_t allow to use character sets with more than 8 bits (see Section 16.1, page 850). Note that types char16_t and char32_t, no corresponding instantiations are provided by the C++ standard library.

The C++ standard library provides additional stream classes for formatted I/O with files (see Section 15.9, page 791) and strings (see Section 15.10, page 802).

# 15.2.2 Global Stream Objects

Several global stream objects are defined for the stream classes. These objects are for access to the standard I/O channels mentioned previously for streams, with char as the character type and a set of corresponding objects for the streams using wchar_t as the character type (see Table 15.2).

| Type | Name | Purpose |
| :--- | :--- | :--- |
| istream | cin | Reads input from the standard input channel |
| ostream | cout | Writes "normal" output to the standard output channel |
| ostream | cerr | Writes error messages to the standard error channel |
| ostream | clog | Writes log messages to the standard logging channel |
| wstream | wcin | Reads wide-character input from the standard input channel |
| wstream | wcout | Writes "normal" wide-character output to the standard output channel |
| wstream | wcerr | Writes wide-character error messages to the standard error channel |
| wstream | wclog | Writes wide-character log messages to the standard logging channel |

Table 15.2. Global Stream Objects

By default, these standard streams are synchronized with the standard streams of C. That is, the C++ standard library ensures that the order of mixed output with C++ streams and C streams

5 The classes istream_withassign, ostream_withassign, and iostream_withassign, which are present in some older stream libraries (derived from istream, ostream, and iostream, respectively), are not supported by the standard. The corresponding functionality is achieved differently (see Section 15.12.3, page 822).