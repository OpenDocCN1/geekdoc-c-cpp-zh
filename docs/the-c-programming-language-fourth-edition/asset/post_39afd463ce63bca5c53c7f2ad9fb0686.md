
## `narrow` and `widen`
A call `narrow(b,e,def,v)` takes each character in the range [b:e) and places a narrowed version in the corresponding position in the array `v`.

The general idea is that `narrow()` converts from a larger character set to a smaller one and that `widen()` performs the inverse operation. For a character `c` from the smaller character set, we expect:
`c == narrow(widen(c,0)) // not guaranteed`

This is true provided that the character represented by `c` has only one representation in “the smaller character set.” However, that is not guaranteed. If the characters represented by a `char` are not a subset of those represented by the larger character set (`C`), we should expect anomalies and potential problems with code treating characters generically.

Similarly, for a character `ch` from the larger character set, we might expect:
`widen(narrow(ch,def)) == ch || widen(narrow(ch,def)) == widen(def) // not guaranteed`

However, even though this is often the case, it cannot be guaranteed for a character that is represented by several values in the larger character set but only once in the smaller character set. For example, a digit, such as 7, often has several separate representations in a large character set. The reason for that is typically that a large character set has several conventional character sets as subsets and that the characters from the smaller sets are replicated for ease of conversion.

For every character in the basic source character set (§6.1.2), it is guaranteed that `widen(narrow(ch_lit,0)) == ch_lit`

For example:

`widen(narrow('x',0)) == 'x'`

The `narrow()` and `widen()` functions respect character classifications wherever possible. For example, if `is(alpha,c)`, then `is(alpha,narrow(c,'a'))` and `is(alpha,widen(c))` wherever `alpha` is a valid mask for the `locale` used.

A major reason for using a `ctype` facet in general and for using `narrow()` and `widen()` functions in particular is to be able to write code that does I/O and string manipulation for any character set, that is, to make such code generic with respect to character sets. This implies that `iostream` implementations depend critically on these facilities. By relying on `<iostream>` and `<string>`, a user can avoid most direct uses of the `ctype` facet.

A `_byname` version (§39.4, §39.4.1) of `ctype` is provided:

```cpp
template<class C>
class ctype_byname : public ctype<C> {
// ...
};
```

### 39.4.6 Character Code Conversion
Sometimes, the representation of characters stored in a file differs from the desired representation of those same characters in main memory. For example, Japanese characters are often stored in files in which indicators (“shifts”) indicate to which of the four common character sets (kanji, katakana, hiragana, and romaji) a given sequence of characters belongs. This is a bit unwieldy because the meaning of each byte depends on its “shift state,” but it can save memory because only a kanji requires more than 1 byte for its representation. In main memory, these characters are easier to manipulate when represented in a multibyte character set where every character has the same size. Such characters (for example, Unicode characters) are typically placed in wide characters (`wchar_t`; §6.2.3). Consequently, the `codecvt` facet provides a mechanism for converting characters from one representation to another as they are read or written. For example:

- disk representation: JIS
- I/O conversions controlled by `codecvt`
- main memory representation: Unicode

This code conversion mechanism is general enough to provide arbitrary conversions of character representations. It allows us to write a program to use a suitable internal character representation (stored in `char`, `wchar_t`, or whatever) and to then accept a variety of input character stream representations by adjusting the locale used by `iostreams`. The alternative would be to modify the program itself or to convert input and output files from/to a variety of formats.

The `codecvt` facet provides conversion between different character sets when a character is moved between a stream buffer and external storage:

```cpp
class codecvt_base {
public:
enum result {
// result indicators
ok, partial, error, nocnv
};
};

template<class In, class Ex, class SS>
class codecvt : public locale::facet, public codecvt_base {
public:
using intern_type = In;
using extern_type = Ex;
using state_type = SS;
// ...
};
```

`codecvt<In,Ex,SS>` facet (§iso.22.5)

```cpp
using CI = const In; 
using CE = const Ex; 
result in(SS& st, CE* b, CE* e, CE*& next, In* b2, In* e2, In*& next2) const; 
result out(SS& st, CI* b, CI* e, CI*& next, Ex* b2, Ex* e2, Ex*& next2) const; 
result unshift(SS& st, Ex* b, Ex* e, Ex*& next) const; 
int encoding() const noexcept; 
bool always_noconv() const noexcept; 
int length(SS& st, CE* b, CE* e, size_t max) const; 
int max_length() const noexcept;
```

A `codecvt` facet is used by `basic_filebuf` (§38.2.1) to read or write characters. A `basic_filebuf` obtains this facet from the stream's locale (§38.1).

The `State` template argument is the type used to hold the shift state of the stream being converted. `State` can also be used to identify different conversions by specifying a specialization. The latter is useful because characters of a variety of character encodings (character sets) can be stored in objects of the same type. For example:

```cpp
class JISstate { /* ... */ };

p = new codecvt<wchar_t,char,mbstate_t>; // standard char to wide char
q = new codecvt<wchar_t,char,JISstate>;   // JIS to wide char
```

Without the different `State` arguments, there would be no way for the facet to know which encoding to assume for the stream of `chars`. The `mbstate_t` type from `<cwchar>` or `<wchar.h>` identifies the system's standard conversion between `char` and `wchar_t`.

A new `codecvt` can also be created as a derived class and identified by name. For example:

```cpp
class JIScvt : public codecvt<wchar_t,char,mbstate_t> {
// ...
};
```

A call `in(st,b,e,next,b2,e2,next2)` reads each character in the range [b:e) and tries to convert it. If a character is converted, `in()` writes its converted form to the corresponding position in the [b2:e2) range; if not, `in()` stops at that point. Upon return, `in()` stores the position one beyond the last character read in `next` (the next character to be read) and the position one beyond the last character written in `next2` (the next character to be written). The result value returned by `in()` indicates how much work was done:

| Result | Description |
| :--- | :--- |
| `ok` | All characters in [b:e) range were converted |
| `partial` | Not all characters in [b:e) were converted |
| `error` | A character couldn’t be converted |
| `noconv` | No conversion was needed |

Note that a partial conversion is not necessarily an error. Possibly more characters have to be read before a multibyte character is complete and can be written, or maybe the output buffer has to be emptied to make room for more characters.

The `state_type` argument `st` indicates the state of the input character sequence at the start of the call of `in()`. This is significant when the external character representation uses shift states. Note that `st` is a (non-const) reference argument: at the end of the call, `st` holds the shift state of the input sequence. This allows a programmer to deal with partial conversions and to convert a long sequence using several calls to `in()`.

A call `out(st,b,e,next,b2,e2,next2)` converts [b:e) from the internal to the external representation in the same way `in()` converts from the external to the internal representation.

A character stream must start and end in a “neutral” (unshifted) state. Typically, that state is `state_type{}`.

A call `unshift(ss,b,e,next)` looks at `st` and places characters in [b:e) as needed to bring a sequence of characters back to that unshifted state. The result of `unshift()` and the use of `next` are done just like `out()`.

A call `length(st,b,e,max)` returns the number of characters that `in()` could convert from [b:e).

Return values from `encoding()` mean:

- `-1`: The encoding of the external character set uses state (for example, uses shift and unshift character sequences).
- `0`: The encoding uses varying number of bytes to represent individual characters (for example, a character representation might use a bit in a byte to indicate whether 1 or 2 bytes are used to represent that character).
- `n`: Every character of the external character representation is `n` bytes.

A call `always_noconv()` returns `true` if no conversion is required between the internal and the external character sets and `false` otherwise. Clearly, `always_noconv()==true` opens the possibility for the implementation to provide the maximally efficient implementation that simply doesn’t invoke the conversion functions.

A call `cvt.max_length()` returns the maximum value that `cvt.length(ss,p,q,n)` can return for a valid set of arguments.

The simplest code conversion that I can think of is one that converts input to uppercase. Thus, this is about as simple as a `codecvt` can be and still perform a service:
