
- `isspace(c)`: Is c whitespace (space `' '`, horizontal tab `'\t'`, newline `'\n'`, vertical tab `'\v'`, form feed `'\f'`, carriage return `'\r'`)?
- `isalpha(c)`: Is c a letter (`'a' .. 'z'`, `'A' .. 'Z'`)? Note: not underscore `'_'`.
- `isdigit(c)`: Is c a decimal digit (`'0' .. '9'`)?
- `isxdigit(c)`: Is c a hexadecimal digit (decimal digit or `'a' .. 'f'` or `'A' .. 'F'`)?
- `isupper(c)`: Is c an uppercase letter?
- `islower(c)`: Is c a lowercase letter?
- `isalnum(c)`: `isalpha(c)` or `isdigit(c)`.
- `iscntrl(c)`: Is c a control character (ASCII 0..31 and 127)?
- `ispunct(c)`: Is c not a letter, digit, whitespace, or invisible control character?
- `isprint(c)`: Is c printable (ASCII `' '` .. `'~'`)?
- `isgraph(c)`: `isalpha(c)` or `isdigit(c)` or `ispunct(c)`? Note: not space.

In addition, the standard library provides two useful functions for removing case differences: upper- and lowercase

- `toupper(c)`: c or c's uppercase equivalent
- `tolower(c)`: c or c's lowercase equivalent

The equivalent functions for wide characters are provided in `<cwctype>`.

The character classification functions are sensitive to the "C" locale (§39.5.1, §39.5.2). Equivalent functions for other locales are provided in `<locale>` (§39.5.1).

One reason that these character classification functions are useful is that character classification can be trickier than it might appear. For example, a novice might write:

```
if ('a' < ch && ch < 'z') // a character
```

This is more verbose (and most likely slower) than:

```
if (islower(ch))
```

```
// a lowercase character
```

Also, there is no guarantee that the characters are contiguous in a code space. Furthermore, the use of standard character classifications are far easier to convert to another locale: `if (islower(ch,danish))` // a lowercase character in Danish

```
// (assuming "danish" is the name for a Danish locale)
```

Note that Danish has three more lowercase characters than English, so that the initial explicit test using 'a' and 'z' would be flat wrong.

## 36.2.2 Character Traits

As shown in §23.2, a string template can, in principle, use any type with proper copy operations as its character type. However, efficiency can be improved and implementations can be simplified for types that don’t have user-defined copy operations. Consequently, the standard string requires that a type used as its character type be a POD (§8.2.6). This also helps to make I/O of strings simple and efficient.

The properties of a character type are defined by its `char_traits`. A `char_traits` is a specialization of the template:

```
template<typename C>
struct char_traits {};
```

All `char_traits` are defined in `std`, and the standard ones are presented in `<string>`. The general `char_traits` itself has no properties; only `char_traits` specializations for a particular character type have. Consider `char_traits<char>`:

```
template<>
struct char_traits<char> {
  // char_traits operations should not throw exceptions
  using char_type = char;
  using int_type = int; // type of integer value of character
  using off_type = streamoff; // offset in stream
  using pos_type = streampos; // position in stream
  using state_type = mbstate_t; // multibyte stream state (§39.4.6)
  // ...
};
```

The standard provides four specializations of `char_traits` (§iso.21.2.3):

```
template<> struct char_traits<char>;
template<> struct char_traits<char16_t>;
template<> struct char_traits<char32_t>;
template<> struct char_traits<wchar_t>;
```

The members of the standard `char_traits` are all static functions:

### `char_traits<C>` static Members (§iso.21.2)

- `c = to_char_type(i)`: int_type to char_type conversion
- `i = to_int_type(c)`: char_type to int_type conversion
- `eq_int_type(c,c2)`: `to_int_type(c)==to_int_type(c2)`
- `eq(c,c2)`: Is c treated as equal to c2?
- `lt(c,c2)`: Is c treated as less than c2?
- `i = compare(p,p2,n)`: Lexicographical compare of `[p:p+n)` and `[p2:p2+n)`
- `assign(c,c2)`: c=c2 for char_type
- `p2 = assign(p,n,c)`: Assign n copies of c to `[p:p+n)`; p2=p
- `p3 = move(p,p2,n)`: Copy `[p:p+n)` to `[p2:p2+n)`; `[p:p+n)` and `[p2:p2+n)` may overlap; p3=p
- `p3 = copy(p,p2,n)`: Copy `[p:p+n)` to `[p2:p2+n)`; `[p:p+n)` and `[p2:p2+n)` may not overlap; p3=p
- `n = length(p)`: n is the number of characters in `[p:q)`, where `*q` is the first element so that `eq(q,charT{})`
- `p2 = find(p,n,c)`: p points to the first occurrence of c in `[p:p+n)` or nullptr
- `i = eof()`: i is the int_type value representing end-of-file
- `i = not_eof(i)`: i if `!eq_int_type(i,eof())`; otherwise i can be any value not equal to eof()

Comparing with `eq()` is often not simply an `==`. For example, a case-insensitive `char_traits` would define its `eq()` so that `eq('b','B')` would return true.

Because `copy()` does not protect against overlapping ranges, it may be faster than `move()`.

The `compare()` function uses `lt()` and `eq()` to compare characters. It returns an `int`, where 0 represents an exact match, a negative number means that its first argument comes lexicographically before the second, and a positive number means that its first argument comes after its second.

The I/O-related functions are used by the implementation of low-level I/O (§38.6).

## 36.3 Strings

In `<string>`, the standard library provides a general string template `basic_string`:

```
template<typename C,
         typename Tr = char_traits<C>,
         typename A = allocator<C>>
class basic_string {
public:
  using traits_type = Tr;
  using value_type = typename Tr::char_type;
  using allocator_type = A;
  using size_type = typename allocator_traits<A>::size_type;
  using difference_type = typename allocator_traits<A>::difference_type;
  using reference = value_type&;
  using const_reference = const value_type&;
  using pointer = typename allocator_traits<A>::pointer;
  using const_pointer = typename allocator_traits<A>::const_pointer;
  using iterator = /* implementation-defined */;
  using const_iterator = /* implementation-defined */;
  using reverse_iterator = std::reverse_iterator<iterator>;
  using const_reverse_iterator = std::reverse_iterator<const_iterator>;
  static const size_type npos = -1; // integer representing end-of-string
  // ...
};
```

The elements (characters) are stored contiguously, so that low-level input operations can safely use a `basic_string`'s sequence of characters as a source or target.

The `basic_string` offers the strong guarantee (§13.2): if a `basic_string` operation throws, the string is left unchanged.

Specializations are offered for a few standard character types:

```
using string = basic_string<char>;
using u16string = basic_string<char16_t>;
using u32string = basic_string<char32_t>;
using wstring = basic_string<wchar_t>;
```

All these strings provide a host of operations.

Like containers (Chapter 31), `basic_string` is not meant to be used as a base class and offers move semantics so that it can be efficiently returned by value.

### 36.3.1 string vs. C-Style Strings

I assume some familiarity with `string` from the many examples in this book, so I start with a few examples contrasting `string` use with the use of C-style strings (§43.4) which are popular with programmers primarily familiar with C and C-style C++.

Consider making up an email address by concatenating a user identifier and a domain name:

```
string address(const string& identifier, const string& domain)
{
  return identifier + '@' + domain;
}

void test()
{
  string t = address("bs","somewhere");
  cout << t << '\n';
}
```

This is trivial. Now consider a plausible C-style version. A C-style string is a pointer to an array of zero-terminated characters. The user controls allocation and is responsible for deallocation:

```
char* address(const char* identifier, const char* domain)
{
  int iden_len = strlen(identifier);
  int dom_len = strlen(domain);
  char* addr = (char*)malloc(iden_len+dom_len+2); // remember space for 0 and '@'
  strcpy(addr, identifier);
  addr[iden_len] = '@';
  strcpy(addr+iden_len+1, domain);
  return addr;
}

void test2()
{
  char* t = address("bs","somewhere");
  printf("%s\n",t);
  free(t);
}
```
