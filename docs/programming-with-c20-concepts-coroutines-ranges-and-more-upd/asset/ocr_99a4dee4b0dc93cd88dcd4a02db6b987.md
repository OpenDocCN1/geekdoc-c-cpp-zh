# Table 5.1: Supported std::format specifiers

| Type | Prefix | Meaning | Optional |
| :--- | :--- | :--- | :--- |
| b | %b | Binary representation | |
| B | %B | Binary representation | |
| c | | Single character | ✓ |
| d | | Integer or char | ✓ |
| o | % | Octal representation | |
| x | %x | Hexadecimal representation | |
| X | %X | Same as x, but with upper case letters | |
| s | | Copy string to output, or true/false for a bool | ✓ |
| a | %x | Print float as hexadecimal representation | |
| A | %X | Same as a, but with upper case letters | |
| e | | Print float in scientific format with precision of 6 as default | |
| E | | Same as e, just the exponent is indicated with E | |
| f | | Fixed formatting of a float with precision of 6 | |
| F | | Same as f, just the exponent is indicated with E | |
| g | | Standard formatting of a float with precision of 6 | ✓ |
| G | | Same as g, just the exponent is indicated with E | |
| p | %x | Pointer address as hexadecimal representation | ✓ |

# 5.2.2 Escaping

With a format string, we look at a situation where we want the format string to contain a character that is the marker of a format specifier. For example, with printf, we have to escape % by doubling it. This is, of course, an advantage of a system with no format string like iostream. As std::format uses curly braces to mark a format specifier, we need to escape them as soon as we like to have such a character in the format string. The way this is done is similar to printf. The start and end markers are just duplicated.