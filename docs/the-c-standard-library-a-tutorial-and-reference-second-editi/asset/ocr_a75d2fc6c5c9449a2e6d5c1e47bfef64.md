# 15.9 File Access

Streams can be used to access files. This section discusses the corresponding features provided.

# 15.9.1 File Stream Classes

The C++ standard library provides four class templates for which the following standard specializations are predefined:

+   1. The class template `basic_ifstream<>` with the specializations `ifstream` and `wifstream` is for read access to files ("input file stream").
+   2. The class template `basic_ofstream<>` with the specializations `ofstream` and `wofstream` is for write access to files ("output file stream").
+   3. The class template `basic_fstream<>` with the specializations `fstream` and `wfstream` is for access to files that should be both read and written.
+   4. The class template `basic_filebuf<>` with the specializations `filebuf` and `wfilebuf` is used by the other file stream classes to perform the actual reading and writing of characters.

The classes are related to the stream base classes, as depicted in Figure 15.2, and are declared in the header file `<fstream>` as follows:

```
namespace std {
template <typename charT,
          typename traits = char_traits<charT> >
class basic_ifstream;
typedef basic_ifstream<char> ifstream;
typedef basic_ifstream<wchar_t> wifstream;
template <typename charT,
          typename traits = char_traits<charT> >
class basic_ofstream;
typedef basic_ofstream<char> ofstream;
typedef basic_ofstream<wchar_t> wofstream;
template <typename charT,
          typename traits = char_traits<charT> >
class basic_fstream;
typedef basic_fstream<char> fstream;
typedef basic_fstream<wchar_t> wfstream;
template <typename charT,
          typename traits = char_traits<charT> >
class basic_filebuf;
typedef basic_filebuf<char> filebuf;
typedef basic_filebuf<wchar_t> wfilebuf;
}
```