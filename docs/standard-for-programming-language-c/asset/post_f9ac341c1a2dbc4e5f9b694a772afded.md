
## 22.3 Locales

### 22.3.1 Class locale

```
namespace std {
class locale {
public:
// types:
class facet;
class id;
using category = int;
static const category // values assigned here are for exposition only
none = 0,
collate = 0x010, ctype = 0x020,
monetary = 0x040, numeric = 0x080,
time = 0x100, messages = 0x200,
all = collate | ctype | monetary | numeric | time | messages;
// construct/copy/destroy:
locale() noexcept;
locale(const locale& other) noexcept;
explicit locale(const char* std_name);
explicit locale(const string& std_name);
locale(const locale& other, const char* std_name, category);
locale(const locale& other, const string& std_name, category);
template <class Facet> locale(const locale& other, Facet* f);
locale(const locale& other, const locale& one, category);
~locale(); // not virtual
locale& operator=(const locale& other) noexcept;
template <class Facet> locale combine(const locale& other) const;
// locale operations:
basic_string<char> name() const;
bool operator==(const locale& other) const;
bool operator!=(const locale& other) const;
template <class charT, class traits, class Allocator>
bool operator()(const basic_string<charT, traits, Allocator>& s1,
const basic_string<charT, traits, Allocator>& s2) const;
// global locale objects:
static locale global(const locale&);
static const locale& classic();
};
```

- 1 Class Locale implements a type-safe polymorphic set of facets, indexed by facet type. In other words, a facet has a dual role: in one sense, it’s just a class interface; at the same time, it’s an index into a locale’s set of facets.

- 2 Access to the facets of a locale is via two function templates, use_facet<> and has_facet<>

- 3 [Example: An iostream operator<< might be implemented as:
```
template< class charT, class traits>
basic_ostream<charT, traits>&
operator<< (basic_ostream<charT, traits>& s, Date d) {
    typename basic_ostream<charT, traits>::sentry cerberos(s);
    if (cerberos) {
        ios_base::iostate err = ios_base::goodbit;
        tm tmbuf; d.extract(tmbuf);
        use_facet<time_put<charT, ostreambuf_iterator<charT, traits>>> (
        s.getloc()).put(s, s.fill(), err, &tmbuf, 'x');
        s.setstate(err); // might throw
    }
    return s;
}
```
— end example]

230) Note that in the call to put the stream is implicitly converted to an ostreambuf_iterator<charT, traits>.

- 4 In the call to use_facet<Facet>(loc), the type argument chooses a facet, making available all members of the named type. If Facet is not present in a locale, it throws the standard exception bad_cast. A C++ program can check if a locale implements a particular facet with the function template has_facet<Facet>(). User-defined facets may be installed in a locale, and used identically as may standard facets (22.4.8).

- 5 [Note: All locale semantics are accessed via use_facet<> and has_facet<>, except that:

- (5.1) — A member operator template operator()(const basic_string<charT, traits, Allocator>&, const basic_string<charT, traits, Allocator>&) is provided so that a locale may be used as a predicate argument to the standard collections, to collate strings.

- (5.2) — Convenient global interfaces are provided for traditional ctype functions such as isdigit() and isspace(), so that given a locale object loc a C++ program can call isspace(c, loc). (This causes updating existing extractors (27.7.4.2).)

— end note]

- 6 Once a facet reference is obtained from a locale object by calling use_facet<>, that reference remains usable, and the results from member functions of it may be cached and re-used, as long as some locale object refers to that facet.

- 7 In successive calls to a locale facet member function on a facet object installed in the same locale, the returned result shall be identical.

- 8 A locale constructed from a name string (such as "POSIX"), or from parts of two named locales, has a name; all others do not. Named locales may be compared for equality; an unnamed locale is equal only to (copies of) itself. For an unnamed locale, locale::name() returns the string "*".

- 9 Whether there is one global locale object for the entire program or one global locale object per thread is implementation-defined. Implementations should provide one global locale object per thread. If there is a single global locale object for the entire program, implementations are not required to avoid data races on it (17.5.5.9).

### 22.3.1.1 Locale types

### 22.3.1.1.1 Type locale::category

```
using category = int;
```

- 1 Valid category values include the locale member bitmask elements collate, ctype, monetary, numeric, time, and messages, each of which represents a single locale category. In addition, locale member bitmask constant none is defined as zero and represents no category. And locale member bitmask constant all is defined such that the expression

```
(collate | ctype | monetary | numeric | time | messages | all) == all
```

is true, and represents the union of all categories. Further, the expression (X | Y), where X and Y each represent a single category, represents the union of the two categories.

- 2 locale member functions expecting a category argument require one of the category values defined above, or the union of two or more such values. Such a category value identifies a set of locale categories. Each locale category, in turn, identifies a set of locale facets, including at least those shown in Table 69.

| Category | Includes facets |
| :--- | :--- |
| collate | collate<char>, collate<wchar_t> |
| ctype | ctype<char>, ctype<wchar_t><br>codecvt<char, char, mbstate_t><br>codecvt<char16_t, char, mbstate_t><br>codecvt<char32_t, char, mbstate_t><br>codecvt<wchar_t, char, mbstate_t> |
| monetary | moneypunct<char>, moneypunct<wchar_t><br>moneypunct<char, true>, moneypunct<wchar_t, true><br>money_get<char>, money_get<wchar_t><br>money_put<char>, money_put<wchar_t> |
| numeric | numpunct<char>, numpunct<wchar_t><br>num_get<char>, num_get<wchar_t><br>num_put<char>, num_put<wchar_t> |
| time | time_get<char>, time_get<wchar_t><br>time_put<char>, time_put<wchar_t> |
| messages | messages<char>, messages<wchar_t> |

- 3 For any locale loc either constructed, or returned by locale::classic(), and any facet Facet shown in Table 69, has_facet<Facet>(loc) is true. Each locale member function which takes a locale::category argument operates on the corresponding set of facets.

- 4 An implementation is required to provide those specializations for facet templates identified as members of a category, and for those shown in Table 70.

- 5 The provided implementation of members of facets num_get<charT> and num_put<charT> calls use_facet<...>(l) only for facet F of types numpunct<charT> and ctype<charT>, and for locale l the value obtained by calling member getloc() on the ios_base& argument to these functions.

- 6 In declarations of facets, a template parameter with name InputIterator or OutputIterator indicates the set of all possible specializations on parameters that satisfy the requirements of an Input Iterator or an Output Iterator, respectively (24.2). A template parameter with name C represents the set of types containing char, wchar_t, and any other implementation-defined character types that satisfy the requirements for a character on which any of the iostream components can be instantiated. A template parameter with name International represents the set of all possible specializations on a bool parameter.

### 22.3.1.1.2 Class locale::facet

```
namespace std {
class locale::facet {
protected:
explicit facet(size_t refs = 0);
virtual ~facet();
facet(const facet&) = delete;
void operator=(const facet&) = delete;
};
};
```

### Table 70 — Required specializations

| Category | Includes facets |
| :--- | :--- |
| collate | collate_byname<char>, collate_byname<wchar_t> |
| ctype | ctype_byname<char>, ctype_byname<wchar_t><br>codecvt_byname<char, char, mbstate_t><br>codecvt_byname<char16_t, char, mbstate_t><br>codecvt_byname<char32_t, char, mbstate_t><br>codecvt_byname<wchar_t, char, mbstate_t> |
| monetary | moneypunct_byname<char, International><br>moneypunct_byname<wchar_t, International><br>money_get<C, InputIterator><br>money_put<C, OutputIterator> |
| numeric | numpunct_byname<char>, numpunct_byname<wchar_t><br>num_get<C, InputIterator>, num_put<C, OutputIterator> |
| time | time_get<char, InputIterator><br>time_get_byname<char, InputIterator><br>time_get<wchar_t, InputIterator><br>time_get_byname<wchar_t, InputIterator><br>time_put<char, OutputIterator><br>time_put_byname<char, OutputIterator><br>time_put<wchar_t, OutputIterator><br>time_put_byname<wchar_t, OutputIterator> |
| messages | messages_byname<char>, messages_byname<wchar_t> |

- 1 Class **facet** is the base class for locale feature sets. A class is a _facet_ if it is publicly derived from another facet, or if it is a class derived from `locale::facet` and contains a publicly accessible declaration as follows:<sup>231)</sup>

```
static ::std::locale::id id;
```

231) This is a complete list of requirements; there are no other requirements. Thus, a facet class need not have a public copy constructor, assignment, default constructor, destructor, etc.

- 2 Template parameters in this Clause which are required to be facets are those named **Facet** in declarations. A template parameter that passes a type that is _not_ a facet, or a type that refers to a volatile-qualified facet, as an (explicit or deduced) template parameter to a locale function expecting a facet, is ill-formed. A const-qualified facet is a valid template argument to any locale function that expects a Facet template parameter.

- 3 The **refs** argument to the constructor is used for lifetime management. For **refs == 0**, the implementation performs `delete static_cast<locale::facet*>(f)` (where `f` is a pointer to the facet) when the last locale object containing the facet is destroyed; for **refs == 1**, the implementation never destroys the facet.

- 4 Constructors of all facets defined in this Clause take such an argument and pass it along to their `facet` base class constructor. All one-argument constructors defined in this Clause are _explicit_, preventing their participation in automatic conversions.

- 5 For some standard facets a standard `"..._byname"` class, derived from it, implements the virtual function semantics equivalent to that facet of the locale constructed by `locale(const char*)` with the same name. Each such facet provides a constructor that takes a `const char*` argument, which names the locale, and a `refs` argument, which is passed to the base class constructor. Each such facet also provides a constructor that takes a `string` argument `str` and a `refs` argument, which has the same effect as calling the first constructor with the two arguments `str.c_str()` and `refs`. If there is no `"..._byname"` version of a facet, the base class
