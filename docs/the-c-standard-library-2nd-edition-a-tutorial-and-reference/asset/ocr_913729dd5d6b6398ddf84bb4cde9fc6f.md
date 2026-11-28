| Manipulator | Effect |
|---|---|
| `put_time(valPr, fmt)` | Writes the date/time value `valPr` of type struct `tm*` according to the format `fmt`; calls for the facet:
`put(strmbeg, strmEnd, strm, strm.fill(), val, fmtBeg, fmtEnd)` |
| `get_time(valPr, fmt)` | Reads a time/date value into the struct `tm* valPr` according to the format `fmt`; calls for the facet:
`get(strmbeg, strmEnd, strm, err, val, fmtBeg, fmtEnd)` |

Table 16.21. Manipulators for Time/Date Formatting

# 16.4.4 Character Classification and Conversion

The C++ standard library defines two facets to deal with characters: `ctype<>` and `codecvt<>`. Both belong to the category `locale::ctype`. The `ctype<>` facet is used mainly for character classification, such as testing whether a character is a letter. This facet also provides methods for conversion between lowercase and uppercase letters and for conversion between `char` and the character type for which the facet is instantiated. The `codecvt<>` facet is used to convert characters between different encodings and is used mainly by `basic_filebuf` to convert between external and internal representations.

# Character Classification

The `ctype<>` facet is a class template parametrized by a character type. Three kinds of functions are provided by the class `ctype<charT>`:

+   1. Functions to convert between char and charT
+   2. Functions for character classification
+   3. Functions for conversion between uppercase and lowercase letters

Table 16.22 lists the members defined for the facet `ctype`.

The function `is(beg, end, vec)` is used to store a set of masks in an array. For each of the characters in the range between `beg` and `end`, a mask with the attributes corresponding to the character is stored in the array pointed to by `vec`. This is useful in order to avoid virtual function calls for the classification of characters if many characters are to be classified.

`toupper()` and `tolower()` can be used to set a string uppercase or lowercase. For example:

```
std::locale loc;
std::string s;

for (char& c : s) {
    c = std::use_facet<std::ctype<char>>(loc).toupper(c);
}
```

The function `widen()` can be used to convert a character of type `char` from the native character set to the corresponding character in the character set used by a locale. Thus, it makes sense to widen a character even if the result is also of type `char`. For the opposite direction, the function `narrow()` can be used to convert a character from the character set used by the locale to a corresponding `char`