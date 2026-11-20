
The output would be...

```
string = Bamboozled length = 10
string = Humpty Dumpty length = 15
```

The function xstrlen( ) is fairly simple. All that it does is, it keeps counting the characters till it reaches the end of the string, i.e. up to '\0'.

## strcpy( )

This function copies the contents of one string into another. The base addresses of the target and source strings should be supplied to this function. Here is an example of strcpy( ) in action...

```
#include <stdio.h>
...
int main( )
{
    char source[ ] = "Sayonara", target[ 20 ] ;
    strcpy( target, source ) ;
    printf( "source string = %s\n", source ) ;
    printf( "target string = %s\n", target ) ;
    return 0 ;
}
```

And here is the output...

```
source string = Sayonara
target string = Sayonara
```

On supplying the base addresses, strcpy( ) goes on copying the characters in source string into the target string till it encounters the end of source string ('\0'). It is our responsibility to see to it that the target string's dimension is big enough to hold the string being copied into it. Thus, a string gets copied into another, piece-meal, character-by-character. There is no short-cut for this. Let us now attempt to mimic strcpy( ), via our own string copy function, which we will call xstrcpy( ).

```
#include <stdio.h>
void xstrcpy( char *, char * ) ;
int main( )
{
    char source[ ] = "Sayonara", target[ 20 ] ;
    xstrcpy( target, source ) ;
    printf("Enter source string :"); scanf("%s", source);
    printf("Enter target string :"); scanf("%s", target);
    return 0;
}
void xstrcpy( char *t, char *s )
{
while ( *t != '\0' )
t++;
while ( *t++ = *s++ );
}
```

The output of the program would be...

```
source string = Kayonara
target string = Sayonara
```

Note that having copied the entire source string into the target string, it is necessary to place a '\0' into the target string, to mark its end.

If you look at the prototype of strcpy() standard library function, it looks like this...

```
strcpy( char *t, const char *s );
```

We didn't use the keyword const in our version of xstrcpy( ) and still our function worked correctly. So what is the need of the const qualifier?

What would happen if we add the following line before the while loop in xstrcpy( )?

```
*s = '\0';
```

This would change the source string to "Kayonara". We can ensure that the source string doesn't change even accidentally in xstrcpy( ) by changing the definition as follows:

```
void xstrcpy ( char *t, const char *s )
{
/* copying code */
}
```

By declaring char *s as const, we are declaring that the source string should remain constant (should not change). It also reminds anybody reading the program listing that the variable is not intended to change.

## strcat()

This function concatenates the source string at the end of the target string. For example, "Bombay" and "Nagpur" on concatenation would result into a string "BombayNagpur". Here is an example of strcat( ) at work.

```
#include <stdio.h>
#include <string.h>
int main( )
{
    char source[ ] = "Folks!" , target[ 30 ] = "Hello" ;
    strcat ( target, source ) ;
    printf ( "source string = %s\n", source ) ;
    printf ( "target string = %s\n", target ) ;
    return 0 ;
}
```

And here is the output...

```
source string = Folks!
target string = HelloFolks!
```

Note that the target string has been made big enough to hold the final string. I leave it to you to develop your own xstrcat( ) on lines of xstrlen( ) and xstrcpy( ).

## strcmp()

This function compares two strings to find out whether they are same or different. The two strings are compared character-by-character until there is a mismatch or we reach end of both strings, whichever occurs first. If the two strings are identical, strcmp( ) returns a value zero. If they're not, it returns the numeric difference between the ASCII values of the first non-matching pair of characters. Here is a program which puts strcmp( ) in action.

```
#include <stdio.h>
#include <string.h>
main()
{
    ...
    printf(...)
    return 0;
}
```

And here is the output...

```
0 -4 32
```

In the first call to strcmp(), the two strings are identical—"Jerry" and "Jerry"—and the value returned by strcmp() is zero. In the second call, the first character of "Jerry" doesn't match with the first character of "Ferry" and the result is 4, which is the numeric difference between ASCII value of 'J' and ASCII value of 'F'. In the third call to strcmp(), "Jerry" doesn't match with "Jerry boy", because the null character at the end of "Jerry" doesn't match the blank in "Jerry boy". The value returned is -32, which is the value of null character minus the ASCII value of space, i.e., '\0' minus ' ', which is equal to -32.

The exact value of mismatch rarely concerns us. All that we usually want to know is whether or not the first string is alphabetically before the second string. If it is, a negative value is returned; if it isn't, a positive value is returned. Try to implement this logic in a user-defined function xstrcmp().

![](img/b89c7894022dcee44acd869c71d258b6_283_0.png)

## Problem 15.1

Write a program that extracts part of the given string from the specified position. For example, if the string is "Working with strings is fun", then if from position 3, 4 characters are to be extracted then the program should return string as "king".

### Program

```
/* To extract a substring from a string */
/* #include <stdio.h> */
#include <stdio.h>
/* #include <string.h> */
#include <string.h>
int main( )
{
    char str[ 20 ], news[ 20 ] ;
    char *s, *t ;
    int pos, n, i ;
    printf( "\nEnter a string: " ) ;
    scanf( "%s", str ) ;
    printf( "Enter position and no. of characters to extract: " ) ;
    scanf( "%d %d", &pos, &n ) ;
    s = str ;
    t = news ;
    if ( pos < 0 || pos > strlen( str ) )
    {
        printf( "Improper position value" ) ;
        exit( 1 ) ;
    }
    if ( n < 0 )
        n = 0 ;
    if ( n > strlen( str ) )
        n = n - strlen( str ) - 1 ;
    for ( i = 0 ; i < n ; i++ )
    {
        *t = *s ;
        s++ ;
        t++ ;
    }
    *t = '\0' ;
    printf( "The substring is: %s\n", news ) ;
    return 0 ;
}
```

### Output

Enter a string: Nagpur
Enter position and no. of characters to extract: 3 10
The substring is: pur

## Problem 15.2

Write a program that converts a string like "124" to an integer 124.

### Program

```
/* To convert a string to an integer */
/* #include <stdio.h> */
int main( )
{
    char str[ 6 ] ;
    int num = 0, i ;
    printf( "Enter a string containing a number: " ) ;
    scanf( " %s", str ) ;
    for ( i = 0 ; str [ i ] != '\0' ; ++i )
    {
        if ( str [ i ] >= 48 && str [ i ] <= 57 )
            num = num * 10 + ( str [ i ] - 48 ) ;
        else
        {
            printf( "Not a valid string\n" ) ;
            return 1 ;
        }
    }
    printf( "The number is: %d\n", num ) ;
    return 0 ;
}
```

### Output

Enter a string containing a number: 237
The number is: 237

## Problem 15.3

Write a program that generates and prints the Fibonacci words of order
0 through 5. If f(0) = "a", f(1) = "b", f(2) = "ba", f(3) = "bab", f(4) =
"babba", etc.

### Program

```
/* Generate Fibonacci words of order 0 through 5 */
#include <stdio.h>
#include <string.h>
int main( )
{
    char str[ 50 ] ;
    char lastbutoneterm[ 50 ] = "A" ;
    char lastterm[ 50 ] = "B" ;
    int i ;
    for ( i = 1 ; i <= 5 ; i++ )
    {
        strcpy ( str, lastterm ) ;
        strcat ( str, lastbutoneterm ) ;
        printf ( "%s\n", str ) ;
        strcpy ( lastbutoneterm, lastterm ) ;
        strcpy ( lastterm, str ) ;
    }
    return 0 ;
}
```

### Output

BA
BAB
BABB
BABBAB
BABBABABBABBA

![](img/b89c7894022dcee44acd869c71d258b6_286_0.png)

### [A] What will be the output of the following programs:

```
(a) # include <stdio.h>
int main( )
{
    char c[2] = "A" ;
    printf ( "%c\n", c[0] ) ;
    printf ( "%s\n", c ) ;
```
