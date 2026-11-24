# The file grep.m

```
|>| grep.m

Contains: definition for xgrep

> %free { regexpist :: type
>       sublist :: regexpist -> [char] -> bool
>       lex :: [char] -> regexpist
>     }

> %export xgrep

The grep function returns those lines from text
which contain a match for the given regular expression:

> xgrep :: [char] -> [[char]] -> [[char]]
> xgrep x text = filter (sublist (lex x)) text
```

# The file stdlex.m

The code for the extended lexical analyser is a straightforward matter of listing
which patterns have special meanings for grep and converting them to the appropriate
format for the matching algorithms to manipulate. In problems of this nature,
the technique of case analysis (discussed in Chapter 3) is of particular importance:

```
|>| stdlex.m (Page 1 of 3)

Contains: definitions for stdlex, xlex, lexrange & expand

> %include "types.m"
> %export stdlex

This is the "standard" lexical analyser for grep.
The top-level function stdlex first checks
for the start-of-line pattern and then applies xlex:

> stdlex :: [char] -> regexpist
> stdlex (':' : rest) = (SOL, equal, []) : xlex rest
> stdlex p = xlex p
```