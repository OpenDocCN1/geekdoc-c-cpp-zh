but there are others as well. Figure 18.4 shows a complete list of these escape sequences.

| Escape Seq. | Purpose | Escape Seq. | Purpose |
|---|---|---|---|
| \n | New line | \t | Tab |
| \b | Backspace | \r | Carriage return |
| \f | Form feed | \a | Alert |
| \' | Single quote | \" | Double quote |
| \\ | Backslash | | |

Figure 18.4

The first few of these escape sequences are more or less self-explanatory. \b moves the cursor one position to the left of its current position. \r places the cursor to the beginning of the line in which it is currently placed. \a alerts the user by sounding the speaker inside the computer. Form feed advances the computer stationery attached to the printer to the top of the next page. Characters that are ordinarily used as delimiters... the single quote, double quote, and the backslash can be printed by preceding them with the backslash. Thus, the statement,

```
printf( "He said, \"Let's do it!\n\" );
```

will print...

```
He said, "Let's do it!"
```

So far we have been describing printf( )'s specification as if we are forced to use only %d for an integer, only %c for a char, only %s for a string and so on. This is not true at all. In fact, printf( ) uses the specification that we mention and attempts to perform the specified conversion, and does its best to produce a proper result. Sometimes the result is nonsensical, as in case when we ask it to print a string using %d. Sometimes the result is useful, as in the case we ask printf( ) to print ASCII value of a character using %d. Sometimes the result is disastrous and the entire program blows up.

The following program shows a few of these conversions, some sensible, some weird: