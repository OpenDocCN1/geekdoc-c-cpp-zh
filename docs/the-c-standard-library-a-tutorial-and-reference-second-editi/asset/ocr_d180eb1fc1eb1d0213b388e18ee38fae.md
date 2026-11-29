![](bbox=[0.12, 0.03, 0.88, 0.54])

# Figure 15.3. Class Hierarchy of the String Stream Classes

The classes are declared in the header file <sstream> like this:

```
namespace std {
    template <typename charT,
        typename traits = char_traits<charT>,
        typename Allocator = allocator<charT> >
    class basic_istringstream;

    typedef basic_istringstream<char> istringstream;
    typedef basic_istringstream<wchar_t> wistringstream;

    template <typename charT,
        typename traits = char_traits<charT>,
        typename Allocator = allocator<charT> >
    class basic_ostringstream;

    typedef basic_ostringstream<char> ostringstream;
    typedef basic_ostringstream<wchar_t> wostringstream;
}
```