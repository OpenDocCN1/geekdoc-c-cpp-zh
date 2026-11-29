1955 If the replacement that results is not a valid character string literal, the behavior is undefined.

# Commentary

For instance, syntactically, occurrences of the backslash character in string literals are limited to escape sequences. In the following example:

```
#define mkstr(x) # x
char *p = mkstr(a \ b); /* "a \ b" violates the syntax of string literals */
```

the result of the # operator need not be "a \ b".

# Common Implementations

Most implementations simply create a sequence of characters. However, processing in subsequent phases of translation (e.g., conversion of escape sequences) may also result in undefined behavior.

1956 The character string literal corresponding to an empty argument is "".

# Commentary

This specification is more consistent than the stringize operator not returning any preprocessing token for this case.

# C90

An occurrence of an empty argument in C90 caused undefined behavior.

# C++

Like C90, the behavior in C++ is not explicitly defined (some implementations e.g., Microsoft C++, do not support empty arguments).

1957 The order of evaluation of # and ## operators is unspecified.

# Commentary

The C committee chose not to specify the relative precedence of these operators. In:

```
#define STR_GLUE(a, b) # a ## b
char *p = STR_GLUE(1, 2);
```

if [1] is glued to [2] and then stringized the resulting preprocessing token is defined. However, stringizing [1] and then attempting to glue it to [2] does not yield a defined preprocessing token (the behavior is undefined).

When both operators occur in a replacement list, performing token gluing first would appear to give the highest probability of having a defined result, when a stringize operator is also present. However, there is no requirement that implementations use this order. There is no need to specify an evaluation order for the # operator because it is unary (the evaluation order or the ## operator is discussed elsewhere).

# Coding Guidelines

An order dependency on the evaluation of the # and ## operators only exists when either of them could be applied to the same preprocessing token in a replacement list. Unlike full expression evaluation it is not possible to use parentheses to group operands with preprocessor operator. These operators have to be adjacent to the preprocessing tokens they operate on. However, this combination of events rarely occurs (there are no occurrences in the .c files) and thus a guideline recommendation is not considered worthwhile.