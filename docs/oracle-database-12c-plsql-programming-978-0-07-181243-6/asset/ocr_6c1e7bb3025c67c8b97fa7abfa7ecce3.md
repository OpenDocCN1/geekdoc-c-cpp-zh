# Metacharacters

A metacharacter provides some mechanics for performing pattern matching. Some books and documents group character classes, intervals, and scope-limiting parentheses as metacharacters. This appendix takes a different tact. Character and collating classes are treated separately from other metacharacters. Both were covered earlier in the appendix. Table E-2 lists metacharacters.

| Metacharacter | Name | Type | Description |
|---|---|---|---|
| `()` | parentheses | Delimiter | Act as a scope-of-comparison constraint. A common use is to choose between two alternatives with the `|` (or bar), like a `t (o | oo)` * regular expression that finds a `to` or `too` in a string. You create subexpressions when you enclose evaluation criteria in parentheses. Failure to match parentheses in subexpressions raises an ORA-12725 exception. This occurs because Oracle implements subexpressions only when they are inside parentheses. This differs from most implementations of regular expressions, and it also changes some syntax rules. |
| `{m}` | exact | Interval | Matches exactly m occurrences of the preceding subexpression or character. |
| `{m, }` | at least | Interval | Matches at least m occurrences of the preceding subexpression or character. |
| `{m, n}` | between | Interval | Matches at least m occurrences, but no more than n occurrences, of the preceding subexpression or character. |
| `|` | or bar | Logical | Acts as a logical OR operator and treats the characters to the left and right as operands in a matching operation. It returns a match when either operand is found. Alternatively, it can manage a logical OR relationship between sets of characters when they are inside ordinary parentheses. Parentheses act as scope delimiters, as noted in the `or bar` example earlier in the table. |
| `.` | dot | Matching | Matches any one character. |
| `^` | caret | Matching | Matches the beginning of a line in generalized regular expressions but represents the beginning of a multiple-line document unless you specify the `m` override flag for the `match_type_flag` parameter. (Refer to Table E-4 later in the appendix for more information about override flags.) |