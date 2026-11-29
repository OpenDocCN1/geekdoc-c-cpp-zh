```
};
```

Bi must be a bidirectional iterator (§33.1.2).

# 1060 Regular Expressions

# Chapter 37

As for basic_string and basic_ostream, a few standard aliases are provided for the most common match_results:

```
using cmatch = match_results<const char*>; // C-style string using
wcmatch = match_results<const wchar_t*>; // wide C-style string using
smatch = match_results<string>::const_iterator>;
```

```
// string
```

```
using wsmatch = match_results<wstring>::const_iterator>;
```

```
// wstring
```

A match_results provides access to its match string, its sub_matches, and the characters before and after the match:

```
m[0]
m.prefix()
m[1]
...
m[m.size()]
m.suffix()
```

A match_results provides a conventional set of operations:

regex<C,Tr> Matches and Submatches (§iso.28.9, §iso.28.10)