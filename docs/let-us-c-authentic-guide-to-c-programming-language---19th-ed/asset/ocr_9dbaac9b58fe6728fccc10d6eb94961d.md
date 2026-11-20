The first program is very simple. It calculates simple interest for a set of values representing principal, number of years and rate of interest.

```
/* Calculation of simple interest */
/* Author: gekay Date: 25/09/2022 */
# include <stdio.h>
int main( )
{
    int p, n ;
    float r, si ;
    p = 1000 ;
    n = 3 ;
    r = 8.5 ;
    /* formula for simple interest */
    si = p * n * r / 100 ;
    printf( "%f\n", si ) ;
    return 0 ;
}
```

Let us now understand this program in detail.

# Form of a C Program

Form of a C program indicates how it has to be written. Though C is free-form language, there are certain rules about the form of a C program that are applicable to all C programs. These are as under:

+   (a) Each instruction in a C program is written as a separate statement.
+   (b) The statements in a program must appear in the same order in which we wish them to be executed.
+   (c) Blank spaces may be inserted between two words to improve the readability of the statement.
+   (d) All statements should be in lower case letters.
+   (e) Every C statement must end with a semicolon ( ; ). Thus ; acts as a statement terminator.
+   (f) Usually, each line contains one statement. However, you can write multiple statements in one line, provided each statement is terminated with a ;.

# Comments in a C Program

Comments are used in a C program to clarify either the purpose of the program or the purpose of some statement in the program. It is a good