
```
class Season_io : public locale::facet {
    const messages<char>& m;      // message directory
    messages_base::catalog cat;   // message catalog
public:
    class Missing_messages {};
    Season_io(size_t i = 0)
        : locale::facet(i),
          m(use_facet<Season_messages>(locale())),
          cat(m.open(message_directory,locale()))
    {
        if (cat==0)
            throw Missing_messages();
    }
    ~Season_io() {}   // to make it possible to destroy Season_io objects (§39.3)
    const string& to_str(Season x) const;   // string representation of x
    bool from_str(const string& s, Season& x) const; // place Season corresponding to s in x
    static locale::id id;   // facet identifier object (§39.2, §39.3, §39.3.1)
};
locale::id Season_io::id;   // define the identifier object
string Season_io::to_str(Season x) const
{
    return m->get(cat,0,x,"no-such-season");
}
bool Season_io::from_str(const string& s, Season& x) const
{
    for (int i = Season::spring; i<=Season::winter; ++i)
        if (m->get(cat,0,i,"no-such-season") == s) {
            x = Season(i);
            return true;
        }
    return false;
}
```

This messages-based solution differs from the original solution (§39.3.2) in that the implementer of a set of Season strings for a new locale needs to be able to add them to a messages directory. This is easy for someone adding a new locale to an execution environment. However, since messages provides only a read-only interface, adding a new set of season names may be beyond the scope of an application programmer.

A *byname* version (§39.4, §39.4.1) of messages is provided:

```
template<class C>
class messages_byname : public messages<C> {
    // ...
};
```

## 39.5 Convenience Interfaces

Beyond simply imbuing an iostream, the locale facilities can be complicated to use. Consequently, convenience interfaces are provided to simplify notation and minimize mistakes.

### 39.5.1 Character Classification

The most common use of the ctype facet is to inquire whether a character belongs to a given classification. Consequently, a set of functions is provided for that:

| Function | Description |
|---|---|
| isspace(c,loc) | Is c a space in loc? |
| isblank(c,loc) | Is c a blank in loc? |
| isprint(c,loc) | Is c printable? |
| iscntrl(c,loc) | Is c a control character? |
| isupper(c,loc) | Is c an uppercase letter? |
| islower(c,loc) | Is c a lowercase letter? |
| isalpha(c,loc) | Is c a letter? |
| isdigit(c,loc) | Is c a decimal digit? |
| ispunct(c,loc) | Is c not a letter, digit, whitespace, or invisible control character? |
| isxdigit(c,loc) | Is c a hexadecimal digit? |
| isalnum(c,loc) | isalpha(c) or isdigit(c) |
| isgraph(c,loc) | isalpha(c) or isdigit(c) or ispunct(c) (note: no space) |

These functions are trivially implemented using use_facet. For example:

```
template<class C>
inline bool isspace(C c, const locale& loc)
{
    return use_facet<ctype<C>>(loc).is(space,c);
}
```

The one-argument versions of these functions (§36.2.1) use the current C global locale. Except for the rare cases in which the C global locale and the C++ global locale differ (§39.2.1), we can think of a one-argument version as the two-argument version applied to locale(). For example:

```
inline int isspace(int i)
{
    return isspace(locale()); // almost
}
```

### 39.5.2 Character Conversions

Case conversions can be `locale` sensitive:

| Character Conversion (§iso.22.3.3.2.1) |
|---|
| c2=toupper(c,loc) | use_facet<ctype<C>>(loc).toupper(c) |
| c2=tolower(c,loc) | use_facet<ctype<C>>(loc).tolower(c) |

### 39.5.3 String Conversions

Character code conversions can be `locale` sensitive. Class template `wstring_convert` performs conversions between a wide string and a byte string. It lets you specify a code conversion `facet` (such as `codecvt`) to perform the conversions, without affecting any streams or `locales`. For example, you might use a code conversion `facet` called `codecvt_utf8` directly to output a UTF-8 multibyte sequence to `cout` without altering `cout`'s `locale`:

```
wstring_convert<codecvt_utf8<wchar_t>> myconv;
string s = myconv.to_bytes(["Hello\n"]);
cout << s;
```

The definition of `wstring_convert` is fairly conventional:

```
template<class Codecvt,
 class Wc = wchar_t,
 class Ba = std::allocator<Wc>, // wide-character allocator
 class Bb = std::allocator<char> // byte allocator
 >
class wstring_convert {
public:
 using byte_string = basic_string<char, char_traits<char>, Ba>;
 using wide_string = basic_string<Wc, char_traits<Wc>, Bb>;
 using state_type = typename Codecvt::state_type;
 using int_type = typename wide_string::traits_type::int_type;
 ...
};
```

| wstring_convert<Codecvt,Wc,Byte,Ba> (§iso.22.3.3.2.2) | |
|---|---|
| wstring_convert cvt ({}); | wstring_convert cvt (new Codecvt); |
| wstring_convert cvt (pcvt,state) | cvt uses the conversion facet *pcvt and conversion state state |
| wstring_convert cvt (pcvt); | wstring_convert cvt (pcvt,state_type{}); |
| wstring_convert cvt (b_err,w_err); | wstring_convert cvt(); use b_err and w_err |
| wstring_convert cvt (b_err); | wstring_convert cvt(); use b_err |
| cvt.~wstring_convert(); | Destructor |

| Expression | Meaning |
| :--- | :--- |
| `ws=cvt.from_bytes(c)` | `ws` contains the `char c` converted to `Wc`s |
| `ws=cvt.from_bytes(s)` | `ws` contains the `char`s of `s` converted to `Wc`s; `s` is a C-style string or a `string` |
| `ws=cvt.from_bytes(b,e)` | `ws` contains the `char`s of `[b:e)` converted to `Wc`s |
| `s=cvt.to_bytes(wc)` | `s` contains the `wc` converted to `char`s |
| `s=cvt.to_bytes(ws)` | `s` contains the `Wc`s of `ws` converted to a `char`s; `ws` is a C-style string or a `basic_string<Wc>` |
| `s=cvt.to_bytes(b,e)` | `s` contains the `Wc`s of `[b:e)` converted to `char`s |
| `n=cvt.converted()` | `n` is the number of input elements converted by `cvt` |
| `st=cvt.state()` | `st` is the `cvt`'s state |

If a conversion to a wide_string fails on a cvt constructed with a non-default w_err string return that string (as an error message); otherwise, they throw range_error.

If a conversion to a byte_string fails on a cvt constructed with a non-default b_err string return that string (as an error message); otherwise, they throw range_error.

An example:

```
void test()
{
    wstring_convert<codecvt_utf8<wchar_t>> converter;

    string s8 = u8"This is a UTF-8 string";
    wstring s16 = converter.from_bytes(s8);
    string s88 = converter.to_bytes(s16);

    if (s8!=s88)
        cerr << "Insane!\n";
}
```

### 39.5.4 Buffer Conversions

We can use a code conversion facet (§39.4.6) to write directly into or to read directly from a stream buffer (§38.6):

```
template< class Codecvt,
          class Tr = wchar_t
>
class wbuf_convert
{
public:
    typedef basic_streambuf<C,Tr> streambuf_type;
    using state_type = typename Codecvt::state_type;
    // ...
};
```

| Function | Description |
|---|---|
| `wbuffer_convert<Codecvt,C,Tr> (§iso.22.3.3.3)` | |
| `wbuffer_convert wb (psb,pcvt,state);` | `wb` converts from the streambuf `*psb`, using convert `*pcvt` and initial conversion state `state` |
| `wbuffer_convert wb (psb,pcvt);` | `wbuffer_convert wb (psb,pcvt,state_type{});` |
| `wbuffer_convert wb (psb);` | `wbuffer_convert wb (psb,new Codecvt{});` |
| `wbuffer_convert wb ();` | `wbuffer_convert wb (nullptr);` |
| `wb.rdbuf()` | `psb` is `wb`'s stream buffer |
| `psb2=wb.rdbuf(psb)` | Set `wb`'s stream buffer to `*psb`; `*psb2` is `wb`'s previous stream buffer |
| `t=wb.state()` | `t` is `wb`'s conversion state |

## 39.6 Advice

- [1] Expect that every nontrivial program or system that interacts directly with people will be used in several different countries; §39.1.
- [2] Don't assume that everyone uses the same character set as you do; §39.1, §39.4.1.
- [3] Prefer using `locales` to writing ad hoc code for culture-sensitive I/O; §39.1.
- [4] Use `locales` to meet external (non-C++) standards; §39.1.
- [5] Think of a `locale` as a container of `facets`; §39.2.
- [6] Avoid embedding `locale` name strings in program text; §39.2.1.
- [7] Keep changes of `locale` to a few places in a program; §39.2.1.
- [8] Minimize the use of global format information; §39.2.1.
- [9] Prefer `locale`-sensitive string comparisons and sorts; §39.2.2, §39.4.1.
- [10] Make `facets` immutable; §39.3.
- [11] Let `locale` handle the lifetime of `facets`; §39.3.
- [12] You can make your own `facets`; §39.3.2.
- [13] When writing `locale`-sensitive I/O functions, remember to handle exceptions from user-supplied (overriding) functions; §39.4.2.2.
- [14] Use `numpunct` if you need separators in numbers; §39.4.2.1.
- [15] Use a simple `Money` type to hold monetary values; §39.4.3.
- [16] Use simple user-defined types to hold values that require `locale`-sensitive I/O (rather than casting to and from values of built-in types); §39.4.3.
- [17] The `time_put` facet can be used for both `<chrono>`- and `<ctime>`-style time §39.4.4.
- [18] Prefer the character classification functions in which the `locale` is explicit; §39.4.5, §39.5.
