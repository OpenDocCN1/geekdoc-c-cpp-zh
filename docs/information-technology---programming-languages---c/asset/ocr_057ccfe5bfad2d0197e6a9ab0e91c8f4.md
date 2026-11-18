2 The universal-character-name construct provides a way to name other characters.

```
hex-quad:
hexadecimal-digit hexadecimal-digit hexadecimal-digit hexadecimal-digit
universal-character-name:
\u hex-quad
\U hex-quad hex-quad
```

The character designated by the universal-character-name \UNNNNNNN is that character whose character short name in ISO/IEC 10646 is NNNNNNNN; the character designated by the universal-character-name \uNNNN is that character whose character short name in ISO/IEC 10646 is 000NNNNN. If the hexadecimal value for a universal-character-name corresponds to a surrogate code point (in the range 0xD800-0xDFFF, inclusive), the program is ill-formed. Additionally, if the hexadecimal value for a universal-character-name outside the c-char-sequence, s-char-sequence, or r-char-sequence of a character or string literal corresponds to a control character (in either of the ranges 0x00-0x1F or 0x7F-0x9F, both inclusive) or to a character in the basic source character set, the program is ill-formed.15)

3 The basic execution character set and the basic execution wide-character set shall each contain all the members of the basic source character set, plus control characters representing alert, backspace, and carriage return, plus a null character (respectively, null wide character), whose representation has all zero bits. For each basic execution character set, the values of the members shall be non-negative and distinct from one another. In both the source and execution basic character sets, the value of each character after 0 in the above list of decimal digits shall be one greater than the value of the previous. The execution character set and the execution wide-character set are implementation-defined supersets of the basic execution character set and the basic execution wide-character set, respectively. The values of the members of the execution character sets and the sets of additional members are locale-specific.

# 2.4 Trigraph sequences

1 Before any other processing takes place, each occurrence of one of the following sequences of three characters (“trigraph sequences”) is replaced by the single character indicated in Table 1.

| Trigraph | Replacement | Trigraph | Replacement | Trigraph | Replacement |
|---|---|---|---|---|---|
| ??= | # | ??( | [ | ??< | { |
| ??/ | \\ | ??) | ] | ??> | } |
| ??' | ^ | ??! | | | ??- | ~ |

2 [Example:

```
??=define arraycheck(a,b) a??(b???) ????!! b??(a??))
```

becomes

```
#define arraycheck(a,b) a[b] || b[a]
```

— end example]

3 No other trigraph sequence exists. Each ? that does not begin one of the trigraphs listed above is not changed.

15) A sequence of characters resembling a universal-character-name in an r-char-sequence (2.14.5) does not form a universal-character-name.