
Postconditions: flags() and mark_count() return that.flags() and that.mark_count(), respectively.

```cpp
basic_regex& assign(basic_regex&& that) noexcept;
```

Effects: move assigns from that into *this and returns *this.

Postconditions: flags() and mark_count() return the values that that.flags() and that.mark_count(), respectively, had before assignment. that is in a valid state with unspecified value.

```cpp
basic_regex& assign(const charT* ptr, flag_type f = regex_constants::ECMAScript);
```

Returns: assign(string_type(ptr), f).

```cpp
basic_regex& assign(const charT* ptr, size_t len, flag_type f = regex_constants::ECMAScript);
```

Returns: assign(string_type(ptr, len), f).

```cpp
template <class string_traits, class A>
basic_regex& assign(const basic_string<charT, string_traits, A>& s, flag_type f = regex_constants::ECMAScript);
```

Throws: regex_error if s is not a valid regular expression.

Returns: *this.

Effects: Assigns the regular expression contained in the string s, interpreted according the flags specified in f. If an exception is thrown, *this is unchanged.

Postconditions: If no exception is thrown, flags() returns f and mark_count() returns the number of marked sub-expressions within the expression.

```cpp
template <class InputIterator>
basic_regex& assign(InputIterator first, InputIterator last, flag_type f = regex_constants::ECMAScript);
```

Requires: The type InputIterator shall satisfy the requirements for an Input Iterator (24.2.3).

Returns: assign(string_type(first, last), f).

```cpp
basic_regex& assign(initializer_list<charT> il, flag_type f = regex_constants::ECMAScript);
```

Effects: Same as assign(il.begin(), il.end(), f).

Returns: *this.

## 28.8.4 basic_regex constant operations [re.regex.operations]

```cpp
unsigned mark_count() const;
```

Effects: Returns the number of marked sub-expressions within the regular expression.

```cpp
flag_type flags() const;
```

Effects: Returns a copy of the regular expression syntax flags that were passed to the object's constructor or to the last call to assign.

§ 28.8.4

## 28.8.5 basic_regex locale [re.regex.locale]

```cpp
locale_type imbue(locale_type loc);
```

- 1 Effects: Returns the result of traits_inst.imbue(loc) where traits_inst is a (default initialized) instance of the template type argument traits stored within the object. After a call to imbue the basic_regex object does not match any character sequence.

```cpp
locale_type getloc() const;
```

- 2 Effects: Returns the result of traits_inst.getloc() where traits_inst is a (default initialized) instance of the template parameter traits stored within the object.

## 28.8.6 basic_regex swap [re.regex.swap]

```cpp
void swap(basic_regex& e);
```

- 1 Effects: Swaps the contents of the two regular expressions.
- 2 Postcondition: *this contains the regular expression that was in e, e contains the regular expression that was in *this.
- 3 Complexity: constant time.

## 28.8.7 basic_regex non-member functions [re.regex.nonmemb]

### 28.8.7.1 basic_regex non-member swap [re.regex.nmswap]

```cpp
template<class charT, class traits>
void swap(basic_regex<charT, traits>& lhs, basic_regex<charT, traits>& rhs);
```

- 1 Effects: Calls lhs.swap(rhs).

## 28.9 Class template sub_match [re.submatch]

- 1 Class template sub_match denotes the sequence of characters matched by a particular marked sub-expression.

```cpp
namespace std {
 template <class BidirectionalIterator>
 class sub_match : public std::pair<BidirectionalIterator, BidirectionalIterator> {
 public:
   typedef typename iterator_traits<BidirectionalIterator>::
     value_type value_type;
   typedef typename iterator_traits<BidirectionalIterator>::
     difference_type difference_type;
   typedef BidirectionalIterator
     iterator;
   typedef basic_string<value_type>
     string_type;
   bool matched;
   constexpr sub_match();
   difference_type length() const;
   operator string_type() const;
   string_type str() const;
   int compare(const sub_match& s) const;
   int compare(const string_type& s) const;
   int compare(const value_type* s) const;
 };
```

§ 28.9

## 28.9.1 sub_match members [re.submatch.members]

```cpp
constexpr sub_match();
```

- 1 Effects: Value-initializes the pair base class subobject and the member matched.

```cpp
difference_type length() const;
```

- 2 Returns: (matched ? distance(first, second) : 0).

```cpp
operator string_type() const;
```

- 3 Returns: matched ? string_type(first, second) : string_type().

```cpp
string_type str() const;
```

- 4 Returns: matched ? string_type(first, second) : string_type().

```cpp
int compare(const sub_match& s) const;
```

- 5 Returns: str().compare(s.str()).

```cpp
int compare(const string_type& s) const;
```

- 6 Returns: str().compare(s).

```cpp
int compare(const value_type* s) const;
```

- 7 Returns: str().compare(s).

## 28.9.2 sub_match non-member operators [re.submatch.op]

```cpp
template <class BiIter>
bool operator==(const sub_match<BiIter>& lhs, const sub_match<BiIter>& rhs);
```

- 1 Returns: lhs.compare(rhs) == 0.

```cpp
template <class BiIter>
bool operator!=(const sub_match<BiIter>& lhs, const sub_match<BiIter>& rhs);
```

- 2 Returns: lhs.compare(rhs) != 0.

```cpp
template <class BiIter>
bool operator<(const sub_match<BiIter>& lhs, const sub_match<BiIter>& rhs);
```

- 3 Returns: lhs.compare(rhs) < 0.

```cpp
template <class BiIter>
bool operator<=(const sub_match<BiIter>& lhs, const sub_match<BiIter>& rhs);
```

- 4 Returns: lhs.compare(rhs) <= 0.

```cpp
template <class BiIter>
bool operator>=(const sub_match<BiIter>& lhs, const sub_match<BiIter>& rhs);
```

- Returns: lhs.compare(rhs) >= 0.

```cpp
template <class BiIter>
bool operator>(const sub_match<BiIter>& lhs, const sub_match<BiIter>& rhs);
```

- Returns: lhs.compare(rhs) > 0.

```cpp
template <class BiIter, class ST, class SA>
bool operator==(const basic_string<typename iterator_traits<BiIter>::value_type, ST, SA>& lhs,
                const sub_match<BiIter>& rhs);
```

- Returns: rhs.compare(lhs.c_str()) == 0.

```cpp
template <class BiIter, class ST, class SA>
bool operator!=(const basic_string<typename iterator_traits<BiIter>::value_type, ST, SA>& lhs,
                const sub_match<BiIter>& rhs);
```

- Returns: !(lhs == rhs).

```cpp
template <class BiIter, class ST, class SA>
bool operator!=(const basic_string<typename iterator_traits<BiIter>::value_type, ST, SA>& lhs,
                const sub_match<BiIter>& rhs);
```

- Returns: rhs.compare(lhs.c_str()) > 0.

```cpp
template <class BiIter, class ST, class SA>
bool operator>(const basic_string<typename iterator_traits<BiIter>::value_type, ST, SA>& lhs,
                const sub_match<BiIter>& rhs);
```

- Returns: rhs < lhs.

```cpp
template <class BiIter, class ST, class SA>
bool operator<(const sub_match<BiIter>& lhs,
               const sub_match<BiIter>& rhs);
```

- Returns: !(lhs < rhs).

```cpp
template <class BiIter, class ST, class SA>
bool operator<=(const sub_match<BiIter>& lhs,
                const sub_match<BiIter>& rhs);
```

- Returns: !(rhs < lhs).

```cpp
template <class BiIter, class ST, class SA>
bool operator>=(const sub_match<BiIter>& lhs,
                const basic_string<typename iterator_traits<BiIter>::value_type, ST, SA>& rhs);
```

```cpp
template <class BiIter, class ST, class SA>
bool operator==(const sub_match<BiIter>& lhs,
                const basic_string<typename iterator_traits<BiIter>::value_type, ST, SA>& rhs);
```

- Returns: lhs.compare(rhs.c_str()) == 0.

```cpp
template <class BiIter, class ST, class SA>
bool operator!=(const sub_match<BiIter>& lhs,
                const basic_string<typename iterator_traits<BiIter>::value_type, ST, SA>& rhs);
```

- Returns: !(lhs == rhs).

```cpp
template <class BiIter, class ST, class SA>
bool operator<(const sub_match<BiIter>& lhs,
               const basic_string<typename iterator_traits<BiIter>::value_type, ST, SA>& rhs);
```

- Returns: lhs.compare(rhs.c_str()) < 0.

```cpp
template <class BiIter, class ST, class SA>
bool operator>(const sub_match<BiIter>& lhs,
               const basic_string<typename iterator_traits<BiIter>::value_type, ST, SA>& rhs);
```

- Returns: rhs < lhs.

```cpp
template <class BiIter, class ST, class SA>
bool operator>=(const sub_match<BiIter>& lhs,
                const basic_string<typename iterator_traits<BiIter>::value_type, ST, SA>& rhs);
```

- Returns: !(lhs < rhs).

```cpp
template <class BiIter, class ST, class SA>
bool operator<=(const sub_match<BiIter>& lhs,
                const basic_string<typename iterator_traits<BiIter>::value_type, ST, SA>& rhs);
```

- Returns: !(rhs < lhs).

```cpp
template <class BiIter>
bool operator==(typename iterator_traits<BiIter>::value_type const* lhs,
                const sub_match<BiIter>& rhs);
```

- Returns: rhs.compare(lhs) == 0.

```cpp
template <class BiIter>
bool operator!=(typename iterator_traits<BiIter>::value_type const* lhs,
                const sub_match<BiIter>& rhs);
```

- Returns: !(lhs == rhs).

```cpp
template <class BiIter>
bool operator<(typename iterator_traits<BiIter>::value_type const* lhs,
               const sub_match<BiIter>& rhs);
```

- Returns: rhs.compare(lhs) > 0.

```cpp
template <class BiIter>
bool operator>(typename iterator_traits<BiIter>::value_type const* lhs,
               const sub_match<BiIter>& rhs);
```

- Returns: rhs < lhs.

§ 28.9.2
