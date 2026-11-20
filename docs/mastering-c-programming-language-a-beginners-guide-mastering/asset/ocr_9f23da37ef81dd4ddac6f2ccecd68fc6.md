A standard format specifier takes the following general form:

```
format-spec ::= [[fill] align] [sign]
["#"] ["0"] [width] ["." precision] [type]
fill ::= <a character other than
'{' or '}'>
align ::= "<", ">", "=", "^"
sign ::= "+", "-", " "
width ::= integer. {'[' arg-id ']'}
precision ::= integer. {'[' arg-id ']'}
type ::= int-type, "a", "A", "c",
"e", "E", "f", "F", "g", "G", "p",
"s"
int-type ::= "b", "B", "d", "o",
"x", "X"
```

Any character other than '{' or '}' can be used as the fill character. The character after the fill character, which must be one of the alignment possibilities, indicates a fill character. The fill character and the alignment option are presumed to be missing if the second character of format-spec is not a valid alignment option.

The following are the definitions of the various alignment options:

| Option | Meaning |
|---|---|
| "<" | Within the remaining space, forces the field to be left-aligned. |
| ">" | Within the available space, forces the field to be right-aligned. |