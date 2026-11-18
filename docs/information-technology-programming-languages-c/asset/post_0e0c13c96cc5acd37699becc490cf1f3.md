
## 25.4.1.3.2 ctype<char> members

- 1. In the following member descriptions, for unsigned char values v where v >= table_size, table()[v] is assumed to have an implementation-specific value (possibly different for each such value v) without performing the array lookup.

```
explicit ctype(const mask* tbl = nullptr, bool del = false, size_t refs = 0);
```

- 2. Requires: tbl either 0 or an array of at least table_size elements.

- 3. Effects: Passes its refs argument to its base class constructor.

```
bool is(mask m, char c) const;
const char* is(const char* low, const char* high, mask* vec) const;
```

- 4. Effects: The second form, for all *p in the range [low, high), assigns into vec[p - low] the value table()[ (unsigned char)*p].

- 5. Returns: The first form returns table()[ (unsigned char)c ] & m; the second form returns high.

```
const char* scan_is(mask m, const char* low, const char* high) const;
```

- 6. Returns: The smallest p in the range [low, high) such that table()[ (unsigned char) *p ] & m is true.

- 7. Returns: The smallest p in the range [low, high) such that table()[ (unsigned char) *p ] & m is false.

```
const char* scan_not(mask m, const char* low, const char* high) const;
```

- 8. Returns: do_toupper(c) or do_toupper(low, high), respectively.

```
char toupper(char c) const;
const char* toupper(char* low, const char* high) const;
```

- 9. Returns: do_tolower(c) or do_tolower(low, high), respectively.

```
char tolower(char c) const;
const char* tolower(char* low, const char* high) const;
```

- 10. Returns: do_widen(c) or do_widen(low, high, to), respectively.

```
char widen(char c) const;
const char* widen(const char* low, const char* high, char* to) const;
```

- 11. Returns: do_narrow(c, dfault) or do_narrow(low, high, dfault, to), respectively.

```
char narrow(char c, char dfault) const;
const char* narrow(const char* low, const char* high, char dfault, char* to) const;
```

- 12. Returns: The first constructor argument, if it was nonzero, otherwise classic_table().

```
const mask* table() const noexcept;
```

## 25.4.1.3.3 ctype<char> static members

- 1. Returns: A pointer to the initial element of an array of size table_size which represents the classifications of characters in the "C" locale.

## 25.4.1.3.4 ctype<char> virtual functions

```
char do_toupper(char) const;
const char* do_toupper(char* low, const char* high) const;
char do_tolower(char) const;
const char* do_tolower(char* low, const char* high) const;

virtual char do_widen(char c) const;
virtual const char* do_widen(const char* low, const char* high, char* to) const;
virtual char do_narrow(char c, char dfault) const;
virtual const char* do_narrow(const char* low, const char* high,
char dfault, char* to) const;
```

- 1. These functions are described identically as those members of the same name in the ctype class template (25.4.1.1).

## 25.4.1.4.1 Class template codecvt

```
namespace std {
class codecvt_base {
public:
enum result { ok, partial, error, noconv };
};

template <class internT, class externT, class stateT>
class codecvt : public locale::facet, public codecvt_base {
public:
using intern_type = internT;
using extern_type = externT;
using state_type = stateT;

explicit codecvt(size_t refs = 0);

result out(
stateT& state,
const internT* from, const internT* from_end, const internT*& from_next,
externT* to, externT* to_end, externT*& to_next) const;

result unshift(
stateT& state,
externT* to, externT* to_end, externT*& to_next) const;

result in(
stateT& state,
const externT* from, const externT* from_end, const externT*& from_next,
internT* to, internT* to_end, internT*& to_next) const;

int encoding() const noexcept;
bool always_noconv() const noexcept;
int length(stateT&, const externT* from, const externT* end, size_t max) const;
int max_length() const noexcept;

static locale::id id;

protected:
~codecvt();
virtual result do_out(
stateT& state,
const internT* from, const internT* from_end, const internT*& from_next,
externT* to, externT* to_end, externT*& to_next) const;
virtual result do_in(
stateT& state,
const externT* from, const externT* from_end, const externT*& from_next,
internT* to, internT* to_end, internT*& to_next) const;
virtual result do_unshift(
stateT& state,
externT* to, externT* to_end, externT*& to_next) const;
virtual int do_encoding() const noexcept;
virtual bool do_always_noconv() const noexcept;
virtual int do_length(stateT&, const externT* from, const externT* end, size_t max) const;
virtual int do_max_length() const noexcept;
};
```

- 1. The class codecvt<internT, externT, stateT> is for use when converting from one character encoding to another, such as from wide characters to multibyte characters or between wide character encodings such as Unicode and EBC.

- 2. The stateT argument selects the pair of character encodings being mapped between.

- 3. The specializations required in Table 69 (25.3.1.1.1) convert the implementation-defined native character set. codecvt<char, char, mbstate_t> implements a degenerate conversion; it does not convert at all. The specialization codecvt<char16_t, char, mbstate_t> converts between the UTF-16 and UTF-8 encoding forms, and the specialization codecvt<char32_t, char, mbstate_t> converts between the UTF-32 and UTF-8 encoding forms. codecvt<wchar_t, char, mbstate_t> converts between the native character sets for narrow and wide characters. Specializations on mbstate_t perform conversion between encodings known to the library implementer. Other encodings can be converted by specializing on a user-defined stateT type. Objects of type stateT can contain any state that is useful to communicate to or from the specialized do_in or do_out members.

## 25.4.1.4.1 codecvt members [locale.codecvt.members]

```
result out(
stateT& state,
const internT* from, const internT* from_end, const internT*& from_next,
externT* to, externT* to_end, externT*& to_next) const;
```

- 1. Returns: do_out(state, from, from_end, from_next, to, to_end, to_next).

```
result unshift(stateT& state, externT* to, externT* to_end, externT* to_next) const;
```

- 2. Returns: do_unshift(state, to, to_end, to_next).

```
result in(
stateT& state,
const externT* from, const externT* from_end, const externT*& from_next,
internT* to, internT* to_end, internT*& to_next) const;
```

- 3. Returns: do_in(state, from, from_end, from_next, to, to_end, to_next).

```
int encoding() const noexcept;
```

- 4. Returns: do_encoding().

```
bool always_noconv() const noexcept;
```

- 5. Returns: do_always_noconv().

```
int length(stateT& state, const externT* from, const externT* from_end, size_t max) const;
```

- 6. Returns: do_length(state, from, from_end, max).

```
int max_length() const noexcept;
```

- 7. Returns: do_max_length().

## 25.4.1.4.2 codecvt virtual functions

```
result do_out(
 stateT& state,
 const internT* from, const internT* from_end, const internT*& from_next,
 externT* to, externT* to_end, externT*& to_next) const;
```

```
result do_in(
 stateT& state,
 const externT* from, const externT* from_end, const externT*& from_next,
 internT* to, internT* to_end, internT*& to_next) const;
```

- 1. Requires: (from <= from_end && <= to_end) well-defined and true: state initialized, if at the beginning of a sequence, or else equal to the result of converting the preceding characters in the sequence.

- 2. Effects: Translates characters in the source range [from, from_end), placing the results in sequential positions starting at destination to. Converts no more than (from_end – from) source elements, and stores no more than (to_end – to) destination elements. Stops if it encounters a character it cannot convert. It always leaves the from_next and to_next pointers pointing one beyond the last element successfully converted. If returns noconv, internT and externT are the same type and the converted sequence is identical to the input sequence, [from, from_next). to_next is set equal to to, the value of state is unchanged, and there are no changes to the values in [to, to_end).

- 3. A codecvt facet that is used by basic_filebuf (30.9) shall have the property that if do_out(state, from, from_end, from_next, to, to_end, to_next) would return ok, where from != from_end, then do_out(state, from, from + 1, from_next, to, to_end, to_next) shall also return ok, and that if do_in(state, from, from_end, from_next, to, to_end, to_next) would return ok, where to != to_end, then do_in(state, from, from_end, from_next, to, to + 1, to_next) shall also return ok. [Note: As a result of operations on state, it can return ok or partial and set from_next == from and to_next == to. — end note]

- 4. Remarks: Its operations on state are unspecified. [Note: This argument can be used, for example, to maintain shift state, to specify conversion options (such as count only), or to identify a cache of seek offsets. — end note]

- 5. Returns: An enumeration value, as summarized in Table 71.

236) Informally, this means that basic_filebuf assumes that the mappings from internal to external characters is 1 to N: a codecvt facet that is used by basic_filebuf must be able to translate characters one internal character at a time.
