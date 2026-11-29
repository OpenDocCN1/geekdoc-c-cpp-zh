The most common character classifications have names:

| Character Classes |
|---|
| alnum | Any alphanumeric character |
| alpha | Any alphabetic character |
| blank | Any whitespace character that is not a line separator |
| cntrl | Any control character |
| d | Any decimal digit |
| digit | Any decimal digit |
| graph | Any graphical character |
| lower | Any lowercase character |
| print | Any printable character |
| punct | Any punctuation character |
| s | Any whitespace character |
| space | Any whitespace character |
| upper | Any uppercase character |
| w | Any word character (alphanumeric characters plus the underscore) |
| xdigit | Any hexadecimal digit character |

Several character classes are supported by shorthand notation:

| Character Class Abbreviations |
|---|
| \\d | A decimal digit | [[[:digit:]]] |
| \\s | A space (space, tab, etc.) | [[[:space:]]] |
| \\w | A letter (a-z) or digit (0-9) or underscore (_) | [[[:alnum:]]] |
| \\D | Not \\d | [[[:digit:]]] |
| \\S | Not \\s | [[[:space:]]] |
| \\W | Not \\w | [[[:alnum:]]] |

In addition, languages supporting regular expressions often provide:

| Nonstandard (but Common) Character Class Abbreviations |
|---|
| \\l | A lowercase character | [[[:lower:]]] |
| \\u | An uppercase character | [[[:upper:]]] |
| \\L | Not \\l | [[[:lower:]]] |
| \\U | Not \\u | [[[:upper:]]] |

For portability, use character class names rather than these abbreviations.

As an example, consider writing a pattern that describes C++ identifiers: an underscore or a letter followed by a possibly empty sequence of letters, digits, or underscores. To illustrate the subtleties involved, I include a few false attempts:

```
[:alpha:][:alnum:]*    // wrong: characters from the set "alpha" followed by ...
[[:alpha:]][:alnum:]+   // wrong: doesn't accept underscore (_ is not alpha)
[[:alpha:]][_[:alnum:]]* // wrong: underscore is not part of alnum either
```