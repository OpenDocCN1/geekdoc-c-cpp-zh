Returns: pos_type(newoff), constructed from the resultant offset newoff (of type off_type), that stores the resultant stream position, if possible. If the positioning operation fails, or if the constructed object cannot represent the resultant stream position, the return value is pos_type(off_type(-1)).

```
pos_type seekpos(pos_type sp, ios_base::openmode which
    = ios_base::in | ios_base::out);
```

Effects: Equivalent to seekoff(off_type(sp), ios_base::beg, which).

Returns: sp to indicate success, or pos_type(off_type(-1)) to indicate failure.

```
basic_streambuf<charT,traits>* setbuf(charT* s, streamsize n);
```

Effects: implementation-defined, except that setbuf(0, 0) has no effect.

Returns: this.

# 27.8.3 Class template basic_istringstream [istringstream]

```
namespace std {
template <class charT, class traits = char_traits<charT>,
    class Allocator = allocator<charT> >
class basic_istringstream : public basic_istream<charT,traits> {
public:
typedef charT char_type;
typedef typename traits::int_type int_type;
typedef typename pos_type pos_type;
typedef typename off_type off_type;
typedef traits traits_type;
typedef Allocator allocator_type;
// 27.8.8.1 Constructors:
explicit basic_istringstream(ios_base::openmode which = ios_base::in);
explicit basic_istringstream(
    const basic_string<charT,traits,Allocator>& str,
    ios_base::openmode which = ios_base::in);
basic_istringstream(const basic_istringstream& rhs) = delete;
basic_istringstream(basic_istringstream&& rhs);
// 27.8.8.2 Assign and swap:
basic_istringstream& operator=(const basic_istringstream& rhs) = delete;
basic_istringstream& operator=(basic_istringstream&& rhs);
void swap(basic_istringstream& rhs);
// 27.8.8.3 Members:
basic_streambuf<charT,traits,Allocator>* rdbuf() const;
basic_string<charT,traits,Allocator> str() const;
void str(const basic_string<charT,traits,Allocator>& s);
private:
basic_stringbuf<charT,traits,Allocator> sb; // exposition only
};
template <class charT, class traits, class Allocator>
void swap(basic_istringstream<charT, traits, Allocator>& x,
    basic_istringstream<charT, traits, Allocator>& y);
}
```