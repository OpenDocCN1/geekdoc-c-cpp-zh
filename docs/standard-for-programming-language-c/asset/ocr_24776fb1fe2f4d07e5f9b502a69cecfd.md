# 28.7 Class template regex_traits

```
namespace std {
template <class charT>
struct regex_traits {
  using char_type = charT;
  using string_type = basic_string<char_type>;
  using locale_type = locale;
  using char_class_type = bitmask_type;

  regex_traits();

  static size_t length(const charT* p);
  charT translate(charT c) const;
  charT translate_nocase(charT c) const;
  template <class ForwardIterator>
    string_type transform(ForwardIterator first, ForwardIterator last) const;
  template <class ForwardIterator>
    string_type transform_primary(ForwardIterator first, ForwardIterator last) const;
  template <class ForwardIterator>
    ForwardIterator lookup_collatename(ForwardIterator first, ForwardIterator last) const;
  template <class ForwardIterator>
    char_class_type lookup_classname(ForwardIterator first, ForwardIterator last, bool icase = false) const;
  bool isctype(charT c, char_class_type f) const;
  int value(charT ch, int radix) const;
  locale_type imbue(locale_type l);
  locale_type getloc() const;
};
}
```

+   1 The specializations regex_traits<char> and regex_traits<wchar_t> shall be valid and shall satisfy the requirements for a regular expression traits class (28.3).

```
using char_class_type = bitmask_type;
```

+   2 The type char_class_type is used to represent a character classification and is capable of holding an implementation specific set returned by lookup_classname.

```
static size_t length(const charT* p);
```

+   3 Returns: char_traits<charT>::length(p).

```
charT translate(charT c) const;
```

+   4 Returns: c.

```
charT translate_nocase(charT c) const;
```

+   5 Returns: use_facet<ctype<charT>>(getloc()).tolower(c).

```
template <class ForwardIterator>
string_type transform(ForwardIterator first, ForwardIterator last) const;
```

+   6 Effects: As if by:
+   string_type str(first, last);
+   return use_facet<collate<charT>>(getloc()).transform(&*str.begin(), &*str.begin() + str.length());