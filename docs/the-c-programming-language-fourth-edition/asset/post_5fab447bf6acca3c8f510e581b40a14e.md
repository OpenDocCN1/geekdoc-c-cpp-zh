
## regex_token_iterator ($iso.28.12.2)

```
regex_token_iterator p {};
```

p is the end-of-sequence

```
regex_token_iterator p {b,e,pat,x,flags};
```

x lists the indices of the sub_matches to be included in the iteration or 0, meaning

> "the whole match," or -1, meaning "represent each character sequence not matched as a sub_match";

x can be an int, an initializer_list<int>, a const vector<int>&, or a const int (&sub_match)[N]

```
regex_token_iterator p {b,e,pat,x};
```

p is initialized with

```
{b,e,pat,x,regex_constants::match_default}
```

```
regex_token_iterator p {b,e,pat};
```

p is initialized with

```
{b,e,pat,0,regex_constants::match_default}
```

```
regex_token_iterator p {q};
```

Copy constructor (no move constructor)

```
p.~regex_token_iterator()
```

Destructor: release all resources

```
p=q
```

### Copy assignment (no move assignment)

```
p==q
```

Does p point to the same sub_match as q?

```
p!=q !(p==q)
```

```
c=*p
```

c is the current sub_match

```
x=p->m x=(*p).m
```

```
++p
```

Make p point to the next occurrence of p's pattern

```
q=p++ q=p, then ++p
```

The x argument lists the sub_matches to be included in the iteration. For example (iterating over matches 1 and 3):

```
void test1()
{
    string input {"aa::bb cc::dd ee::ff"};
    regex pat {R"((\w+)([[:punct:]]+)(\w+)\s*)"};
    sregex_token_iterator end {};
    for (sregex_token_iterator p{input.begin(),input.end(),pat,{1,3}};
         p!=end; ++p)
        cout << *p << "\n";
}
```

This gives the output:

aa
bb
cc
dd
ee
ff

The -1 option basically inverts the strategy for reporting matches by representing each character sequence that does *not* match as a **sub_match**. This is often referred to as *token splitting* (that is, splitting a character stream into tokens) because when your pattern matches the token separators, option -1 leaves you with the tokens. For example:

```
void test2()
{
    string s {"1,2 , 3 ,4,5, 6 7"}; // input
    regex pat {R"(\s*,\s*)"}; // use comma as token separator
    copy(sregex_token_iterator{s.begin(),s.end(),pat,-1},
         sregex_token_iterator{},
         ostream_iterator<string>{cout,"\n"});
}
```

The output is:

1
2
3
4
5
6 7

This could equivalently be written using an explicit loop:

```
void test3()
{
    sregex_token_iterator end{};
    for (sregex_token_iterator p {s.begin(),s.end(),pat,-1}; p!=end; ++p)
        cout << *p << '\n';
}
```

## 37.5 regex_traits

A regex_traits<T> represents the correspondence between a character type, a string type, and a locale as needed for a regex implementer:

```
template<class C>
struct regex_traits {
public:
    using char_type = C;
    using string_type = basic_string<char_type>;
    using locale_type = locale;
    using char_class_type = /* implementation-defined bitmask type */;
    // ...
};
```

The standard library provides specializations regex_traits<char> and regex_traits<wchar_t>.

### regex_traits<C> Operations (§iso.28.7)

| Operation | Description |
|---|---|
| `regex_traits tr {};` | Make a default regex_traits<C> |
| `n=length(p)` | n is the number of characters in the C-style string p; |
| `n=char_traits<C>::length();` | static |
| `c2=tr.translate(c)` | c2=c, that is, a no-op |
| `c2=tr.translate_nocase(c)` | use_facet<ctype<C>>(getloc()).tolower(c); §39.4.5 |
| `s=tr.transform(b,e)` | s is a string that can be used to compare [b:e) to other strings; §39.4.1 |
| `s=tr.transform_primary(b,e)` | s is a string that can be used to compare [b:e) to other strings; ignore case; §39.4.1 |
| `s=tr.lookup_collatename(b,e)` | s is the string name of the collating element named [b:e) or the empty string |
| `m=tr.lookup_classname(b,e,ign)` | m is the string name of the classification mask for the character classification named [b:e); ignore case if ign==true |
| `m=tr.lookup_classname(b,e)` | m=tr.lookup_classname(b,e,false) |
| `tr.isctype(c,m)` | Is c classified as an m? m is a class_type |
| `i=tr.value(c,b)` | i is the integer value represented by c in base b; b must be 8, 10, or 16 |
| `loc2=tr.imbue(loc)` | Set tr's locale to loc; loc2 is tr's previous locale |
| `loc=tr.getloc()` | loc is tr's locale |

A transform is used to generate strings for fast comparisons in pattern-matching implementations.

A classification name is one of the character classifications listed in §37.1.1, such as alpha, s, and xdigit.

## 37.6 Advice

- [1] Use regex for most conventional uses of regular expressions; §37.1.
- [2] The regular expression notation can be adjusted to match various standards; §37.1.1, §37.2.
- [3] The default regular expression notation is that of ECMAScript; §37.1.1.
- [4] For portability, use the character class notation to avoid nonstandard abbreviations; §37.1.1.
- [5] Be restrained; regular expressions can easily become a write-only language; §37.1.1.
- [6] Prefer raw string literals for expressing all but the simplest patterns; §37.1.1.
- [7] Note that \1 allows you to express a subpattern in terms of a previous subpattern; §37.1.1.
- [8] Use ? to make patterns “lazy”; §37.1.1, §37.2.1.
- [9] **regex** can use ECMAScript, POSIX, awk, grep, and egrep notation; §37.2.
- [10] Keep a copy of the pattern string in case you need to output it; §37.2.
- [11] Use **regex_search()** for looking at streams of characters and **regex_match()** to look for fixed layouts; §37.3.2, §37.3.1.

This page intentionally left blank

## 38 I/O Streams

> What you see is all you get.
>
> – Brian W. Kernighan

- Introduction
- The I/O Stream Hierarchy
  - File Streams; String Streams
- Error Handling
- I/O Operations
  - Input Operations; Output Operations; Manipulators; Stream State; Formatting
- Stream Iterators
- Buffering
  - Output Streams and Buffers; Input Streams and Buffers; Buffer Iterators
- Advice

## 38.1 Introduction

The I/O stream library provides formatted and unformatted buffered I/O of text and numeric values.

The definitions for I/O stream facilities are found in <istream>, <ostream>, etc.; see §30.2.

An ostream converts typed objects to a stream of characters (bytes):

Typed values:

Byte sequences:

'c'

123

ostream

"Somewhere"

(123,45)

stream buffer

An istream converts a stream of characters (bytes) to typed objects:

Typed values:

Byte sequences:

'c'

123

istream

"Somewhere"

(123,45)

stream buffer

An iostream is a stream that can act as both an istream and an ostream. The buffers in the diagrams are stream buffers (streambufs; §38.6). You need them to define a mapping from an iostream to a new kind of device, file, or memory. The operations on istreams and ostreams are described in §38.4.1 and §38.4.2.

Knowledge of the techniques used to implement the stream library is not needed to use the library. So I present only the general ideas needed to understand and use iostreams. If you need to implement the standard streams, provide a new kind of stream, or provide a new locale, you need a copy of the standard, a good systems manual, and examples of working code in addition to what is presented here.

The key components of the stream I/O system can be represented graphically like this:

ios_base:

**basic_streambuf<>:**

- locale independent format state
- buffering

**basic_ios<>:**

- real destination/source
- locale dependent format state
- stream state
- character buffer

**basic_iostream<>:**

**locale:**

- formatting (<<, >>, etc.)
- format information
- setup/cleanup

The solid arrows represent “derived from.” The dotted arrows represent “pointer to.” The classes marked with <> are templates parameterized by a character type and containing a locale.

The I/O stream operations:

- Are type-safe and type sensitive
- Are extensible (when someone designs a new type, matching I/O stream operators can be added without modifying existing code)
- Are locale sensitive (Chapter 39)
- Are efficient (though their potential is not always fully realized)
- Are interoperable with C-style stdio (§43.3)
- Include formatted, unformatted, and character-level operations

The basic_iostream is defined based on basic_istream (§38.6.2) and basic_ostream (§38.6.1):

```
template<typename C, typename Tr = char_traits<C>>
class basic_iostream :
```
