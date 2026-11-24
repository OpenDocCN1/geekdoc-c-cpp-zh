# POSIX Regular Expressions

# EXAMPLE 14.41 Basic operations in POSIX REs

Like the "true" regular expressions of formal language theory, extended REs support concatenation, alternation, and Kleene closure. Parentheses are used for grouping:

```
/ab(cd|ef)g*/ matches abcd, abcdg, abefg, abefgg, abcdggg, etc.
```

# EXAMPLE 14.42 Extra quantifiers in POSIX REs

Several other quantifiers (generalizations of Kleene closure) are also available: ? indicates zero or one repetition, + indicates one or more repetitions, {n} indicates exactly n repetitions, {n,} indicates at least n repetitions, and {n, m} indicates n–m repetitions:

```
/a(bc)*/ matches a, abc, abcbc, abcbcbc, etc.
/a(bc)?/ matches a or abc
/a(bc)+/ matches abc, abcbc, abcbcbc, etc.
/a(bc){3}/ matches abcbcbc only
/a(bc){2,3}/ matches abcbc, abcbcbc, etc.
/a(bc){1,3}/ matches abc, abcbc, and abcbcbc (only)
```

# EXAMPLE 14.43 Zero-length assertions

Two zero-length assertions, ^ and $, match only at the beginning and end, respectively, of a target string. Thus while /abe/ will match abe, abet, babe, and 1abe1, /^abe/ will match only the first two of these, /abe$/ will match only the first and the third, and /^abe$/ will match only the first.

# EXAMPLE 14.44 Character classes

As an abbreviation for the alteration of set of single characters (e.g., /a|e|i|o|u/), extended REs permit character classes to be specified with square brackets:

```
/b[aeiou]d/ matches bad, bed, bid, bod, and bud
```

# DESIGN & IMPLEMENTATION

# 14.8 The grep command and the birth of Unix tools

Historically, regular expression tools have their roots in the pattern matching mechanism of the ed line editor, which dates from the earliest days of Unix. In 1973, Doug McIlroy, head of the department where Unix was born, was working on a project in computerized voice synthesis. As part of this project he was using the editor to search for potentially challenging words in an online dictionary: The process was both tedious and slow. At McIlroy's request, Ken Thompson extracted the pattern matcher from ed and made it a stand-alone tool. He named his creation grep, after the g/re/p command sequence in the editor: g for "global," / for search for a regular expression {re}; p to print [HH97a, Chap. 9].

Thompson's creation was one of the first in a large suite of stream-based Unix tools. As described in Section 14.2.1, such tools are frequently combined with pipes to perform a variety of filtering, transforming, and formatting operations.