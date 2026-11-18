Effects: Constructs a locale incorporating all facets from the first argument except that of type Facet, and installs the second argument as the remaining facet. If f is null, the resulting object is a copy of other.

Remarks: The resulting locale has no name.

```
locale(const locale& other, const locale& one, category cats);
```

Effects: Constructs a locale incorporating all facets from the first argument except those that implement cats, which are instead incorporated from the second argument.

Remarks: The resulting locale has a name if and only if the first two arguments have names.

```
const locale& operator=(const locale& other) noexcept;
```

```
~locale();
```

A non-virtual destructor that throws no exceptions.

# 22.3.1.3 locale members

```
template <class Facet> locale combine(const locale& other) const;
```

Effects: Constructs a locale incorporating all facets from *this except for that one facet of other that is identified by Facet.

Returns: The newly created locale.

Throws: runtime_error if has_facet<Facet>(other) is false.

Remarks: The resulting locale has no name.

```
basic_string<char> name() const;
```

Returns: The name of *this, if it has one; otherwise, the string "*". If *this has a name, then locale(name()).c_str()) is equivalent to *this. Details of the contents of the resulting string are otherwise implementation-definedreturn value of locale::name.

# 22.3.1.4 locale operators

```
bool operator==(const locale& other) const;
```

Returns: true if both arguments are the same locale, or one is a copy of the other, or each has a name and the names are identical; false otherwise.

```
bool operator!=(const locale& other) const;
```

Returns: The result of the expression: !(*this == other).

```
template <class charT, class traits, class Allocator>
bool operator()(const basic_string<charT,traits,Allocator>& s1,
const basic_string<charT,traits,Allocator>& s2) const;
```

Effects: Compares two strings according to the collate<charT> facet.

Remarks: This member operator template (and therefore locale itself) satisfies requirements for a comparator predicate template argument (Clause 25) applied to strings.

Returns: The result of the following expression:

§ 22.3.1.4