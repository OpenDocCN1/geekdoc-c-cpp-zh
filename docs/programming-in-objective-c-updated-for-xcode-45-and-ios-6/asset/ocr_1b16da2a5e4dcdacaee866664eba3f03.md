Execution of the assignment statement inside the loop would proceed as follows. The character that from points to would be retrieved, and then from would be incremented to point to the next character in the source string. The referenced character would be stored inside the location that to points to, then to would be incremented to point to the next location in the destination string.

The previous for statement hardly seems worthwhile because it has no initialization expression and no looping expression. In fact, the logic would be better served when expressed in the form of a while loop. This has been done in Program 13.14, which presents the new version of the copyString function. The while loop uses the fact that the null character is equal to the value 0, as experienced Objective-C programmers commonly do.

# Program 13.14

```
// Function to copy one string to another
// pointer version 2
//

#import <Foundation/Foundation.h>

void copyString (char *to, char *from)
{
    while ( *from )
        *to++ = *from++;

    *to = '\0';
}

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    void copyString (char *to, char *from);

    char string1[] = "A string to be copied.";
    char string2[50];

    copyString (string2, string1);
    NSLog (@"%@", string2);

    copyString (string2, "So is this.");
    NSLog (@"%@", string2);

    [pool drain];
    return 0;
}
```

# Program 13.14 Output

A string to be copied.
So is this.