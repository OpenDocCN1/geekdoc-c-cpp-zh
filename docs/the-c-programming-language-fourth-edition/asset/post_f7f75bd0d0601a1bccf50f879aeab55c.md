
## regex

- Match Results; Formatting
- Regular Expression Functions
  - `regex_match()`; `regex_search()`; `regex_replace()`
- Regular Expression Iterators
  - `regex_iterator`; `regex_token_iterator`
- `regex_traits`
- Advice

## 37.1 Regular Expressions

In `<regex>`, the standard library provides regular expressions:

- `regex_match()`: Match a regular expression against a string (of known size).
- `regex_search()`: Search for a string that matches a regular expression in an (arbitrarily long) stream of data.
- `regex_replace()`: Search for strings that match a regular expression in an (arbitrarily long) stream of data and replace them.
- `regex_iterator`: iterate over matches and submatches.
- `regex_token_iterator`: iterate over non-matches.

The result of a `regex_search()` is a collection of matches, typically represented as an `smatch`:

```cpp
void use()
{
    ifstream in("file.txt"); // input file
    if (!in) cerr << "no file\n";
    regex pat {R"(\w{2}\s*\d{5}(-\d{4})?)"}; // U.S. postal code pattern
    int lineno = 0;
    for (string line; getline(in,line);) {
        ++lineno;
        smatch matches; // matched strings go here
        if (regex_search(line, matches, pat)) {
            cout << lineno << ": " << matches[0] << '\n'; // the complete match
            if (1<matches.size() && matches[1].matched)
                cout << "\t: " << matches[1] << '\n'; // submatch
        }
    }
}
```

This function reads a file looking for U.S. postal codes, such as TX77845 and DC 20500-0001. An `smatch` type is a container of regex results. Here, `matches[0]` is the whole pattern and `matches[1]` is the optional four-digit subpattern. I used a raw string (§7.3.2.1) which is particularly suitable for regular expressions because they tend to contain a lot of backslashes. Had I used a conventional string, the pattern definition would have been:

```cpp
regex pat {"\\w{2}\\s*\\d{5}(-\\d{4})?"}; // U.S. postal code pattern
```

The regular expression syntax and semantics are designed so that regular expressions can be compiled into state machines for efficient execution [Cox,2007]. The `regex` type performs this compilation at run time.

### 37.1.1 Regular Expression Notation

The `regex` library can recognize several variants of the notation for regular expressions (§37.2).

Here, I first present the default notation used, a variant of the ECMA standard used for ECMAScript (more commonly known as JavaScript).

The syntax of regular expressions is based on characters with special meaning (Regular Expression Special Characters):

| Special character | Meaning |
|---|---|
| `.` | Any single character (a “wildcard”) |
| `\` | Next character has a special meaning |
| `[` | Begin character class |
| `*` | Zero or more |
| `]` | End character class |
| `+` | One or more |
| `{` | Begin count |
| `?` | Optional (zero or one) |
| `}` | End count |
| \| | Alternative (or) |
| `(` | Begin grouping |
| `^` | Start of line; negation |
| `)` | End grouping |
| `$` | End of line |

For example, we can specify a line starting with zero or more As followed by one or more Bs followed by an optional C like this:

```
^A*+B+C?$
```

Examples that match:

```
AAAAAAAAAAAAABBBBBBBBBC
```

```
BC
```

```
B
```

Examples that do not match:

```
AAAAA // no B
```

```
AAAABC // initial space
```

```
AABBCC // too many Cs
```

A part of a pattern is considered a subpattern (which can be extracted separately from an `smatch`) if it is enclosed in parentheses.

A pattern can be optional or repeated (the default is exactly once) by adding a suffix (Repetition):

| Repetition | Meaning |
|---|---|
| `{ n }` | Exactly n times |
| `{ n, }` | n or more times |
| `{n,m}` | At least n and at most m times |
| `*` | Zero or more, that is, `{0,}` |
| `+` | One or more, that is, `{1,}` |
| `?` | Optional (zero or one), that is `{0,1}` |

For example:

```
A{3}B{2,4}C*
```

Examples that match:

```
AAABBC
```

```
AAABBB
```

Examples that do not match:

```
AABBC // too few As
```

```
AAABC // too few Bs
```

```
AAABBBBBBCCC // too many Bs
```

A suffix `?` after any of the repetition notations makes the pattern matcher “lazy” or “non-greedy.”

That is, when looking for a pattern, it will look for the shortest match rather than the longest. By default, the pattern matcher always looks for the longest match (similar to C++’s Max Munch rule; §10.3). Consider:

```
ababab
```

The pattern `(ab)*` matches all of `ababab`. However, `(ab)*?` matches only the first `ab`.

The most common character classifications have names (Character Classes):

| Name | Meaning |
|---|---|
| `alnum` | Any alphanumeric character |
| `alpha` | Any alphabetic character |
| `blank` | Any whitespace character that is not a line separator |
| `cntrl` | Any control character |
| `d` | Any decimal digit |
| `digit` | Any decimal digit |
| `graph` | Any graphical character |
| `lower` | Any lowercase character |
| `print` | Any printable character |
| `punct` | Any punctuation character |
| `s` | Any whitespace character |
| `space` | Any whitespace character |
| `upper` | Any uppercase character |
| `w` | Any word character (alphanumeric characters plus the underscore) |
| `xdigit` | Any hexadecimal digit character |

Several character classes are supported by shorthand notation (Character Class Abbreviations):

| Abbreviation | Meaning | Equivalent |
|---|---|---|
| `\d` | A decimal digit | `[[:digit:]]` |
| `\s` | A space (space, tab, etc.) | `[[:space:]]` |
| `\w` | A letter (a-z) or digit (0-9) or underscore (_) | `[_[:alnum:]]` |
| `\D` | Not `\d` | `[^[:digit:]]` |
| `\S` | Not `\s` | `[^[:space:]]` |
| `\W` | Not `\w` | `[^_[:alnum:]]` |

In addition, languages supporting regular expressions often provide nonstandard (but common) character class abbreviations:

| Abbreviation | Meaning | Equivalent |
|---|---|---|
| `\l` | A lowercase character | `[[:lower:]]` |
| `\u` | An uppercase character | `[[:upper:]]` |
| `\L` | Not `\l` | `[^[:lower:]]` |
| `\U` | Not `\u` | `[^[:upper:]]` |

For full portability, use the character class names rather than these abbreviations.

As an example, consider writing a pattern that describes C++ identifiers: an underscore or a letter followed by a possibly empty sequence of letters, digits, or underscores. To illustrate the subtleties involved, I include a few false attempts:

```
[[:alpha:]][:alnum:]*
// wrong: characters from the set ":alph:" followed by ...
[[[:alpha:]][[:alnum:]]]*
// wrong: doesn't accept underscore ('_' is not alpha)
(([[:alpha:]][_])[[:alnum:]])*
// wrong: underscore is not part of alnum either
```

```
(([[:alpha:]][_])([[:alnum:]]|_))*
// OK, but clumsy
[[:alpha:]][[:alnum:]_]*
// OK: include the underscore in the character classes
[_[:alpha:]][_[:alnum:]]*
// also OK
[_[:alpha:]]\w*
// \w is equivalent to [_[:alnum:]]
```

Finally, here is a function that uses the simplest version of `regex_match()` (§37.3.1) to test whether a string is an identifier:

```cpp
bool is_identifier(const string& s)
{
    regex pat {"[_[:alpha:]]\\w*"};
    return regex_match(s,pat);
}
```

Note the doubling of the backslash to include a backslash in an ordinary string literal. As usual, backslashes can also denote special characters (Special Characters, §iso.2.14.3, §6.2.3.2):

| Special character | Meaning |
|---|---|
| `\n` | Newline |
| `\t` | Tab |
| `\\` | One backslash |
| `\xhh` | Unicode characters expressed using two hexadecimal digits |
| `\uhhhh` | Unicode characters expressed using four hexadecimal digits |

To add to the opportunities for confusion, two further logically different uses of the backslash are provided (Special Characters, §iso.28.5.2, §37.2.2):

| Special character | Meaning |
|---|---|
| `\b` | The first or last character of a word (a “boundary character”) |
| `\B` | Not a `\b` |
| `\i` | The ith sub_match in this pattern |

Using raw string literals alleviates many problems with special characters. For example:

```cpp
bool is_identifier(const string& s)
{
    regex pat {R"([_[:alpha:]]\w*)"};
    return regex_match(s,pat);
}
```

Here are some examples of patterns:

```
Ax*                 // A, Ax, Axxxx
Ax+                 // Ax, Axxx
                    // Not A
\d-?\d              // 1-2, 12
                    // Not 1--2
\w{2}-\d{4,5}       // Ab-1234, XX-54321, 22-5432
                    // Digits are in \w
```
