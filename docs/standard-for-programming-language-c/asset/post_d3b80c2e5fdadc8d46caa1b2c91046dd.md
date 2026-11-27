
implements named locale semantics itself by reference to other facets.

### 22.3.1.1.3 Class locale::id

```cpp
namespace std {
class locale::id {
public:
id();
void operator=(const id&) = delete;
id(const id&) = delete;
};
}
```

1 The class locale::id provides identification of a locale facet interface, used as an index for lookup and to encapsulate initialization.

2 [Note: Because facets are used by iostreams, potentially while static constructors are running, their initialization cannot depend on programmed static initialization. One initialization strategy is for locale to initialize each facet's id member the first time an instance of the facet is installed into a locale. This depends only on static storage being zero before constructors run (3.6.2). — end note]

## 22.3.1.2 locale constructors and destructor

```cpp
locale() noexcept;
```

1 Default constructor: a snapshot of the current global locale.

2 Effects: Constructs a copy of the argument last passed to locale::global(locale&), if it has been called; else, the resulting facets have virtual function semantics identical to those of locale::classic(). [Note: This constructor is commonly used as the default value for arguments of functions that take a const locale& argument. — end note]

```cpp
locale(const locale& other) noexcept;
```

3 Effects: Constructs a locale which is a copy of other.

```cpp
explicit locale(const char* std_name);
```

4 Effects: Constructs a locale using standard C locale names, e.g., "POSIX". The resulting locale implements semantics defined to be associated with that name.

5 Throws: runtime_error if the argument is not valid, or is null.

6 Remarks: The set of valid string argument values is "C", "", and any implementation-defined values.

```cpp
explicit locale(const string& std_name);
```

7 Effects: The same as locale(std_name.c_str()).

```cpp
locale(const locale& other, const char* std_name, category);
```

8 Effects: Constructs a locale as a copy of other except for the facets identified by the category argument, which instead implement the same semantics as locale(std_name).

9 Throws: runtime_error if the argument is not valid, or is null.

10 Remarks: The locale has a name if and only if other has a name.

```cpp
locale(const locale& other, const string& std_name, category cat);
```

11 Effects: The same as locale(other, std_name.c_str(), cat).

```cpp
template <class Facet> locale(const locale& other, Facet* f);
```

12 Effects: Constructs a locale incorporating all facets from the first argument except that of type Facet, and installs the second argument as the remaining facet. If f is null, the resulting object is a copy of other.

Remarks: The resulting locale has no name.

```cpp
locale(const locale& other, const locale& one, category cats);
```

- Effects: Constructs a locale incorporating all facets from the first argument except those that implement cats, which are instead incorporated from the second argument.
- Remarks: The resulting locale has a name if and only if the first two arguments have names.

```cpp
const locale& operator=(const locale& other) noexcept;
```

- Effects: Creates a copy of other, replacing the current value.
- Returns: *this.

```cpp
~locale();
```

- A non-virtual destructor that throws no exceptions.

## 22.3.1.3 Locale members [locale.members]

```cpp
template <class Facet> locale combine(const locale& other) const;
```

- Effects: Constructs a locale incorporating all facets from *this except for that one facet of other that is identified by Facet.
- Returns: The newly created locale.
- Throws: runtime_error if has_facet<Facet>(other) is false.
- Remarks: The resulting locale has no name.

```cpp
basic_string<char> name() const;
```

- Returns: The name of *this, if it has one; otherwise, the string "*".

## 22.3.1.4 Locale operators [locale.operators]

```cpp
bool operator==(const locale& other) const;
```

- Returns: true if both arguments are the same locale, or one is a copy of the other, or each has a name and the names are identical; false otherwise.

```cpp
bool operator!=(const locale& other) const;
```

- Returns: !(*this == other).

```cpp
template <class charT, class traits, class Allocator>
bool operator()(const basic_string<charT, traits, Allocator>& s1,
const basic_string<charT, traits, Allocator>& s2) const;
```

- Effects: Compares two strings according to the collate<charT> facet.
- Remarks: This member operator template (and therefore locale itself) satisfies requirements for a comparator predicate template argument (Clause 25) applied to strings.
- Returns: use_facet<collate<charT>>(*this).compare(s1.data(), s1.data() + s1.size(), s2.data(), s2.data() + s2.size()) < 0

[Example: A vector of strings v can be collated according to collation rules in locale loc simply by (25.7.1, 23.3.11):

```cpp
std::sort(v.begin(), v.end(), loc);
```
— end example]

## 22.3.1.5 locale static members [locale.statics]

```cpp
static locale global(const locale& loc);
```

- 1. Sets the global locale to its argument.
- 2. Effects: Causes future calls to the constructor locale() to return a copy of the argument. If the argument has a name, does setlocale(LC_ALL, loc.name().c_str()); otherwise, the effect on the C locale, if any, is implementation-defined. No library function other than locale::global() shall affect the value returned by locale(). [ Note: See 22.6 for data race considerations when setlocale is invoked. — end note ]
- 3. Returns: The previous value of locale().

```cpp
static const locale& classic();
```

- 4. The "C" locale.
- 5. Returns: A locale that implements the classic "C" locale semantics, equivalent to the value locale("C").
- 6. Remarks: This locale, its facets, and their member functions, do not change with time.

## 22.3.2 Class locales [locale.global.templates]

```cpp
template <class Facet> const Facet& use_facet(const locale& loc);
```

- 1. Requires: Facet is a facet class whose definition contains the public static member id as defined in 22.3.1.1.2.
- 2. Returns: A reference to the corresponding facet of loc, if present.
- 3. Throws: bad_cast if has_facet<Facet>(loc) is false.
- 4. Remarks: The reference returned remains valid at least as long as any copy of loc exists.
- 5. template <class Facet> bool has_facet(const locale& loc) noexcept;
  Returns: true if the facet requested is present in loc; otherwise false.

## 22.3.3 Convenience interfaces [locale.convenience]

### 22.3.3.1 Character classification [classification]

```cpp
template <class charT> bool isspace (charT c, const locale& loc);
template <class charT> bool isprint (charT c, const locale& loc);
template <class charT> bool iscntrl (charT c, const locale& loc);
template <class charT> bool isupper (charT c, const locale& loc);
template <class charT> bool islower (charT c, const locale& loc);
template <class charT> bool isalpha (charT c, const locale& loc);
template <class charT> bool isdigit (charT c, const locale& loc);
template <class charT> bool isxdigit(charT c, const locale& loc);
template <class charT> bool isalnum (charT c, const locale& loc);
template <class charT> bool ispunct (charT c, const locale& loc);
template <class charT> bool isgraph (charT c, const locale& loc);
template <class charT> bool isblank (charT c, const locale& loc);
```

- 1. Each of these functions isF returns the result of the expression:

use_facet<ctype<charT>>(loc).is(ctype_base::F, c)

where F is the ctype_base::mask value corresponding to that function (22.4.1).232

### 22.3.3.2 Conversions [conversions]

### 22.3.3.2.1 Character conversions [conversions.character]

```cpp
template <class charT> charT toupper(charT c, const locale& loc);
```

- 1. Returns: use_facet<ctype<charT>>(loc).toupper(c).

```cpp
template <class charT> charT tolower(charT c, const locale& loc);
```

- 2. Returns: use_facet<ctype<charT>>(loc).tolower(c).

### 22.3.3.2.2 Class template wstring_convert [conversions.string]

Class template wstring_convert performs conversions between a wide string and a byte string. It lets you specify a code conversion facet (like class template codecvt) to perform the conversions, without affecting any streams or locales. [Example: If you want to use the code conversion facet codecvt_utf8 to output to cout a UTF-8 multibyte sequence corresponding to a wide string, but you don't want to alter the locale for cout, you can write something like:

```cpp
wstring_convert<std::codecvt_utf8<char_t>> myconv;
std::string mbsstring = myconv.to_bytes(L"Hello\n");
std::cout << mbsstring;
```
--end example--

```cpp
namespace std {
template <class Codecvt, class Elem = wchar_t,
        class Wide_alloc = allocator<Elem>,
        class Byte_alloc = allocator<char>>
class wstring_convert {
public:
    using byte_string = basic_string<char, char_traits<char>, Byte_alloc>;
    using wide_string = basic_string<Elem, char_traits<Elem>, Wide_alloc>;
    using state_type = typename Codecvt::state_type;
    using int_type = typename Codecvt::int_type;
    explicit wstring_convert(Codecvt* pvt = new Codecvt);
    wstring_convert(Codecvt* pvt, state_type state);
    explicit wstring_convert(const byte_string& byte_err,
                             const wide_string& wide_err = wide_string());
    ~wstring_convert();
    wstring_convert(const wstring_convert&) = delete;
    wstring_convert& operator=(const wstring_convert&) = delete;
    wide_string from_bytes(char byte);
    wide_string from_bytes(const char* ptr);
    wide_string from_bytes(const byte_string& str);
    wide_string from_bytes(const char* first, const char* last);
    byte_string to_bytes(Elem wchar);
    byte_string to_bytes(const Elem* wptr);
    byte_string to_bytes(const wide_string& wstr);
    byte_string to_bytes(const Elem* first, const Elem* last);
};
```

232) When used in a loop, it is faster to cache the ctype<> facet and use it directly, or use the vector form of ctype<>::is.
