```
template <class charT> bool isspace (charT c, const locale& loc);
template <class charT> bool isprint (charT c, const locale& loc);
template <class charT> bool iscntrl (charT c, const locale& loc);
template <class charT> bool isupper (charT c, const locale& loc);
template <class charT> bool islower (charT c, const locale& loc);
template <class charT> bool isalpha (charT c, const locale& loc);
template <class charT> bool isdigit (charT c, const locale& loc);
template <class charT> bool ispunct (charT c, const locale& loc);
template <class charT> bool isxdigit(charT c, const locale& loc);
template <class charT> bool isalnum (charT c, const locale& loc);
template <class charT> bool isgraph (charT c, const locale& loc);
template <class charT> bool isblank (charT c, const locale& loc);
```

+   1 Each of these functions isF returns the result of the expression:
+   
+   use_facet<ctype<charT> >(loc).is(ctype_base::F, c)

where F is the ctype_base::mask value corresponding to that function (22.4.1).

# 22.3.3.2 Conversions [conversions]

# 22.3.3.2.1 Character conversions [conversions.character]

```
template <class charT> charT toupper(charT c, const locale& loc);
```

+   1 Returns: use_facet<ctype<charT> >(loc).toupper(c).

```
template <class charT> charT tolower(charT c, const locale& loc);
```

+   2 Returns: use_facet<ctype<charT> >(loc).tolower(c).

# 22.3.3.2.2 string conversions [conversions.string]

+   1 Class template wstring_convert performs conversions between a wide string and a byte string. It lets you specify a code conversion facet (like class template codecvt) to perform the conversions, without affecting any streams or locales. [Example: Say, for example, you have a code conversion facet called codecvt_utf8 that you want to use to output to cout a UTF-8 multibyte sequence corresponding to a wide string, but you don't want to alter the locale for cout. You can write something like:

```
wstring_convert<codecvt_utf8<wchar_t>> myconv;
std::string mbstring = myconv.to_bytes(L"Hello\n");
std::cout << mbstring;
```

— end example]

+   2 Class template wstring_convert synopsis

```
namespace std {
    template<class Codecvt, class Elem = wchar_t,
             class Wide_alloc = std::allocator<Elem>,
             class Byte_alloc = std::allocator<char> > class wstring_convert {
    public:
        typedef std::basic_string<char, char_traits<char>, Byte_alloc> byte_string;
        typedef std::basic_string<Elem, char_traits<Elem>, Wide_alloc> wide_string;
        typedef typename Codecvt::state_type state_type;
        typedef typename wide_string::traits_type::int_type int_type;
```

238) When used in a loop, it is faster to cache the ctype<facet and use it directly, or use the vector form of ctype<>::is.