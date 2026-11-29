```
char v3[] = "a\xad\127";
```

```
// 4 chars: 'a' "\xad" "\127" '\0'
```

```
char v4[] = "a\xad\0127";
```

```
// 5 chars: 'a' "\xad" "\012" '7' '\0'
```

Wide character literals are of the form L’ab’ and are of type wchar_t. The number of characters between the quotes and their meanings are implementation-defined.

A C++ program can manipulate character sets that are much richer than the 127-character ASCII set, such as Unicode. Literals of such larger character sets are presented as sequences of four or eight hexadecimal digits preceded by a U or a u. For example: ptg10564057

```
U'\UFADEBEEF'
```

```
u'\uDEAD'
```

```
u'\xDEAD'
```

The shorter notation u'\uXXXX' is equivalent to U'\U0000XXXX' for any hexadecimal digit X. A number of hexadecimal digits different from four or eight is a lexical error. The meaning of the hexadecimal number is defined by the ISO/IEC 10646 standard and such values are called universal character names. In the C++ standard, universal character names are described in §iso.2.2,

§iso.2.3, §iso.2.14.3, §iso.2.14.5, and §iso.E.

# 6.2.4 Integer Types

Like char, each integer type comes in three forms: “plain” int, signed int, and unsigned int. In addition, integers come in four sizes: short int, “plain” int, long int, and long long int. A long int can be referred to as plain long, and a long long int can be referred to as plain long long.