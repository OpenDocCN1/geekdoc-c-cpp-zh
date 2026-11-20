And here's the output...

```
01234567890123456789012345678901234567890
Sandy           Maly
AjayKumar       Gurubaxani
```

The format specifier %20s prints the string in these 20 columns with right justification. This helps lining up names of different lengths properly. Obviously, the format %-20s would have left-justified the string. Had we used %20.10s it would have meant left justify the string in 20 columns and print only first 10 characters of the string.

# Escape Sequences

We know that when the newline character, \n, is inserted in a printf( )’s format string, it takes the cursor to the beginning of the next line. The newline character is an ‘escape sequence’, so called because the backslash symbol ( \ ) is considered as an ‘escape’ character—it causes an escape from the normal interpretation of a string, so that the next character is recognized as one having a special meaning.

The following example shows usage of \n and a new escape sequence \t, called ‘Tab’. A 80-column screen is divided into 10 print zones of 8 columns each. Using a \t moves the cursor to the beginning of next print zone. For example, if cursor is positioned in column 5, then printing a \t takes the cursor to column 8. Following program shows \t in action.

```
# include <stdio.h>
int main( )
{
    printf ( "You\tmust\tbe\tcrazy\nto\t hate\tthis\tbook\n" ) ;
    return 0 ;
}
```

And here's the output...

```
01234567890123456789012345678901234567890
You   must   be   crazy
to    hate   this   book
```

The \n character causes a new line to begin following ‘crazy’. The Tab and newline are probably the most commonly used escape sequences, but there are others as well. Figure 18.4 shows a complete list of these escape sequences.