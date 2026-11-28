
| Character class | Meaning |
| :--- | :--- |
| . | Any character (may or may not match line terminators) |
| \\d | A digit, shorthand for [0-9] |
| \\D | A nondigit, shorthand for [^0-9] |
| \\s | Shorthand for [ \\t\\n\\x0B\\f\\r] (i.e., a whitespace character) |
| \\S | A nonwhitespace character, shorthand for [^\\s] |
| \\w | A word character, shorthand for [a-zA-Z_0-9] |
| \\W | A nonword character: [^\\w] |

| Greedy | Reluctant | Possessive | Matches X... |
| :--- | :--- | :--- | :--- |
| X? | X?? | X?+ | one or zero times |
| X* | X*? | X*+ | zero or more times |
| X+ | X+? | X++ | one or more times |
| X{n} | X{n}? | X{n}+ | exactly n times |
| X{n,} | X{n,}? | X{n,}+ | at least n times |
| X{n,m} | X{n,m}? | X{n,m}+ | at least n but not more than m times |

we may need to specify the number of occurrences to match against. Quantifiers can be either greedy, reluctant, or possessive as shown in Table 2.9.

```scala
val p = Pattern.compile("o")
val m = p.matcher("Ανθρωπος")
var found = false
while (m.find()) {
    print("I found the text \"" + m.group() + "\" starting at index " + m.start())
    println(" and ending at index " + m.end())
    found = true
}
if (!found)
    println("No match found.%n")
```

Method find attempts to find the next subsequence of the input sequence that matches the pattern. It returns true if the attempt is successful, false otherwise. Methods start and end return the start index of the previous match and the offset after the last character matched. If we change the pattern to "o*", then this pattern will be matched ten times! This happens because it may match one or zero times. This explains the nine times. But since empty strings are matched also, this explains the tenth time. Similar results will be delivered if we change the pattern to "o*?". However, if we change the pattern to "o+", then the pattern will be matched exactly two times.

A greedy quantifier checks first whether the entire string matches the regular expression. If it does not, then the matcher pushes back one character and examines the resulting string. It repeats this process until a match is found or there are no more characters to push back. A reluctant quantifier works in the opposite way: it starts by examining the first character and depending on the success or failure of the examination it stops or consumes one more character until it finds a match or there are no more characters to consume. A possessive quantifier consumes the whole string and tries once and only once to find a match. To see the difference between these three approaches to pattern matching, assume that we want to find all the "α" letters that are preceded by any sequence of letters in the word "Αναστασία". First, we need to write the patterns:

```scala
val p1 = Pattern.compile(".*α")
val p2 = Pattern.compile(".*?α")
val p3 = Pattern.compile(".*+α")
```

Exercise 2.39 Write down the corresponding matcher definition and a while-loop like the one in the previous paragraph for each pattern.

The greedy matcher will find the text "Αναστασία" starting at index 0 and ending at index 9; the reluctant matcher will find the text "Ανα" starting at index 0 and ending at index 3; the text "στασία" starting at index 3 and ending at index 6, and the text "στα" starting at index 6 and ending at index 9. Finally, the possessive matcher will find nothing.

### Groups

What if we want our regular expression to include subpatterns which can be referred to directly? Such a subpattern is called a group and it is specified by enclosing it in parentheses. As a trivial example, if we want to check whether a string contains the syllable "οτα," we could use the regular expression "(οτα)." It is quite possible to have nested groups. In this case, if it is necessary to know what did any subgroup match, we have to invoke methods start, and end with the group's number as their only argument. To find a group's number just count the left parentheses that precede a particular subgroup and subtract one, as the whole regular expression is in group zero. Thus, in the expression ((A) (B(C))), the subexpression B(C) is in group 2.

Exercise 2.40 Assume we have the following regular expression and input string:

```scala
val p1 = Pattern.compile("(([^bp])(ar))+")
val m1 = p1.matcher("on mars there are no cars")
```

What do you expect to see on your computer screen when the code

```scala
while (m1.find()) {
print("I found the text " + m1.group(2))
print(" starting at index " + m1.start(2))
println(" and ending at index " + m1.end(2))
}
```

is executed?

We can specify alternatives with classes, but we can employ a special notation involving groups. In particular, we can specify the alternatives in a group where alternatives are separated by the symbol |. For example, the pattern (\+|-)? will match either a plus or a minus sign. If we place a backslash (\) in front of any special character, then it is turned into a normal character. Also, if for some reason we want to refer to a subpattern that forms a subgroup and which has been matched already, then we can do so by using \n, where n is the subgroup's number. Note that everything that has been matched is stored in memory for future reference.

### Boundary matchers

These are special symbols that should be used when it matters where the string that will be matched is located. For example, when one analyzes an input string it matters whether some token is in the beginning or the end of the string. The various boundary matchers that are available are shown in Table 2.10.

### Compiler flags

The regular expression compiler can be invoked with an extra argument as shown below:

```scala
val p1 = Pattern.compile("(([^bp])(ar))+",
Pattern.CASE_INSENSITIVE)
```

This extra argument is a flag that can be either one of the following symbols or a combination of them using bitwise conjunction and/or disjunction.

- Pattern.CANON_EQ Enables canonical equivalence. Unicode “composite” characters (e.g., â) are considered equivalent to their constituents (e.g., a and ^).

# Table 2.10 Boundary matchers supported by Scala

| Symbol | Meaning |
|---|---|
| ^ | The beginning of a line |
| $ | The end of a line |
| \\b | A word boundary |
| \\B | A nonword boundary |
| \\A | The beginning of the input |
| \\G | The end of the previous match |
| \\Z | The end of the input but for the final terminator, if any |
| \\z | The end of the input |

# Table 2.11 Embedded flag expressions for regular expressions

| Constant | Equivalent embedded flag expression |
|---|---|
| Pattern.CANON_EQ | none |
| Pattern.CASE_INSENSITIVE | (?i) |
| Pattern.COMMENTS | (?x) |
| Pattern.MULTILINE | (?m) |
| Pattern.DOTALL | (?s) |
| Pattern.LITERAL | none |
| Pattern.UNICODE_CASE | (?u) |
| Pattern.UNIX_LINES | (?d) |

- Pattern.CASE_INSENSITIVE Enables case-insensitive matching.
- Pattern.COMMENTS Permits whitespace and comments in pattern.
- Pattern.DOTALL Enables dotall mode.
- Pattern.LITERAL Enables literal parsing of the pattern.
- Pattern.MULTILINE Enables multiline mode.
- Pattern.UNICODE_CASE Enables Unicode-aware case folding.
- Pattern.UNIX_LINES Enables Unix lines mode.

There are some embedded flag expressions, shown in Table 2.11, that can be used inside a regular expression. This way, one can avoid specifying the flags presented above.

## Replacing text

There are two methods that can be used to replace text that matches a given regular expression. Method replaceFirst replaces the first occurrence while method replaceAll replaces all occurrences. The following code shows how these methods can be used:

```scala
var REGEX = "foo"
var INPUT = "The town has foos. All towns have foos."
```

# Table 2.12 Special noncapturing constructs

| Construct | Meaning |
| :--- | :--- |
| `(?:X)` | X as a noncapturing group |
| `Y(?=X)` | A zero-width positive lookahead; matches a Y that is not followed by an X. |
| `Y(?!X)` | A zero-width negative lookahead; matches a Y and a trailing X while disregarding it from the final result |
| `(?<=X)Y` | A zero-width positive lookbehind; matches an X followed by a Y while disregarding X from the final result |
| `(?<!X)Y` | A zero-width negative lookbehind; matches a Y that does not follows an X. |
| `(?>`X`)` | Pattern equivalent to `(?>`X`)\1`, where `\1` is a backreference |

```scala
var REPLACE = "bar"
val p = Pattern.compile(REGEX)
val m = p.matcher(INPUT) // get a matcher object
INPUT = m.replaceAll(REPLACE)
println(INPUT)
```

Although we have used a simple word as a regular expression, the most interesting cases are those where “real” regular expressions are involved. As an example consider the following piece of code that transforms any sequence of digits into one with commas. For example, it will transform the string 1234 to string 1,234:

```scala
var REGEX = "(\\d)(\\d\\d\\d)(?!\\d)"
var INPUT = "123456789"
var REPLACE = "$1,$2"

val p = Pattern.compile(REGEX)
val m = p.matcher(INPUT)
while (m.find()) {
  INPUT = m.replaceFirst(REPLACE)
  m = p.matcher(INPUT)
}
println(INPUT)
```

First note that we need to escape the backslash. Second, the group (?!\\d) is a special group that does not count when numbering groups. This group is used when we want to make sure a specific pattern is not followed on another specific pattern (see Table 2.12 for more details). The symbols $1 and $2 refer to what the first and the second groups have matched. If you wonder why we need the
