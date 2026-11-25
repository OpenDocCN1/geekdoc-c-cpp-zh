
- Found the correct suffixes on lines 5 and 6
- Found the postal code "hidden" among the xxxx on line 7
- Found (unfortunately?) the postal code "hidden" in TX12345-123456

## 23.8 Regular expression syntax

We have seen a rather basic example of regular expression matching. Now is the time to consider regular expressions (in the form they are used in the regex library) a bit more systematically and completely.

_Regular expressions_ ("regexps" or "regexes") is basically a little language for expressing patterns of characters. It is a powerful (expressive) and terse language, and as such it can be quite cryptic. After decades of use, there are many subtle features and several dialects. Here, we will just describe a (large and useful) subset of what appears to be the currently most widely used dialect (the PERL one). Should you need more to express what you need to say or to understand the regular expressions of others, go look on the web. Tutorials (of wildly differing quality) and specifications abound.

The library also supports the ECMAScript, POSIX, awk, grep, and egrep notations and a host of search options. This can be extremely useful, especially if you need to match some pattern specified in another language. You can look up those options if you feel the need to go beyond the basic facilities described here. However, remember that "using the most features" is not an aim of good programming. Whenever you can, take pity on the poor maintenance programmer (maybe yourself in a couple of months) who has to read and understand your code; write code that is not unnecessarily clever and avoid obscure features whenever you can.

### 23.8.1 Characters and special characters

A regular expression specifies a pattern that can be used to match characters from a string. By default, a character in a pattern matches itself in a string. For example, the regular expression (pattern) "abc" will match the abc in "Is there an abc here?"

The real power of regular expressions comes from "special characters" and character combinations that have special meanings in a pattern:

| Character | Meaning |
|---|---|
| . | any single character (a "wildcard") |
| [ | character class |
| { | count |
| ( | begin grouping |
| ) | end grouping |
| \ | next character has a special meaning |
| * | zero or more |
| + | one or more |
| ? | optional (zero or one) |
| \| | alternative (or) |
| ^ | start of line; negation |
| $ | end of line |

For example,

```
x-y
```

matches any three-character string starting with an x and ending with a y, such as xxy, x3y, and x&y, but not xyy, and xy.

Note that { . . . }, *, +, and ? are suffix operators. For example, \d+ means “one or more decimal digits”.

If you want to use one of the special characters in a pattern, you have to “escape it” using a backslash; for example, in a pattern + is the one-or-more operator, but \+ is a plus sign.

### 23.8.2 Character classes

The most common combinations of characters are represented in a terse form as “special characters”:

| Character | Meaning | Equivalent |
|---|---|---|
| \d | a decimal digit | [[:digit:]] |
| \l | a lowercase character | [[:lower:]] |
| \s | a space (space, tab, etc.) | [[:space:]] |
| \u | an uppercase character | [[:upper:]] |
| \w | a letter (a–z or A–Z) or digit (0–9) or an underscore (_) | [[:alnum:]] |
| \D | not \d | [^[:digit:]] |
| \L | not \l | [^[:lower:]] |
| \S | not \s | [^[:space:]] |
| \U | not \u | [^[:upper:]] |
| \W | not \w | [^[:alnum:]] |

Note that an uppercase special character means “not the lowercase version of that special character.” In particular, \W means “not a letter” rather than “an uppercase letter.”

The entries in the third column (e.g., [[:digit:]]) give an alternative syntax using a longer name.

Like the string and iostream libraries, the regex library can handle large character sets, such as Unicode. As with string and iostream, we just mention this so that you can look for help and more information should you need it. Dealing with Unicode text manipulation is beyond the scope of this book.

### 23.8.3 Repeats

Repeating patterns are specified by the suffix operators:

| Operator | Meaning |
|---|---|
| {n} | exactly n times |
| {n,} | n or more times |
| {n,m} | at least n and at most m times |
| * | zero or more, that is, {0,} |
| + | one or more, that is, {1,} |
| ? | optional (zero or one), that is, {0,1} |

For example,

```
Ax*
```

matches an A followed by zero or more xs, such as

- A
- Ax
- Axx
- Axxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

If you want at least one occurrence, use + rather than *. For example,

```
Ax+
```

matches an A followed by one or more xs, such as

```
Ax
Axx
Axxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

but not

```
A
```

The common case of zero or one occurrence ("optional") is represented by a question mark. For example,

```
\d-?\d
```

matches the two digits with an optional dash between them, such as

```
1-2
12
```

but not

```
1--2
```

To specify a specific number of occurrences or a specific range of occurrences, use curly braces. For example,

```
\w{2}-\d{4,5}
```

matches exactly two letters and a dash (-) followed by four or five digits, such as

```
Ab- 1234
XX- 54321
22- 54321
```

but not

```
Ab- 123
?b- 1234
```

Yes, digits are \w characters.

### 23.8.4 Grouping

To specify a regular expression as a sub-pattern, you group it using parentheses. For example:

```
(\d*:)
```

This defines a sub-pattern of zero or more digits followed by a colon. A group can be used as part of a more elaborate pattern. For example:

```
(\d*:)?(\d+)
```

This specifies an optional and possibly empty sequence of digits followed by a colon followed by a sequence of one or more digits. No wonder people invented a terse and precise way of saying such things!

### 23.8.5 Alternation

The "or" character (|) specifies an alternative. For example:

```
Subject: (FW:|Re:)(.*)
```

This recognizes an email subject line with an optional FW: or Re: followed by zero or more characters. For example:

```
Subject: FW: Hello, world!
Subject: Re:
Subject: Norwegian Blue
```

but not

```
SUBJECT: Re: Parrots
Subject FW: No subject!
```

An empty alternative is not allowed:

```
(|def)      // error
```

However, we can specify several alternatives at once:

```
(bs|Bs|BS|BS)
```

### 23.8.6 Character sets and ranges

The special characters provide a shorthand for the most common classes of characters: digits (\d); letters, digits, and underscore (\w); etc. (§23.7.2). However, it is easy and often useful to define our own. For example:

- `[\w@]` a word character, a space, or an @
- `[a-z]` the lowercase characters from a to z
- `[a-zA-Z]` upper- or lowercase characters from a to z
- `[Pp]` an upper- or lowercase P
- `[\w-]` a word character or a dash (plain - means "range")
- `[\asdfghjkl;']` the characters on the middle line of a U.S. QWERTY keyboard
- `[.]` a dot
- `[[(\^$*?+)]` a character with special meaning in a regular expression

In a character class specification, a - (dash) is used to specify a range, such as [1-3] (1, 2, or 3) and [\w-] (\w, x, y, or z). Please use such ranges carefully: not every language has the same letters and not every language encoding has the same ordering. If you feel the need for any range that isn't a sub-range of the most common letters and digits of the English alphabet, consult the documentation.

Note that we can use the special characters, such as \w (meaning "any word character"), within a character class specification. So, how do we get a backslash (\) into a character class? As usual, we "escape it" with a backslash: \\.

When the first character of a character class specification is ^, that ^ means "negation". For example:

- `[^aeiou]` not an English vowel
- `[^\d]` not a digit
- `[^aeiouy]` a space, a ^, or an English vowel

In the last regular expression, the ^ wasn't the first character after the [, so it was just a character, not a negation operator. Regular expressions can be subtle.

An implementation of regex also supplies a set of named character classes for use in matching. For example, if you want to match any alphanumeric character (that is, a letter or a digit: a-z or A-Z or 0-9), you can do it by the regular expression [[:alnum:]]. Here, alnum is the name of a set of characters (the set of alphanumeric characters). A pattern for a nonempty quoted string of alphanumeric characters would be "[[:alnum:]]+". To put that quoted regular expression into an ordinary string literal, we have to escape the quotes:

```
string s ("\"[[:alnum:]]+\"");
```
