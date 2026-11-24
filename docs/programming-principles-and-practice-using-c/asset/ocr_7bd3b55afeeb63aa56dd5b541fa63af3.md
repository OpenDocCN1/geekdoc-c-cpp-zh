To explicitly set the general output format for floating-point numbers use

```
b.setf(ios_base::fmtflags(0, ios_base::floatfield)
```

See Chapter 11.

# B.8 String manipulation

The standard library offers character classification operations in <cctype>, strings with associated operations in <string>, regular expression matching in <regex> (C++0x), and support for C-style strings in <cstring>.

# B.8.1 Character classification

The characters from the basic execution character set can be classified like this:

| Character classification |
| --- |
| isspace(c) | Is c whitespace ( ' ', '\t', '\n', etc.)? |
| isalpha(c) | Is c a letter ("a".."z", "A".."Z")? (Note: not "_" .) |
| isdigit(c) | Is c a decimal digit ("0".."9")? |
| isxdigit(c) | Is c a hexadecimal digit (decimal digit or 'a'..'f' or 'A'..'F')? |
| isupper(c) | Is c an uppercase letter? |
| islower(c) | Is c a lowercase letter? |
| isalnum(c) | Is c a letter or a decimal digit? |
| iscntrl(c) | Is c a control character (ASCII 0..31 and 127)? |
| ispunct(c) | Is c not a letter, digit, whitespace, or invisible control character? |
| isprint(c) | Is c printable (ASCII ' '..'~')? |
| isgraph(c) | Is c isalpha()|isdigit()|ispunct()? (Note: not space.) |

In addition, the standard library provides two useful functions for getting rid of case differences.

| Upper and lower case |
| --- |
| toupper(c) | c or c's uppercase equivalent |
| tolower(c) | c or c's lowercase equivalent |

Extended character sets, such as Unicode, are supported but are beyond the scope of this book.