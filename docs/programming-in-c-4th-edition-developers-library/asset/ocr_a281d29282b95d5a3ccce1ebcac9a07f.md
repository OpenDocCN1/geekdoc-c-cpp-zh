loop, before the body of the loop has even executed one time. Also, remember not to put a semicolon after the close parenthesis at the end of the loop (this immediately ends the loop).

Because Program 4.2 actually generates all of the first 200 triangular numbers on its way to its final goal, it might be nice to generate a table of these numbers. To save space, however, let's assume that you just want to print a table of the first 10 triangular numbers. Program 4.3 performs precisely this task!

# Program 4.3 Generating a Table of Triangular Numbers

Click here to view code image

```
// Program to generate a table of triangular numbers
#include <stdio.h>
int main (void)
{
    int n, triangularNumber;
    printf ("TABLE OF TRIANGULAR NUMBERS\\n\\n");
    printf (" n       Sum from 1 to n\\n");
    printf ("---   ----------------\\n");
    triangularNumber = 0;
    for ( n = 1; n <= 10; ++n ) {
        triangularNumber += n;
        printf (" %2i        %i\\n", n, triangularNumber);
    }
    return 0;
}
```

# Program 4.3 Output

Click here to view code image

TABLE OF TRIANGULAR NUMBERS

n       Sum from 1 to n
--      ----------------
1       1
2       3
3       6
4       10
5       15