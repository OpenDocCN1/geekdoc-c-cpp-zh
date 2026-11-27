```
const mask* table() const noexcept;
```

Returns: The first constructor argument, if it was nonzero, otherwise classic_table().

# 22.4.1.3 ctype<char> static members [facet.ctype.char.statics]

```
static const mask* classic_table() const noexcept;
```

Returns: A pointer to the initial element of an array of size table_size which represents the classifications of characters in the "C" locale.

# 22.4.1.3.4 ctype<char> virtual functions [facet.ctype.char.virtuals]

```
char do_toupper(char) const;
const char* do_toupper(char* low, const char* high) const;
char do_tolower(char) const;
const char* do_tolower(char* low, const char* high) const;

virtual char do_widen(char c) const;
virtual const char* do_widen(const char* low,
const char* high,
char* to) const;

virtual const char* do_narrow(char c, char dfault) const;
virtual const char* do_narrow(const char* low,
const char* high,
char dfault, char* to) const;
```

These functions are described identically as those members of the same name in the ctype class template (22.4.1.1.1).

# 22.4.1.4 Class template codecvt [locale.codecvt]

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
```