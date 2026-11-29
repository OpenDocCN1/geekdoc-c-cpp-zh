Strings and streams use another concept for internationalization: *character traits*. They define fundamental properties and operations that differ for different character sets, such as the value of "end-of-file" as well as functions to compare, assign, and copy strings.

# Recent Changes with C++11

C++98 specified most features of the localization library. Here is a list of the most important features added with C++11:

+   * For locales and facets, you can pass a `std::string` now, not only a `const char*` (see Section 16.2.1, page 863).
+   * A few new manipulators were introduced: `get_money()`, `put_money()`, `get_time()`, and `put_time()` (see Section 16.4.3, page 890, and Section 16.4.2, page 882).
+   * The `time_get<>` facet now provides a member function `get()` for a complete formatting string (see Section 16.4.3, page 887).
+   * The facets for numeric I/O now also support `long long` and `unsigned long long`.
+   * The new character class mask value `blank` and the corresponding convenience function `isblank()` were introduced (see Section 16.4.4, page 894, and Section 16.4.4, page 895).
+   * Character traits are now also provided for types `char16_t` and `char32_t` (see Section 16.1.4, page 853).
+   * The new classes `wstring_convert` and `wbuffer_convert` support additional conversions between different character sets (see Section 16.4.4, page 901, and Section 16.4.4, page 903).

# 16.1 Character Encodings and Character Sets

At the beginning of the age of computer science the character set of computers was limited to the characters of the English alphabet. Today in the area of globalization, there are character set standards of up to 32 bytes, with more than 1 million different character values.² As a consequence, there are different standards and approaches to deal with characters in different countries and cultures.

# 16.1.1 Multibyte and Wide-Character Text

Two different approaches are common to address character sets that have more than 256 characters: multibyte representation and wide-character representation:

+   1. With *multibyte representation*, the number of bytes used for a character is variable. A 1-byte character, such as an ISO-Latin-1 character, can be followed by a 3-byte character, such as a Japanese ideogram.
+   2. With *wide-character representation*, the number of bytes used to represent a character is always the same, independent of the character being represented. Typical representations use 2 or 4

² Current 32-bit character sets use the values up to 0x10FFFF, which are 1,114,111 values.