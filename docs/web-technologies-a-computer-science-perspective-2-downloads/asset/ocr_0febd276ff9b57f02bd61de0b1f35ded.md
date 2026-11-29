```
(\+|-)?\d\s
```

represents the set of two-character strings beginning with either a + or - followed by a digit plus the white space characters.

It would be tedious (and error prone) to use the union notation directly to represent a set such as the set of all lowercase letters. JavaScript provides a character class notation that can be used for such purposes. For instance, the set of lowercase letters can be represented by

```
[a-z]
```

Similarly, the escape code \w is equivalent to the regular expression

```
[a-zA-Z0-9_]
```

Notice that, while - is not normally a special character in regular expressions, it is special within a character class and must be escaped by a preceding backslash in order to represent the - character itself.

A variation of the quantifier notation can be used to represent unions of concatenations. For example,

```
\d{3,6}
```

is shorthand for any string of from three through six digits, that is,

```
\d\d\d|\d\d\d\d|\d\d\d\d\d|\d\d\d\d\d\d
```

By definition, zero concatenations of any string with itself results in the empty string. Thus, the regular expression

```
(\+|-){0,1}\d
```

represents the set of strings that begin with either the empty string or a plus or minus sign, followed by a digit. In other words, the leading sign character is optional. JavaScript uses the symbol ? for this purpose. That is to say, the quantifier {0,1} occurs so often that it has its own shorthand symbol, ?. Therefore, the expression displayed would normally be written as

```
(\+|-)?\d
```

So far, the regular expressions we've seen have all represented finite sets of strings. The final operator, the Kleene star, allows us to represent infinitely large sets. For example, the regular expression

```
\d*
```