| Function | Effect |
| :--- | :--- |
| `isalnum(c, loc)` | Returns whether `c` is a letter or a digit (equivalent to `isalpha() || isdigit()`) |
| `isalpha(c, loc)` | Returns whether `c` is a letter |
| `isblank(c, loc)` | Returns whether `c` is a space or tabular (since C++11) |
| `iscntrl(c, loc)` | Returns whether `c` is a control character |
| `isdigit(c, loc)` | Returns whether `c` is a digit |
| `isgraph(c, loc)` | Returns whether `c` is a printable, nonspace character (equivalent to `isalnum() || ispunct()`) |
| `islower(c, loc)` | Returns whether `c` is a lowercase letter |
| `isprint(c, loc)` | Returns whether `c` is a printable character (including whitespaces) |
| `ispunct(c, loc)` | Returns whether `c` is a punctuation character (that is, it is printable but is not a space, digit, or letter) |
| `isspace(c, loc)` | Returns whether `c` is a space character |
| `isupper(c, loc)` | Returns whether `c` is an uppercase letter |
| `isxdigit(c, loc)` | Returns whether `c` is a hexadecimal digit |
| `tolower(c, loc)` | Converts `c` from an uppercase letter into a lowercase letter |
| `toupper(c, loc)` | Converts `c` from a lowercase letter into an uppercase letter |

# Table 16.25. Global Convenience Functions for Character Classification

first argument. The values for the bitmask are defined in the class ctype_base. See Section 13.2.14, page 688, and Section 15.13.3, page 833, for examples of the use of these convenience functions.

The global convenience functions for character classification correspond to C functions that have the same name but only the first argument. They are defined in <ctype> and <ctype.h> and always use the current global C locale.7 Their use is even more convenient:
if (std::isdigit(c)) {
... }


However, by using them, you can't use different locales in the same program. Also, you can't use a user-defined ctype facet using the C function. See Section 13.2.14, page 684, for an example that demonstrates how to use these C functions to convert all characters of a string to uppercase letters.

It is important to note that the C++ convenience functions should not be used in code sections where performance is crucial. It is much faster to obtain the corresponding facet from the locale and to use the functions on this object directly. If many characters are to be classified according to the same locale, this can be improved even more, at least for non-char characters. The function is(beg, end, vec) can be used to determine the masks for typical characters: This function determines for each character in the range [beg,end) a mask that describes the properties of the character.

7 This locale is identical to the global C++ locale only if the last call to locale::global() was with a named locale and if there was no call to setlocale() since then. Otherwise, the locale used by the C functions is different from the global C++ locale.