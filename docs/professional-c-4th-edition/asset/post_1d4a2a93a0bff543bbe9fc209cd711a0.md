
Before I can go into more detail on regular expressions, there is some important terminology you need to know. The following terms are used throughout the discussion.

- **Pattern:** The actual regular expression is a pattern represented by a string.
- **Match:** Determines whether there is a match between a given regular expression and all of the characters in a given sequence (first, last).
- **Search:** Determines whether there is some substring within a given sequence (first, last) that matches a given regular expression.
- **Replace:** Identifies substrings in a given sequence, and replaces them with a corresponding new substring computed from another pattern, called a _substitution pattern_.

If you look around on the Internet, you will find several different grammars for regular expressions. For this reason, C++ includes support for several of these grammars:

- **ECMA Script:** The grammar based on the ECMA Script standard. ECMAScript is a scripting language standardized by ECMA-262. The core of JavaScript, ActionScript, JScript, and so on, all use the ECMAScript language standard at their core.
- **basic:** The basic POSIX grammar.
- **extended:** The extended POSIX grammar.
- **awk:** The grammar used by the POSIX awk utility.
- **grep:** The grammar used by the POSIX grep utility.
- **egrep:** The grammar used by the POSIX grep utility with the -E parameter.

If you already know any of these regular expression grammars, you can use it straight away in C++ by telling the regular expression library to use that specific syntax (`syntax_option_type`). The default grammar in C++ is ECMA Script, whose syntax is explained in detail in the following section. It is also the most powerful grammar, so it’s recommended to use ECMAScript instead of one of the other most limited grammars. Explaining the other regular expression grammars falls outside the scope of this book.

> **NOTE** _If this is the first time you’re hearing about regular expressions, just use the default ECMAScript syntax._

## ECMAScript Syntax

A regular expression pattern is a sequence of characters representing what you want to match. Any character in the regular expression matches itself except for the following special characters:

```
^ $ \ . * + ? ( ) [ ] { } |
```

These special characters are explained throughout the following discussion. If you need to match one of these special characters, you need to escape it using the `\` character, as in this example:

```
\ [ or \ . or \ * or \\
```

### Anchors

The special characters `^` and `$` are called _anchors_. The `^` character matches the position immediately following a line termination character, and `$` matches the position of a line termination character. By default, `^` and `$` also match the beginning and ending of a string, respectively, but this behavior can be disabled.

For example, `^test$` matches only the string `test`, and not strings that contain `test` somewhere in the line, such as `1test`, `test2`, `test abc`, and so on.

### Wildcards

The _wildcard_ character `.` can be used to match any character except a newline character. For example, the regular expression `a.c` will match `abc`, and `a5c`, but will not match `ab5c`, `ac`, and so on.

### Alternation

The `|` character can be used to specify the “or” relationship. For example, `a|b` matches `a` or `b`.

### Grouping

Parentheses `( )` are used to mark _subexpressions_, also called _capture groups_. Capture groups can be used for several purposes:

- Capture groups can be used to identify individual subsequences of the original string; each marked subexpression (capture group) is returned in the result. For example, take the following regular expression: `(.)\ab(.)`. It has three marked subexpressions. Running a `regex_search()` with this regular expression on `1cd4` results in a match with four entries. The first entry is the entire match, `1cd4`, followed by three entries for the three marked subexpressions. These three entries are `1`, `c`, and `4`. The details on how to use the `regex_search()` algorithm are shown in a later section.
- Capture groups can be used during matching for a purpose called _back references_ (explained later).
- Capture groups can be used to identify components during _replace_ operations (explained later).

### Repetition

Parts of a regular expression can be repeated by using one of four _repeats_:

- * matches the preceding part _zero or more_ times. For example, `a*b` matches `b`, `ab`, `aab`, `aaab`, and so on.
- + matches the preceding part _one or more_ times. For example, `a+b` matches `ab`, `aab`, `aaab`, and so on, but not `b`.
- ? matches the preceding part _zero or one_ time. For example, `a?b` matches `b` and `ab`, but nothing else.
- `{...}` represents a _bounded repeat_. `a{n}` matches a repeated _exactly n_ times; `a{n,}` matches a repeated _n times or more_; and `a{n,m}` matches a repeated _between n and m_ times inclusive. For example, `a{3,4}` matches `aaa` and `aaaa` but not `a`, `aa`, `aaaaa`, and so on.

The repeats described in the previous list are called *greedy* because they find the longest match while still matching the remainder of the regular expression. To make them *non-greedy*, a `?` can be added behind the repeat, as in `*?`, `+?`, `??`, and `{...}?`. A non-greedy repetition repeats its pattern as few times as possible while still matching the remainder of the regular expression.

For example, the following table shows a greedy and a non-greedy regular expression, and the resulting submatches when running them on the input sequence `aaabbb`.

| REGULAR EXPRESSION | SUBMATCHES |
|---|---|
| Greedy: `(a+) (ab)* (b+)` | `"aaa" "" "bbb"` |
| Non-greedy: `(a+?) (ab)* (b+)` | `"aa" "ab" "bb"` |

### Precedence

Just as with mathematical formulas, it’s important to know the precedence of regular expression elements. Precedence is as follows:

- Elements like `a` are the basic building blocks of a regular expression.
- Quantifiers like `+`, `*`, `?`, and `{ ... }` bind tightly to the element on the left; for example, `b+`.
- Concatenation like `ab+c` bind after quantifiers.
- Alternation like `|` binds last.

For example, take the regular expression `ab+c|d`. This matches `abc`, `abbc`, `abbbc`, and so on, and also `d`. Parentheses can be used to change these precedence rules. For example, `ab+ (c|d)` matches `abc`, `abbc`, `abbbc`, ..., `abd`, `abdd`, `abddd`, and so on. However, by using parentheses you also mark it as a subexpression or capture group. It is possible to change the precedence rules without creating new capture groups by using `(?:...)`. For example, `ab+ (?:c|d)` matches the same as the preceding `ab+ (c|d)` but does not create an additional capture group.

### Character Set Matches

Instead of having to write `(a|b|c|...|z)`, which is clumsy and introduces a capture group, a special syntax for specifying sets of characters or ranges of characters is available. In addition, a “not” form of the match is also available. A *character set* is specified between square brackets, and allows you to write `[c1,...cn]`, which matches any of the characters `c1`, `c2`, ..., or `cn`. For example, `[abc]` matches any character `a`, `b`, or `c`. If the first character is `^`, it means “any but”:

- `ab[cde]` matches `abc`, `abd`, and `abe`.
- `ab[^cde]` matches `abf`, `abp`, and so on but not `abc`, `abd`, and `abe`.

If you need to match the `^`, `[`, or `]` characters themselves, you need to escape them; for example, `[\^[\]]` matches the characters `[`, `^`, or `]`.

If you want to specify all the letters, you could use a character set like `[abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ]`; however, this is clumsy and doing this several times is awkward, especially if you make a typo and omit one of the letters accidentally. There are two solutions to this.

One solution is to use the _range specification_ in square brackets; this allows you to write `[a-zA-Z]`, which recognizes all the letters in the range `a` to `z` and `A` to `Z`. If you need to match a hyphen, you need to escape it; for example, `[a-zA-Z-]+` matches any word including a hyphenated word.

Another solution is to use one of the character classes. These are used to denote specific types of characters and are represented as `[:name:]`. Which character classes are available depends on the locale, but the names listed in the following table are always recognized. The exact meaning of these character classes is also dependent on the locale. This table assumes the standard C locale.

| CHARACTER CLASS NAME | DESCRIPTION |
| :--- | :--- |
| digit | Digits |
| d | Same as `digit` |
| xdigit | Digits (`digit`) and the following letters used in hexadecimal numbers: 'a', 'b', 'c', 'd', 'e', 'f', 'A', 'B', 'C', 'D', 'E', 'F'. |
| alpha | Alphabetic characters. For the C locale, these are all lowercase and uppercase letters. |
| alnum | A combination of the `alpha` class and the `digit` class |
| w | Same as `alnum` |
| lower | Lowercase letters, if applicable to the locale |
| upper | Uppercase letters, if applicable to the locale |
| blank | A blank character is a whitespace character used to separate words within a line of text. For the C locale, these are ' ' and '\t' (tab). |
| space | Whitespace characters. For the C locale, these are ' ', '\t', '\n', '\r', '\v', and '\f'. |
| s | Same as `space` |
| print | Printable characters. These occupy a printing position—for example, on a display—and are the opposite of control characters (`ctrl`). Examples are lowercase letters, uppercase letters, digits, punctuation characters, and space characters. |
| ctrl | Control characters. These are the opposite of printable characters (`print`), and don't occupy a printing position, for example, on a display. Some examples for the C locale are '\f' (form feed), '\n' (new line), and '\r' (carriage return). |
| graph | Characters with a graphical representation. These are all characters that are printable (`print`), except the space character ' '. |
| punct | Punctuation characters. For the C locale, these are all graphical characters (`graph`) that are not alphanumeric (`alnum`). Some examples are '!', '"', '#', '%', '&', and so on. |
