
## 39.4 Standard facets

In <locale>, the standard library provides these facets:

| Facet | Description | Members | Section |
|---|---|---|---|
| collate | String comparison | collate<C> | §39.4.1 |
| numeric | Numeric formatting | numpunct<C><br>num_get<C,In><br>num_put<C,Out> | §39.4.2 |
| monetary | Money formatting | moneypunct<C><br>moneypunct<C,International><br>money_get<C,In><br>money_put<C,Out> | §39.4.3 |
| time | Date and time formatting | time_put<C,Out><br>time_put<byname,C,Out><br>time_get<C,In> | §39.4.4 |
| ctype | Character classification | ctype<C><br>codecvt<In,En,Ss><br>codecvt_byname<In,En,Ss> | §39.4.5 |
| messages | Message retrieval | messages<C> | §39.4.7 |

The details are explained in the referenced subsections.
When instantiating a facet from this table, C must be a character type (§36.1). These facets are guaranteed to be defined for char or wchar_t. In addition, ctype<C> is guaranteed to support char16_t and char32_t. A user who needs standard I/O to deal with another character type X must rely on implementation-specific facet specializations or provide suitable versions of facets for X.
For example, codecvt<C,char,mbstate_t> (§39.4.6) might be needed to control conversions between X and char.

International can be true or false; true means that a three-character (plus zero terminator) “international” representation of a currency symbol is used (§39.4.3), such as USD and BRL.
A shift-state parameter, SS, is used to represent the shift states of a multibyte character representation (§39.4.6). In <cwchar>, mbstate_t is defined to represent any of the conversion states that can occur in an implementation-defined set of supported multibyte character encoding rules. The equivalent to mbstate_t for an arbitrary character type X is char_traits<X>::state_type (§36.22).

In and Out are input iterators and output iterators, respectively (§33.1.2, §33.1.4). Providing the _put and _get facets with these template arguments allows a programmer to provide facets that access nonstandard buffers (§39.4.2.2). Buffers associated with iostreams are stream buffers, so the iterators provided for these are ostreambuf_iterators (§38.6.3, §39.4.2.2). Consequently, the function failed() is available for error handling (§38.6.3).

Each standard facet has a _byname version. An F_byname facet is derived from the facet F. F_byname provides the identical interface to F, except that it adds a constructor taking a string argument naming a locale (e.g., see §39.4.1). The F_byname(name) provides the appropriate semantics for F defined in locale(name). For example:

```
sort(v.begin(),v.end(),collate_byname("da_DK")); // sort using character comparison from "da_DK"
```

The idea is to pick a version of a standard facet from a named locale (§39.2.1) in the program's execution environment. This implies that `_byname` constructors are very slow compared to constructors that do not need to consult the environment. It is almost always faster to construct a `locale` and then to access its `facets` than it is to use `_byname facets` in many places in a program. Thus, reading a `facet` from the environment once and then using the copy in main memory repeatedly is usually a good idea. For example:

```
locale dk("da-DK"); // read the Danish locale (including all of its facets) once
// then use the dk locale and its facets as needed

void f(vector<string>& v, const locale& loc)
{
    const collate<char>& col (use_facet<collate<char>>(dk));
    const ctype<char>& ctyp (use_facet<ctype<char>>(dk));

    locale dk1 (loc,&col); // use Danish string comparison
    locale dk2 (dk1,&ctyp); // use Danish character classification and string comparison

    sort(v.begin(),v.end(),dk2);
    // ...
}
```

This `dk` locale will use Danish-style strings but will retain the default conventions for numbers.

The notion of categories gives a simpler way of manipulating standard `facets` in `locales`. For example, given the `dk` locale, we can construct a `locale` that reads and compares strings according to the rules of Danish (which has three more vowels than English) but that retains the syntax of numbers used in C++:

```
locale dk_us(locale::classic(),dk_collate_ctype); // Danish letters, American numbers
```

The presentations of individual standard `facets` contain more examples of `facet` use. In particular, the discussion of `collate` (§39.4.1) brings out many of the common structural aspects of `facets`.

Standard `facets` often depend on each other. For example, `num_put` depends on `numpunct`. Only if you have a detailed knowledge of individual `facets` can you successfully mix and match `facets` or add new versions of the standard `facets`. In other words, beyond the simple operations (such as `imbue()` for `iostreams` and using `collate` for `sort()`), the `locale` mechanisms are not meant to be directly used by novices. For an extensive discussion of `locales`, see [Langer,2000].

The design of an individual facet is often messy. The reason is partially that facets have to reflect messy cultural conventions outside the control of the library designer, and partially that the C++ standard library facilities have to remain largely compatible with what is offered by the C standard library and various platform-specific standards.

On the other hand, the framework provided by `locales` and `facets` is general and flexible. A `facet` can be designed to hold any data, and the `facet`'s operations can provide any desired operation based on that data. If the behavior of a new `facet` isn't overconstrained by convention, its design can be simple and clean (§39.3.2).

### 39.4.1 string Comparison

The standard collate facet provides ways of comparing arrays of characters:

```
template<class C>
class collate : public locale::facet {
public:
    using char_type = C;
    using string_type = basic_string<C>;

    explicit collate(size_t l = 0);

    int compare(const C* b, const C* e, const C* b2, const C* e2) const
        { return do_compare(b,e,b2,e2); }

    long hash(const C* b, const C* e) const
        { return do_hash(b,e); }

    string_type transform(const C* b, const C* e) const
        { return do_transform(b,e); }

    static locale::id id; // facet identifier object (§39.2, §39.3, §39.3.1)

protected:
    //collate(); // note: protected destructor
    virtual int do_compare(const C* b, const C* e, const C* b2, const C* e2) const;
    virtual string_type do_transform(const C* b, const C* e) const;
    virtual long do_hash(const C* b, const C* e) const;
};
```

This defines two interfaces:

- The public interface for users of the facet.
- The protected interface for implementers of derived facets.

The constructor argument specifies whether a locale or a user is responsible for deleting the facet. The default (0) means “let the locale manage” (§39.3).

All standard-library facets share a common structure, so the salient facts about a facet can be summarized by the key functions:

| collate<C> facet (§iso.22.4.4.1) |
| --- |
| int compare(const C* b, const C* e, const C* b2, const C* e2) const; |
| long hash(const C* b, const C* e) const; |
| string_type transform(const C* b, const C* e) const; |

To define a facet use collate as the pattern. To derive from a standard pattern, simply define the do_* versions of the key functions providing the facet’s functionality. The full declarations of functions are listed (rather than use patterns) to give sufficient information to write an overriding do_* function. For an example, see §39.4.1.1.

The hash() function calculates a hash value for its input string. Obviously, this can be useful for building hash tables.

The transform() function produces a string that, when compared to another transform()ed string, gives the same result as comparing the strings. That is:

```
cf.compare(cf.transform(s),cf.transform(s2)) == cf.compare(s,s2)
```

The purpose of transform() is to allow optimization of code in which a string is compared to many others. This is useful when implementing a search among a set of strings.

The compare() function does the basic string comparison according to the rules defined for a particular collate. It returns:

- 1 if the first string is lexicographically greater than the second
- 0 if the strings are identical
- -1 if the second string is greater than the first

For example:

```
void f(const string& s1, const string& s2, const collate<char>& cmp)
{
    const char* cs1 {s1.data()}; // because compare() operates on char[]
    const char* cs2 {s2.data()};

    switch (cmp.compare(cs1,cs1+s1.size(),cs2,cs2+s2.size())) {
    case 0: // identical strings according to cmp
        // ...
        break;
    case -1: // s1 < s2
        // ...
        break;
    case 1: // s1 > s2
        // ...
        break;
    }
}
```

The collate member functions compare [b:e) ranges of C rather than basic_strings or zero-terminated C-style strings. In particular, a C with the numeric value 0 is treated as an ordinary character rather than as a terminator.

The standard library string is not locale sensitive. That is, it compares strings according to the rules of the implementation's character set (§6.2.3). Furthermore, the standard string does not provide a direct way of specifying comparison criteria (Chapter 36). To do a locale-sensitive comparison, we can use a collate's compare(). For example:

```
void f(const string& s1, const string& s2, const string& name)
{
    bool b {s1==s2}; // compare using implementation's character set values

    const char* s1b {s1.data()}; // get start of data
    const char* s1e {s1.data()+s1.size()}; // get end of data
    const char* s2b {s2.data()};
    const char* s2e {s2.data()+s2.size()};
}
```
