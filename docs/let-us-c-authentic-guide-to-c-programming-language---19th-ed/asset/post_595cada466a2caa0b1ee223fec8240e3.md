
| Function | Use |
| :--- | :--- |
| strlen | Finds length of a string |
| strlwr | Converts a string to lowercase |
| strupr | Converts a string to uppercase |
| strcat | Appends a string at the end of another |
| strncat | Appends first n characters of a string at the end of another |
| strcpy | Copies a string into another |
| strncpy | Copies first n characters of a string into another |
| strcmp | Compares two strings |
| strncmp | Compares first n characters of two strings |
| strcmpi | Compares two strings by ignoring the case |
| stricmp | Compares two strings without regard to case (identical to strcmpi) |
| strnicmp | Compares first n characters of two strings without regard to case |
| strdup | Duplicates a string |
| strchr | Finds first occurrence of a given character in a string |
| strrchr | Finds last occurrence of a given character in a string |
| strstr | Finds first occurrence of a given string in another string |
| strset | Sets all characters of string to a given character |
| strnset | Sets first n characters of a string to a given character |
| strrev | Reverses string |

Figure 15.2 Standard library string functions.

From the list given in Figure 15.2, we shall discuss functions strlen(), strcpy(), strcat() and strcmpi(), since these are very commonly used. This will also illustrate how the library functions in general handle strings. Let us study these functions one by one.

## strlen()

This function counts the number of characters present in a string. Its usage is illustrated in the following program:

```
# include <stdio.h>
# include <string.h>
int main( )
{
    char arr[] = "Bamboozled" ;
    int len1, len2 ;
    len1 = strlen ( arr );
    len2 = strlen ( "Humpty Dumpty" ) ;
    printf ( "string = %s length = %d\n", arr, len1 ) ;
    printf ( "string = %s length = %d\n", "Humpty Dumpty", len2 ) ;
    return 0 ;
}
```

The output would be...

```
string = Bamboozled length = 10
string = Humpty Dumpty length = 13
```

Note that, while calling the function strlen(), we are passing the base address of the string. This function returns the length of the string. While calculating the length, it doesn't count '\0'.

Can we not write a function xstrlen(), which imitates the standard library function strlen()? Let us give it a try...

```
/* A look-alike of the function strlen() */
# include <stdio.h>
int xstrlen ( char * );
int main( )
{
    char arr[] = "Bamboozled" ;
    int len1, len2 ;
    len1 = xstrlen ( arr ) ;
    len2 = xstrlen ( "Humpty Dumpty" ) ;
    printf ( "string = %s length = %d\n", arr, len1 ) ;
    printf ( "string = %s length = %d\n", "Humpty Dumpty", len2 ) ;
    return 0 ;
}
int xstrlen ( char *s )
{
    int length = 0 ;
    while ( *s != '\0' )
    {
        length++ ;
        s++ ;
    }
    return ( length ) ;
}
```

The output would be...

```
string = Bamboozled length = 10
string = Humpty Dumpty length = 13
```

The function xstrlen( ) is fairly simple. All that it does is, it keeps counting the characters till it reaches the end of the string, i.e. up to '\0'.

## strcpy( )

This function copies the contents of one string into another. The base addresses of the target and source strings should be supplied to this function. Here is an example of strcpy( ) in action...

```
# include <stdio.h>
# include <string.h>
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

On supplying the base addresses, strcpy( ) goes on copying the characters in source string into the target string till it encounters the end of source string ('\0'). It is our responsibility to see to it that the target string's dimension is big enough to hold the string being copied into it. Thus, a string gets copied into another, piece-meal, character-by-character. There is no short-cut for this. Let us now attempt to mimic strcpy( ) via our own string copy function, which we will call xstrcpy( ).

```
# include <stdio.h>
void xstrcpy( char * , char * ) ;
int main( )
{
    char source[ ] = "Sayonara", target[ 20 ] ;
    xstrcpy( target, source ) ;
    printf ( "source string = %s\n", source ) ;
    printf ( "target string = %s\n", target ) ;
    return 0 ;
}
void xstrcpy ( char *t, char *s )
{
    while ( *s != '\0' )
    {
        *t = *s ; s++ ; t++ ;
    }
    *t = '\0' ;
}
```

The output of the program would be...

```
source string = Sayonara
target string = Sayonara
```

Note that having copied all the elements of source string into the target string, it is necessary to place a '\0' into the target string, to mark its end.

If you look at the prototype of strcpy() standard library function, it looks like this...

```
strcpy ( char *t, const char *s );
```

We didn't use the keyword const in our version of xstrcpy() and still our function worked correctly. So, what is the need of the const qualifier?

What would happen if we add the following line before the while loop in xstrcpy() ?

```
*s = 'K' ;
```

This would change the source string to "Kayonara". We can ensure that the source string doesn't change even accidentally in xstrcpy() by changing the definition as follows:

```
void xstrcpy ( char *t, const char *s )
{
/* copying code */
}
```

By declaring char *s as const, we are declaring that the source string should remain constant (should not change). It also reminds anybody reading the program listing that the variable is not intended to change.

## strcat( )

This function concatenates the source string at the end of the target string. For example, “Bombay” and “Nagpur” on concatenation would result in a string “BombayNagpur”. Here is an example of strcat( ) at work.

```
# include <stdio.h>
# include <string.h>
int main( )
{
    char source[ ] = "Folks!", target[ 30 ] = "Hello" ;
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

## strcmp( )

This function compares two strings to find out whether they are same or different. The two strings are compared character-by-character until there is a mismatch or we reach end of any string, whichever occurs first. If the two strings are identical, strcmp( ) returns a value 0. If they're not, it returns the numeric difference between the ASCII values of the first non-matching pair of characters. Here is a program which puts strcmp( ) in action.

```
# include <stdio.h>
# include <string.h>

int main()
{
   char string1[] = "Jerry", string2[] = "Ferry" ;
   int i, j, k ;
   i = strcmp ( string1, "Jerry" ) ;
   j = strcmp ( string1, string2 ) ;
   k = strcmp ( string1, "Jerry boy" ) ;
   printf ( "%d %d %d\n", i, j, k ) ;
   return 0 ;
}
```

And here is the output...

```
0 4 -32
```

In the first call to strcmp( ), the two strings are identical—"Jerry" and "Jerry"—hence the value returned by strcmp( ) is zero. In the second call, the first character of "Jerry" doesn't match with the first character of "Ferry" and the result is 4, which is the numeric difference between ASCII value of 'J' and ASCII value of 'F'. In the third call to strcmp( ), "Jerry" doesn't match with "Jerry boy", because the null character at the end of "Jerry" doesn't match with the blank in "Jerry boy". The value returned is -32, which is ASCII value of null character minus ASCII value of space, i.e., '\0' minus ' ', which is equal to -32.

The exact value of mismatch rarely concerns us. All that we usually want to know is whether or not the first string is alphabetically before the second string. If it is, a negative value is returned; if it isn't, a positive value is returned. Try to implement this logic in a user-defined function xstrcmp( ).

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_282_0.png)

## Problem 15.1

Write a program that extracts part of the given string from the specified position. For example, if from the string "Working with strings is fun", starting from position 3, 4 characters are extracted then it should return "king".
