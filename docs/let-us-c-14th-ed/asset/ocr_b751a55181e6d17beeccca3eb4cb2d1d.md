# strcmp()

This is a function which compares two strings to find out whether they are same or different. The two strings are compared character-by-character until there is a mismatch or end of one of the strings is reached, whichever occurs first. If the two strings are identical, `strcmp()` returns the value zero. If they're not, it returns the numeric difference between the ASCII values of the first non-matching pair of characters. Here is a program which puts `strcmp()` in action.

```
# include <stdio.h>
# include <string.h>
int main( )
{
    char string1[ ] = "Jerry" ;
    char string2[ ] = "Ferry" ;
    int i, j, k ;
    i = strcmp( string1, "Jerry" ) ;
    j = strcmp( string1, string2 ) ;
    k = strcmp( string1, "Jerry boy" ) ;
    printf( "%d %d %d\n", i, j, k ) ;
    return 0 ;
}
```

And here is the output...

```
0 4 -32
```

In the first call to `strcmp()`, the two strings are identical—"Jerry" and "Jerry"—and the value returned by `strcmp()` is zero. In the second call, the first character of "Jerry" doesn't match with the first character of "Ferry" and the result is 4, which is the numeric difference between ASCII value of 'J' and ASCII value of 'F'. In the third call to `strcmp()`, "Jerry" doesn't match with "Jerry boy", because the null character at the end of "Jerry" doesn't match the blank in "Jerry boy". The value returned is -32, which is the value of null character minus the ASCII value of space, i.e., '\0' minus ' ', which is equal to -32.

The exact value of mismatch rarely concerns us. All that we usually want to know is whether or not the first string is alphabetically before the second string. If it is, a negative value is returned; if it isn't, a positive value is returned. Try to implement this logic in a user-defined function `xstrcmp()`.