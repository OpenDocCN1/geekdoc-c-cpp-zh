# **Coding Guidelines**

Translators are not required to diagnose a comment that starts in one source file and ends in another. However, this usage is very rare and consequentially a guideline recommendation is not cost effective.

Each comment is replaced by one space character. 126

# **Commentary**

The C committee had to choose how many space characters a comment was converted into, including zero. The zero case had the disadvantage of causing some surprising effects, although some existing implementations had gone down this route. They finally decided that specifying more than a single space character was of dubious utility. Replacing a comment by one space character minimizes the interaction between it and the adjacent preprocessing tokens (space characters are not usually significant).

# **Other Languages**

Java supports the `/ * * /` form of comments. The specification does not say what they get converted into.

# **Common Implementations**

The base document replaced a comment by nothing (some implementations continue to support this functionality for compatibility with existing code`^{610,1342}`). This had the effect of treating:

```
int a/* comment */b;
```

as a declaration of the identifier ab. The C Committee introduced the `##` operator to explicitly provide this functionality.

# **Example**

```
#define mkstr(a) #a
char *p = mkstr(x/\* a comment\*/y); // p points at the string literal "x y" //
```

New-line characters are retained. 127

# **Commentary**

New-line is a token in the preprocessor grammar. It is used to delimit the end of preprocessor directives.

# **Other Languages**

New-line is important in several languages. Some older languages, and a few modern ones, have given meaning to new-line. Fortran (prior to Fortran 90) was not free format; the end of a line is the end of a statement or declaration, unless a line-continuation character appears in column 5 of the following line.

Whether each nonempty sequence of white-space characters other than new-line is retained or replaced by one space character is implementation-defined. 128

# **Commentary**

In this phase the only remaining white-space characters that need to be considered are those that occur between preprocessing tokens. All other white-space characters will have been subsumed into preprocessing tokens. White-space characters only have significance now when preprocessing tokens are glued together, or as a possible constraint violation (i.e., vertical-tab or form-feed within a preprocessing directive).

# **Other Languages**

Some languages treat the amount of white space at the start of a line as being significant (make requires a horizontal tab at the beginning of a line in some contexts`^{1357}`). In Fortran (prior to Fortran 90) statements were preceded by six space characters (five if a line continuation was being used, or a comment). In Occam statement indentation is used to indicate the nesting of blocks.