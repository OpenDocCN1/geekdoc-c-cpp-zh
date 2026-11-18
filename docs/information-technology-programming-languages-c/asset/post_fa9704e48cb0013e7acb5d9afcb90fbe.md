
## 25.4.3.1.2 numpunct virtual functions [facet.numpunct.virtuals]

```cpp
char_type do_decimal_point() const;
```

1 Returns: A character for use as the decimal radix separator. The required specializations return '.' or L'.'.

```cpp
char_type do_thousands_sep() const;
```

2 Returns: A character for use as the digit group separator. The required specializations return ',' or L','.

```cpp
string_type do_grouping() const;
```

3 Returns: A basic_string<char> vec used as a vector of integer values, in which each element vec[i] represents the number of digits[241] in the group at position i, starting with position 0 as the rightmost group. If vec.size() == i, the number is the same as group (i - 1); if (i < 0 || vec[i] <= 0 || vec[i] == CHAR_MAX), the size of the digit group is unlimited.

241) Thus, the string "\003" specifies groups of 3 digits each, and "\3" probably indicates groups of 51 (!) digits each, because 51 is the ASCII value of "3".

4 The required specializations return the empty string, indicating no grouping.

```cpp
string_type do_truename() const;
string_type do_falsename() const;
```

5 Returns: A string representing the name of the boolean value true or false, respectively.

6 In the base class implementation these names are "true" and "false", or L"true" and L"false".

## 25.4.3.2 Class template numpunct_byname [locale.numpunct.byname]

```cpp
namespace std {
template <class charT>
class numpunct_byname : public numpunct<charT> {
  // this class is specialized for char and wchar_t.
public:
  using char_type = charT;
  using string_type = basic_string<charT>;

  explicit numpunct_byname(const char*, size_t refs = 0);
  explicit numpunct_byname(const string&, size_t refs = 0);

protected:
  ~numpunct_byname();
};
}
```

## 25.4.4 The collate category [category.collate]

## 25.4.4.1 Class template collate [locale.collate]

```cpp
namespace std {
template <class charT>
class collate : public locale::facet {
public:
  using char_type = charT;
  using string_type = basic_string<charT>;

  explicit collate(size_t refs = 0);
  int compare(const charT* low1, const charT* high1,
              const charT* low2, const charT* high2) const;
  string_type transform(const charT* low, const charT* high) const;
  long hash(const charT* low, const charT* high) const;
  static locale::id id;
protected:
  ~collate();
  virtual int do_compare(const charT* low1, const charT* high1,
                         const charT* low2, const charT* high2) const;
  virtual string_type do_transform(const charT* low, const charT* high) const;
  virtual long do_hash(const charT* low, const charT* high) const;
};
}
```

1 The class template<collate<charT>> provides features for use in the collation (comparison) and hashing of strings. A local member function template, operator(), uses the collate facet to allow a locale to act directly as the predicate argument for standard algorithms (Clause 28) and containers operating on strings. The specializations required in Table 69 (25.3.1.1.1), namely collate<char> and collate<wchar_t>, apply lexicographic ordering (28.7.10).

2 Each function compares a string of characters *p in the range [low, high).

## 25.4.4.1.1 collate members

```cpp
int compare(const charT* low1, const charT* high1,
            const charT* low2, const charT* high2) const;
```

1 Returns: do_compare(low1, high1, low2, high2).

```cpp
string_type transform(const charT* low, const charT* high) const;
```

2 Returns: do_transform(low, high).

```cpp
long hash(const charT* low, const charT* high) const;
```

3 Returns: do_hash(low, high).

## 25.4.4.1.2 collate virtual functions

```cpp
int do_compare(const charT* low1, const charT* high1,
               const charT* low2, const charT* high2) const;
```

1 Returns: 1 if the first string is greater than the second, -1 if less, zero otherwise. The specializations required in Table 69 (25.3.1.1.1), namely collate<char> and collate<wchar_t>, implement a lexicographical comparison (28.7.10).

```cpp
string_type do_transform(const charT* low, const charT* high) const;
```

2 Returns: A basic_string<charT> value that, compared lexicographically with the result of calling transform() on another string, yields the same result as calling do_compare() on the same two strings.242)

242) This function is useful when one string is being compared to many other strings.

```cpp
long do_hash(const charT* low, const charT* high) const;
```

3 Returns: An integer value equal to the result of calling hash() on any other string for which do_compare() returns 0 (equal) when passed the two strings. [Note: The probability that the result equals that for another string which does not compare equal should be very small, approaching (1.0/numeric_limits<unsigned long>::max()). — end note]

## 25.4.4.2 Class template collate_byname [locale.collate.byname]

```cpp
namespace std {
template <class charT>
class collate_byname : public collate<charT> {
public:
  using string_type = basic_string<charT>;
  explicit collate_byname(const char*, size_t refs = 0);
  explicit collate_byname(const string&, size_t refs = 0);
protected:
  ~collate_byname();
};
}
```

## 25.4.5 The time category [category.time]

1 Templates time_get<charT, InputIterator> and time_put<charT, OutputIterator> provide date and time formatting and parsing. All specifications of member functions for time_put and time_get in the subclasses of 25.4.5 only apply to the specializations required in Tables 69 and 70 (25.3.1.1.1). Their members use their ios_base&, ios_base::iostate&, and fill arguments as described in 25.4, and the ctype<> facet, to determine formatting details.

## 25.4.5.1 Class template time_get [locale.time.get]

```cpp
namespace std {
class time_base {
public:
  enum dateorder { no_order, dmy, mdy, ymd, ydm };
};
template <class charT, class InputIterator = istreambuf_iterator<charT>>
class time_get : public locale::facet, public time_base {
public:
  using char_type = charT;
  using iter_type = InputIterator;
  explicit time_get(size_t refs = 0);
  dateorder date_order() const { return do_date_order(); }
  iter_type get_time(iter_type s, iter_type end, ios_base& f,
                     ios_base::iostate& err, tm* t) const;
  iter_type get_date(iter_type s, iter_type end, ios_base& f,
                     ios_base::iostate& err, tm* t) const;
  iter_type get_weekday(iter_type s, iter_type end, ios_base& f,
                        ios_base::iostate& err, tm* t) const;
  iter_type get_month(iter_type s, iter_type end, ios_base& f,
                      ios_base::iostate& err, tm* t) const;
  iter_type get_year(iter_type s, iter_type end, ios_base& f,
                     ios_base::iostate& err, tm* t) const;
  iter_type get(iter_type s, iter_type end, ios_base& f,
                ios_base::iostate& err, tm* t, char format, char modifier = 0) const;
  iter_type get(iter_type s, iter_type end, ios_base& f,
                ios_base::iostate& err, tm* t, const char_type* fmt,
                const char_type* ftend) const;

  static locale::id id;

protected:
  time_get();
  virtual dateorder do_date_order() const;
  virtual iter_type do_get_time(iter_type s, iter_type end, ios_base&,
                                ios_base::iostate& err, tm* t) const;
  virtual iter_type do_get_date(iter_type s, iter_type end, ios_base&,
                                ios_base::iostate& err, tm* t) const;
  virtual iter_type do_get_weekday(iter_type s, iter_type end, ios_base&,
                                   ios_base::iostate& err, tm* t) const;
  virtual iter_type do_get_monthname(iter_type s, iter_type end, ios_base&,
                                     ios_base::iostate& err, tm* t) const;
  virtual iter_type do_get_year(iter_type s, iter_type end, ios_base&,
                                ios_base::iostate& err, tm* t) const;
  virtual iter_type do_get(iter_type s, iter_type end, ios_base&,
                           ios_base::iostate& err, tm* t, char format, char modifier) const;
};
}
```

1 time_get is used to parse a character sequence, extracting components of a time or date into a struct tm object. Each get member parses a format as produced by a corresponding format specifier to time_put<>::put. If the sequence being parsed matches the correct format, the corresponding members of the struct tm argument are set to the values used to produce the sequence; otherwise either an error is reported or unspecified values are assigned.243)

2 If the end iterator is reached during parsing by any of the get() member functions, the member sets ios_base::eofbit in err.

## 25.4.5.1.1 time_get members

- 1 Returns: do_date_order().
- iter_type get_time(iter_type s, iter_type end, ios_base& str, ios_base::iostate& err, tm* t) const;
- 2 Returns: do_get_time(s, end, str, err, t).
- iter_type get_date(iter_type s, iter_type end, ios_base& str, ios_base::iostate& err, tm* t) const;
- 3 Returns: do_get_date(s, end, str, err, t).
- iter_type get_weekday(iter_type s, iter_type end, ios_base& str, ios_base::iostate& err, tm* t) const;
- iter_type get_monthname(iter_type s, iter_type end, ios_base& str, ios_base::iostate& err, tm* t) const;
- 4 Returns: do_get_weekday(s, end, str, err, t) or do_get_monthname(s, end, str, err, t).
- iter_type get_year(iter_type s, iter_type end, ios_base& str, ios_base::iostate& err, tm* t) const;

243) In other words, user confirmation is required for reliable parsing of user-entered dates and times, but machine-generated formats can be parsed reliably. This allows parsers to be aggressive about interpreting user variations on standard formats.
