And here's the output...

```
012345678901234567890123456789012345678901234567890
Sandy           Malya
AjayKumar       Gurubaxani
```

The format specifier %20s prints the string in these 20 columns with right justification. This helps lining up names of different lengths properly. Obviously, the format %-20s would have left-justified the string. Had we used %-20.10s it would have meant left-justify the string in 20 columns and print only first 10 characters of the string.

# Escape Sequences

All escape sequences begin with a \\. They are called because the backslash symbol (\\) is considered as an 'escape' character—it causes an escape from the normal interpretation of a string, so that the next character is recognized as one having a special meaning. Figure 18.4 shows a complete list of these escape sequences.

| Escape Seq. | Purpose | Escape Seq. | Purpose |
| :--- | :--- | :--- | :--- |
| \\n | New line | \\t | Tab |
| \\v | Vertical tab | \\b | Backspace |
| \\r | Carriage return | \\f | Form feed |
| \\a | Alert | \\' | Single quote |
| \\" | Double quote | \\\\ | Backslash |
| \\? | Question mark | \\xhh | Char in hex value |

Figure 18.4 Escape sequences.

The following program shows usage of escape sequences \\n, \\t and \\v.

```
#include <stdio.h>
int main( )
{
    printf ( "Maths teaches reasoning,\\nnot Algebra & geometry\\n" ) ;
    printf ( "Future of learning \\r is remote\\n" ) ;
    printf ( "You\\tmust\\tbe\\tcrazy\\tto\\tthat\\tthis\\tbook\\n" ) ;
    return 0 ;
}
```