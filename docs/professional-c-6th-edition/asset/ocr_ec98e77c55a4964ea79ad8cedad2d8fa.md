All of these string literals can be combined with the raw string literal prefix, R, discussed in Chapter 2, “Working with Strings and String Views.” Here are some examples:

```
const char8_t* s1 { u8"Raw UTF-8 string literal" };
const wchar_t* s2 { LR("Raw wide string literal") };
const char16_t* s3 { uR("Raw UTF-16 string literal") };
const char32_t* s4 { UR("Raw UTF-32 string literal") };
```

You can insert specific Unicode code points in non-raw string literals using several different escape sequences. The following table gives an overview of your options. The last column shows the encoding of the superscript two, ², character.

| ESCAPE SEQUENCE | DESCRIPTION | EXAMPLE: ² |
|---|---|---|
| \nnn | 1 to 3 octal digits | \262 |
| \o{n...} | Arbitrary number of octal digits | \o{262} |
| \xn... | Arbitrary number of hexadecimal digits | \xB2 or \x00B2 |
| \x{n...} | Arbitrary number of hexadecimal digits | \x{B2} or \x{00B2} |
| \unnnn | 4 hexadecimal digits | \u00B2 |
| \u{n...} | Arbitrary number of hexadecimal digits | \u{B2} or \u{00B2} |
| \Unnnnnnnn | 8 hexadecimal digits | \U000000B2 |
| \N{name} | Universal character name | \N{SUPERSCRIPT TWO} |

The \o{n...}, \x{n...}, and \u{n...} notations introduced with C++23 are useful to avoid problems when the next character in a string literal happens to be a valid octal or hexadecimal digit. For the \N{name} notation, the name must be the official Unicode name of the character, which you can look up in any Unicode character reference.

Here are some more examples representing the formula π r². The π character has code 3C0, and the superscript two character has code B2.

```
const char8_t* formula1 { u8"\u03C0 r\u00B2" };
const char8_t* formula2 { u8"\u03C0 r\u{00B2}" };
const char8_t* formula3 { u8"\N{GREEK SMALL LETTER PI} r\N{SUPERSCRIPT TWO}" };
```

Besides string literals, character literals also have a prefix to turn them into specific types. The prefixes u8, u, U, and L are supported, for example: u'a', U'a', L'a', and u8'a'.

In addition to the std::string class, there is also support for wstring, u8string, u16string, and u32string. They are defined as follows:

+   > using string = basic_string<char>;
+   > using wstring = basic_string<wchar_t>;
+   > using u8string = basic_string<char8_t>;