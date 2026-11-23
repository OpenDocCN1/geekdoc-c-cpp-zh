
## Anchors

The special characters ^ and $ are called _anchors_. The ^ character will match the beginning of the string and $ will match the end of the string. For example, `^test$` will match only the string `test`, and not strings which contain `test` in the line with anything else like `Itest`, `test2`, `test abc`, and so on.

## Wildcards

The _wildcard_ character `.` can be used to match any character except a newline character. For example, the regular expression `a.c` will match `abc`, and `a5c`, but will not match `ab5c`, `ac` and so on.

## Repetition

Parts of a regular expression can be repeated by using one of four _repeats_:

- * matches the preceding part _zero or more times_. For example: `a*b` will match `b`, `ab`, `aab`, `aaaab`, and so on.

- + matches the preceding part _one or more times_. For example: `a+b` will match `ab`, `aab`, `aaaab`, and so on, but not `b`.

- ? matches the preceding part _zero or one time_. For example: `a?b` will match `b` and `ab`, but nothing else.

- {...} represents a _bounded repeat_. `a{n}` will match `a` repeated _exactly_ `n` times; `a{n,}` will match a repeated _n times or more_, and `a{n,m}` will match a repeated _between n and m_ times inclusive. For example, `a{3, 4}$` will match `aaa` and `aaaa` but not `a`, `aa`, `aaaaa`, and so on.

The repeats described in the previous list are called _greedy_ because they will find the longest match. To make them _non-greedy_, a `?` can be added behind the repeat as in `*?`, `+?`, `??` and `{ ... }?`. The following table gives an example. The first column is the string on which the regular expression will be applied. The second column represents the matches found by the regular expression `a+` and the third column shows the matches found by the non-greedy `a+?`.

| SOURCE STRING | a+ | a+? |
|---|---|---|
| ** | no match | no match |
| a | matches a | matches a |
| aa | matches aa | matches a |
| aaa | matches aaa | matches a |
| aaaa | matches aaaa | matches a |

## Alternation

The `|` character can be used to specify the “or” relationship. For example, `a|b` will match `a` or `b`.

## Grouping

Parentheses ( ) are used to mark sub-expressions, also called capture groups. Capture groups can be used for several purposes:

- Capture groups can be used to identify individual sub-sequences of the original string; each marked sub-expression (capture group) will be returned in the result. For example, take the following regular expression: (.*) (ab) (cd) (.*) . It has three marked sub-expressions. Running a regex_search() with this regular expression on 123c4d will result in a match with four entries. The first entry is the entire match 123c4d followed by three entries for the three marked sub-expressions. These three entries are 123, cd and 4. The details on how to use the regex_search() algorithm are shown in a later section.

- Capture groups can be used during matching for a purpose called back references (explained later).

- Capture groups can be used to identify components during a replace operations (explained later).

## Precedence

Just as with mathematical formulas it's important to know the precedence of the regular expression elements. Precedence is as follows:

- Elements: like a are the basic building blocks of a regular expression.

- Quantifiers: like *, +, ? and (...) bind tightly to the element on the left, for example b+.

- Concatenation: like ab+c binds after quantifiers.

- Alternations: like | binds as last.

For example, take the regular expression a+b|c[d]. This will match abc, abbc, abbbc, and so on and also d. Parentheses can be used to change these precedence rules. For example ab+ (c|d) will match abc, abbc, abbbc, ..., abdd, abbbd, and so on. However, by using parentheses you also mark it as a sub-expression or capture group. It is possible to change the precedence rules without creating a new capture group by using (?: ... ). For example ab+ (?:c|d) matches the same as the preceding ab+ (c|d) but does not create an additional capture group.

## Character Set Matches

Instead of having to write (a|b|c| ... |z) which is clumsy and introduces a capture group, a special syntax for specifying sets of characters or ranges of characters is available. In addition, a "not" form of the match is also available. A character set is specified between square brackets, and allows you to write [c1c2c3] which will match any of the characters c1, c2 or c3. For example, [abc] will match any character a, b or c. If the first character is ^, it means "any but":

- ab[cde] matches abc, abd, and abe.

- ab[^cde] matches abp, and so on but not abc, abd, and abe.

If you need to match the ^, [ or ] characters themselves, you need to escape them, for example: `[\\\^\]]` matches the characters [, ^ or ].

If you want to specify all letters, you could use a character set like [abcdefghijklmnopqrstuvwxyz ABCDEFGHIJKLMNOPQRSTUVWXYZ], however, this is clumsy and doing this several times is awkward, especially if you make a typo and omit one of the letters accidentally. There are two solutions to this.

The *range specification* in square brackets allows you to write [a-zA-Z] which recognizes all the letters in the range a to z and A to Z. If you need to match a hyphen, you need to escape it, for example [a-zA-Z\-]* matches any word including a hyphenated word.

Another capability is to use one of the *character classes*. These are used to denote specific types of characters and are represented as [:name:] where name is one of the classes in the following table:

| CHARACTER CLASS NAME | DESCRIPTION |
| :--- | :--- |
| alnum | lowercase letters, uppercase letters, and digits |
| alpha | lowercase letters and uppercase letters |
| blank | space or tab characters |
| cntrl | file format escape characters like newlines, form feeds, and so on (\f, \n, \r, \t and \v) |
| digit | digits |
| graph | lowercase letters, uppercase letters, digits, and punctuation characters |
| lower | lowercase letters |
| print | lowercase letters, uppercase letters, digits, punctuation characters, and space characters |
| punct | punctuation characters |
| space | space characters |
| upper | uppercase letters |
| xdigit | digits and "a", "b", "c", "d", "e", "f", "A", "B", "C", "D", "E", "F" |
| d | same as digit |
| s | same as space |
| w | same as alnum |

Character classes are used within character sets, for example [[:alpha:]]* in English means the same as [a-zA-Z]*.

Because certain concepts like matching digits are so common, there are shorthand patterns for them. For example, [:digit:] and [:d:] mean the same thing as [0-9]. Some classes have an even shorter pattern using the escape notation \\. For example \\d means [:digit:]. Therefore, to recognize a sequence of one or more numbers, you can write any of the following patterns:

- [0-9]+
- [[:digit:]]+
- [[:d:]]+
- \\d+

The following table lists the available escape notations for character classes:

| ESCAPE NOTATION | EQUIVALENT TO |
|---|---|
| \\d | [[:d:]] |
| \\D | [^[:d:]] |
| \\s | [[:s:]] |
| \\S | [^[:s:]] |
| \\w | [[:w:]] |
| \\W | [^[:w:]] |

Some examples:

- `Test[5-8]` will match Test5, Test6, Test7, and Test8.

- `[[:lower:]]` will match a, b, and so on but not A, B, and so on.

- `[^[:lower:]]` will match any character except lowercase letters like a, b, and so on.

- `[[:lower:][5-7]]` will match any lower case letter like a, b, and so on and will also match the numbers 5, 6, and 7.

## Word Boundaries

A word boundary can mean the following:

- The beginning of the source string if the first character of the source string is one of the word characters (A-Za-z0-9_).

- The end of the source string if the last character of the source string is one of the word characters.

- The first character of a word, which is one of the word characters, while the preceding character is not a word character.

- The end of a word, which is a non-word character after a word, while the preceding character is a word character.

You can use \\b to match a word boundary, and \\B to match anything except a word boundary.
