# 30.8 String-based streams

# 30.8.1 Header <sstream> synopsis

```
namespace std {
  template <class charT, class traits = char_traits<charT>,
            class Allocator = allocator<charT>>
    class basic_stringbuf;

  using stringbuf  = basic_stringbuf<char>;
  using wstringbuf = basic_stringbuf<wchar_t>;

  template <class charT, class traits = char_traits<charT>,
            class Allocator = allocator<charT>>
    class basic_istringstream;

  using istringstream  = basic_istringstream<char>;
  using wistringstream = basic_istringstream<wchar_t>;

  template <class charT, class traits = char_traits<charT>,
            class Allocator = allocator<charT>>
    class basic_ostringstream;

  using ostringstream  = basic_ostringstream<char>;
  using wostringstream = basic_ostringstream<wchar_t>;

  template <class charT, class traits = char_traits<charT>,
            class Allocator = allocator<charT>>
    class basic_stringstream;

  using stringstream  = basic_stringstream<char>;
  using wstringstream = basic_stringstream<wchar_t>;
}
```

1 The header <sstream> defines four class templates and eight types that associate stream buffers with objects of class basic_string, as described in 24.3.

# 30.8.2 Class template basic_stringbuf

```
namespace std {
  template <class charT, class traits = char_traits<charT>,
            class Allocator = allocator<charT>>
    class basic_stringbuf : public basic_streambuf<charT, traits> {
    public:
      using char_type   = charT;
      using int_type    = typename traits::int_type;
      using pos_type    = typename traits::pos_type;
      using off_type    = typename traits::off_type;
      using traits_type = traits;
      using allocator_type = Allocator;

    // 30.8.2.1, constructors
    explicit basic_stringbuf(
      ios_base::openmode which = ios_base::in | ios_base::out);
    explicit basic_stringbuf(
      const basic_stringbuf<charT, traits, Allocator>& str,
      ios_base::openmode which = ios_base::in | ios_base::out);
    basic_stringbuf(basic_stringbuf<charT, traits>&& rhs);
    basic_stringbuf(basic_stringbuf&& rhs);
```