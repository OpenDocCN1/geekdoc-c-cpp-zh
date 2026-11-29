
## Section 39.4.4.2 time_get

```cpp
};
template<class C, class In = istreambuf_iterator<C>>
class time_get : public locale::facet, public time_base {
public:
    using char_type = C;
    using iter_type = In;
    // ...
};
```

In addition to reading according to a format, there are operations for examining the dateorder and for reading specific parts of date and time representations, such as weekday and monthname:

time_get<C,In> facet (§iso.22.4.5.1)

Read from [b:e) into *pt

```cpp
dateorder do_date_order() const;
```

```cpp
In get_time(In b, In e, ios_base& ib, ios_base::iostate& err, tm* pt) const;
In get_date(In b, In e, ios_base& ib, ios_base::iostate& err, tm* pt) const;
In get_weekday(In b, In e, ios_base& ib, ios_base::iostate& err, tm* pt) const;
In get_monthname(In b, In e, ios_base& ib, ios_base::iostate& err, tm* pt) const;
In get_year(In b, In e, ios_base& ib, ios_base::iostate& err, tm* pt) const;
In get(In b, In e, ios_base& ib, ios_base::iostate& err, tm* pt, char format, char mod) const;
In get(In b, In e, ios_base& ib, ios_base::iostate& err, tm* pt, char format) const;
In get(In b, In e, ios_base& ib, ios_base::iostate& err, tm* pt, C* fmtb, C* fmte) const;
```

A get_*() function reads from [b:e) into *pt, getting its locale from b and setting err in case of error.

It returns an iterator pointing to the first unread character in [b:e).

A call p=get(b,e,ib,err,pt,format,mod) reads as indicated by the format character format and modifier character mod, as specified by strftime(). If mod is not specified, mod==0 is used.

A call of get(b,e,ib,err,pt,fmtb,fmte) uses a strftime() format presented as a string [fmtb:fmte).

This overload, together with the one with the defaulted modifier, does not have do_get() interfaces.

Instead, they are implemented by calls to the do_get() for the first get().

The obvious use of the time and date facets is to provide locale-sensitive I/O for a Date class.

Consider a variant of the Date from §16.3:

```cpp
class Date {
public:
    explicit Date(int d = {}, Month m = {}, int year = {});

    // ...

    string to_string(const locale& = locale()) const;
};

istream& operator>>(istream& is, Date& d);
ostream& operator<<(ostream& os, Date d);
```

Date::to_string() produces a locale()-specific string using a stringstream (§38.2.2): string Date::to_string(const locale& loc) const

```cpp
{
    ostringstream os;
    os.imbue(loc);
    return os << *this;
}
```

Given to_string(), the output operator is trivial:

```cpp
ostream& operator<<(ostream& os, Date d)
{
    return os << to_string(d, os.getloc());
}
```

The input operator needs to be careful about state:

```cpp
istream& operator>>(istream& is, Date& d)
{
    if (istream::sentry guard{is}) {
        ios_base::iostate err = goodbit;
        struct tm t;
        use_facet<time_get<char>>(is.getloc()).get_date(is, is, is, err, &t); // read into t
        if (!err) {
            Month m = static_cast<Month>(t.tm_mon + 1);
            d = Date(t.tm_day, m, t.tm_year + 1900);
        }
        is.setstate(err);
    }
    return is;
}
```

The +1900 is needed because year 1900 is year zero for tm (§43.6).

A _byname version (§39.4, §39.4.1) of time_get is provided:

```cpp
template<class C, class In = istreambuf_iterator<C>>
class time_get_byname : public time_get<C, In> {
    // ...
};
```

## 39.4.5 Character Classification

When reading characters from input, it is often necessary to classify them to make sense of what is being read. For example, to read a number, an input routine needs to know which letters are digits.

Similarly, §10.2.2 showed a use of standard character classification functions for parsing input.

Naturally, classification of characters depends on the alphabet used. Consequently, a facet ctype is provided to represent character classification in a locale.

The character classes are described by an enumeration called mask:

```cpp
class ctype_base {
public:
    enum mask {
        // the actual values are implementation-defined
        space = 1,
        // whitespace (in "C" locale: ' ', '\n', '\t', ...)
        print = 1 << 1,
        // printing characters
        cntrl = 1 << 2,
        // control characters
        upper = 1 << 3,
        // uppercase characters
        lower = 1 << 4,
        // lowercase characters
        alpha = 1 << 5,
        // alphabetic characters
        digit = 1 << 6,
        // decimal digits
        punct = 1 << 7,
        // punctuation characters
        xdigit = 1 << 8,
        // hexadecimal digits
        blank = 1 << 9,
        // space and horizontal tab
        alnum = alpha | digit, // alphanumeric characters
        graph = alnum | punct
    };
};
```

```cpp
template<class C>
class ctype : public locale::facet, public ctype_base {
public:
    using char_type = C;
    // ...
};
```

This mask doesn’t depend on a particular character type. Consequently, this enumeration is placed in a (non-template) base class.

Clearly, mask reflects the traditional C and C++ classification (§36.2.1). However, for different character sets, different character values fall into different classes. For example, for the ASCII character set, the integer value 125 represents the character }, which is a punctuation character (punct). However, in the Danish national character set, 125 represents the vowel å, which in a Danish locale must be classified as an alpha.

The classification is called a “mask” because the traditional efficient implementation of character classification for small character sets is a table in which each entry holds bits representing the classification. For example:

```cpp
table['P'] == upper | alpha
table['a'] == lower | alpha | xdigit
table['1'] == digit | xdigit
table[' '] == space | blank
```

Given that implementation, table[c]&m is nonzero if the character c is an m and 0 otherwise.

The ctype facet is defined like this:

```cpp
ctype<C> facet (§iso.22.4.1.1)
bool is(mask m, C c) const;
const C* is(const C* b, const C* e, mask* v) const;
const C* scan_is(mask m, const C* b, const C* e) const;
const C* scan_not(mask m, const C* b, const C* e) const;
C toupper(C c) const;
const C* toupper(C* b, const C* e) const;
C tolower(C c) const;
const C* tolower(C* b, const C* e) const;
C widen(C c) const;
const C* widen(const char* b, const char* e, C* b2) const;
char narrow(C c, char def) const;
const char* narrow(const C* b, const C* e, char def, char* b2) const;
```

A call is(m,c) tests whether the character c belongs to the classification m. For example:

```cpp
int count_spaces(const string& s, const locale& loc)
{
    const ctype<char>& ct = use_facet<ctype<char>>(loc);
    int i = 0;
    for (auto p = s.begin(); p != s.end(); ++p)
        if (ct.is(ctype_base::space, *p)) // whitespace as defined by ct
            ++i;
    return i;
}
```

Note that it is also possible to use is() to check whether a character belongs to one of a number of classifications. For example:

```cpp
ct.is(ctype_base::space | ctype_base::punct, c); // is c whitespace or punctuation in ct?
```

A call is(b,e,v) determines the classification of each character in [b:e) and places it in the corresponding position in the array v.

A call scan_is(m,b,e) returns a pointer to the first character in [b:e) that is an m. If no character is classified as an m, e is returned. As ever for standard facets, the public member function is implemented by a call to its do_ virtual function. A simple implementation might be:

```cpp
template<class C>
const C* ctype<C>::do_scan_is(mask m, const C* b, const C* e) const
{
    while (b != e && !is(m, *b))
        ++b;
    return b;
}
```

A call scan_not(m,b,e) returns a pointer to the first character in [b:e) that is not an m. If all characters are classified as m, e is returned.

A call toupper(c) returns the uppercase version of c if such a version exists in the character set used and c itself otherwise.

A call toupper(b,e) converts each character in the range [b:e) to uppercase and returns e. A simple implementation might be:

```cpp
template<class C>
const C* ctype<C>::toupper(C* b, const C* e)
{
    for (; b != e; ++b)
        *b = toupper(*b);
    return e;
}
```

The tolower() functions are similar to toupper() except that they convert to lowercase.

A call widen(c) transforms the character c into its corresponding C value. If C's character set provides several characters corresponding to c, the standard specifies that “the simplest reasonable transformation” be used. For example:

wcout << use_facet<ctype<wchar_t>>(wcout.getloc()).widen('e'); will output a reasonable equivalent to the character e in wcout’s locale.

Translation between unrelated character representations, such as ASCII and EBCDIC, can also be done by using widen(). For example, assume that an ebcdic locale exists:

```cpp
char EBCDIC_e = use_facet<ctype<char>>(ebcdic).widen('e');
```

A call widen(b,e,v) takes each character in the range [b:e) and places a widened version in the corresponding position in the array v.

A call narrow(ch,def) produces a char value corresponding to the character ch from the C type.

Again, “the simplest reasonable transformation” is to be used. If no such corresponding char exists, def is returned.
