| Escape Seq. | Purpose | Escape Seq. | Purpose |
|---|---|---|---|
| \n | New line | \t | Tab |
| \b | Backspace | \r | Carriage return |
| \f | Form feed | \a | Alert |
| \' | Single quote | \" | Double quote |
| \\ | Backslash | | |

# Figure 18.4

\b moves the cursor one position to the left of its current position. \r takes the cursor to the beginning of the line in which it is currently placed. \a alerts the user by sounding the speaker inside the computer. Form feed advances the computer stationery attached to the printer to the top of the next page. Characters that are ordinarily used as delimiters... the single quote, double quote, and the backslash can be printed by preceding them with the backslash. Thus, the statement,

```
print( ' He said, "Let's go down" ' );
```

will print...

```
He said, "Let's go down"
```

# Ignoring Characters

Sometimes we may wish to ignore some of the characters supplied as input. For example, while receiving a date we may wish to ignore the separator like ',', '/' or '-'. This can done using %*c. This means if a '*' or '/' is entered it would be matched and ignored. The * ensures that the character entered doesn't get assigned to any variable in the variable list.

```
printf( "%d-%d-%d/mm/yy/yyyy dd.mm.yy or dd-mm-yy format\n" );
scanf( "%d%*c%d%*c%d", &mm, &yy );
printf( "%d/%d/%d\n", dd, mm, yy );
```

# Mismatch

Suppose there is a mismatch in the specifier that we use and the type of value is being printed using it. When this happens printf() attempts to perform the specified conversion, and does its best to produce a proper