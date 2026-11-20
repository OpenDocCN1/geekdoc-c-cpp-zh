
In this declaration, names[] is an array of pointers. It contains base addresses of different names. This is depicted in Figure 16.2.

![](img/b89c7894022dcee44acd869c71d258b6_295_0.png)

Figure 16.2

In 2-D array of characters, the strings occupied 120 bytes. As against this, in array of pointers, the strings occupy only 41 bytes and the array occupies 24 bytes—a total of 65 bytes. Thus there is a net saving of 55 bytes. A substantial saving, you would agree.

Another advantage of use of array of pointers to store strings is it permits easy manipulation of the strings. This is shown by the following programs. The first one uses a 2-D array of characters to store the names, whereas the second uses an array of pointers to strings. The purpose of both the programs is very simple. We want to exchange the position of the names “raman” and “srinivas”.

```c
/* Exchanging names using & Array of pointers */
#include <stdio.h>
main( )
{
   char *names[ ] = { "akshay", "parag", "raman",
                      "srinivas", "gopal", "rajesh" };
   int i ;
   char t ;
   printf ( "Original: %s %s\n", &names[ 2 ][ 0 ], &names[ 3 ][ 0 ] ) ;
   for ( i = 0 ; i <= 19 ; i++ )
   {
       t = names[ 2 ][ i ] ;
       names[ 2 ][ i ] = names[ 3 ][ i ] ;
       names[ 3 ][ i ] = t ;
   }
   printf ( "New: %s %s\n", &names[ 2 ][ 0 ], &names[ 3 ][ 0 ] ) ;
   return 0 ;
}
```

And here is the output...

Original: raman srinivas
New: srinivas raman

Note that in this program to exchange the names, we are required to exchange corresponding characters of the two names. In effect, 20 exchanges are needed to interchange two names.

Let us see, if the number of exchanges can be reduced by using an array of pointers to strings. Here is the program...

```c
#include <stdio.h>
int main( )
{
    char *names[ ] = {
        "akshay", "parag", "raman",
        "srinivas", "gopal", "rajesh"
    };
    char *temp ;
    printf ( "Original: %s %s\n", names[ 2 ], names[ 3 ] ) ;
    temp = names[ 2 ] ;
    names[ 2 ] = names[ 3 ] ;
    names[ 3 ] = temp ;
    printf ( "New: %s %s\n", names[ 2 ], names[ 3 ] ) ;
    return 0 ;
}
```

And here is the output...

Original: raman srinivas
New: srinivas raman

The output is same as the earlier program. In this program to exchange the names we have just exchanged their addresses stored in the array of pointers. Thus, by effecting just one exchange, we are able to interchange names. This makes handling strings very convenient.

Thus, from the point of view of efficient memory usage and ease of programming, an array of pointers to strings definitely scores over a 2-D character array.

## Limitation of Array of Pointers to Strings

To set up strings in a 2-D array of characters, we can either initialize it while declaring it, or receive the strings using scanf( ) function. Unlike this, while using an array of pointers to strings we can only initialize it during declaration. Thus, the following code would never work:

```c
char *name[ 6 ] ;
scanf( "%s", name[ 0 ] );
```

Here while declaring the array it contains garbage addresses. And it would be incorrect to send one of these garbage addresses to scanf( ).

To overcome this difficulty we should first use scanf( ) to receive a name in a string. Then using malloc( ) allocate the space needed to accommodate the name and then copy the name into this space. This is shown below.

```c
char *name[ 6 ], *str[ 50 ] ;
int i = 0 ;
char *p ;
scanf( "%s", str ) ;
while ( strcmp( str, "\0" ) )
{
    len = strlen( str ) ;
    p = ( char * ) malloc( len + 1 ) ;   /* +1 for accommodating '\0' */
    strcpy( p, str ) ;
    name[ i++ ] = p ;
}
```

malloc( ) is a standard library function to allocate space in memory. We have to pass the number of bytes to be allocated to malloc( ). It returns the base address of the chunk of memory that it allocates. The returned address is of the type void *. A void * means a pointer which is a legal address but it is not address of a char, or address of an int, or address of any other datatype. Hence it has been converted into char * using a C language feature called typecasting. Typecasting will be discussed in detail in Chapter 22. The prototype of malloc( ) has been declared in the header file 'stdlib.h'.

But why didn't we use array to allocate memory? That's because with arrays we have to commit to the size of the array at the time of writing the program. Moreover, there is no way to increase or decrease the array size during execution of the program. In other words, when we use arrays, static memory allocation takes place. Unlike this, using malloc( ), we can allocate memory dynamically, during execution. The argument that we pass to malloc( ) can be a variable whose value can change during execution.

This solution suffers in performance because we need to allocate memory and then do the copying of string for each name received through the keyboard.

![](img/b89c7894022dcee44acd869c71d258b6_298_0.png)

## Problem 16.1

Write a program to store a few strings using an array of pointers to strings. Receive a string and check if it is present in the array.

### Program

```c
/* Search a string in an array */
#include <stdio.h>
#include <string.h>
int main( )
{
    char *str[ ] = {
        "We will teach you how to...",
        "Move a mountain", "Level a building",
        "Erase the past", "Make a million",
        "...all through C!"
    };
    char str1[ 20 ], *p ;
    int i ;
    printf( "\nEnter string to be searched: " ) ;
    scanf ( "%s", str1 );
    p = NULL ;
    for ( i = 0 ; i < 6 ; i++ )
    {
        if ( strcmp ( str1, str[i] ) == 0 )
        {
            p = str[i];
            break ;
        }
    }
    if ( p != NULL )
    {
        printf ( "%s found in the array", str1 );
        return 0 ;
    }
    printf ( "%s not found in the array", str1 );
    return 0 ;
}
```

### Output

Enter string to be searched: Million
Million not found in the array

## Problem 16.2

Write a program to alphabetically sort a set of names stored using an array of pointers to strings.

### Program

```c
/* Sort strings alphabetically */
#include <stdio.h>
#include <string.h>
int main()
{
    char *str[] = {
        "Rajesh", "Ashish", "Milind",
        "Pushkar", "Akash"
    };
    char *t ;
    int i, j ;
    for ( i = 0 ; i < 5 ; i++ )
    {
        for ( j = i + 1 ; j < 5 ; j++ )
        {
            if ( strcmp ( str[i], str[j] ) > 0 )
            {
                t = str[i];
                str[i] = str[j];
                str[j] = t;
            }
        }
    }
    for ( i = 0 ; i < 5 ; i++ )
        printf ( "%s\t", str[i] ) ;
    return 0 ;
}
```

### Output

Akash Ashish Milind Pushkar Rajesh

## Problem 16.3

Write a program to reverse the strings stored in an array of pointers to strings:

### Program

```c
/* Reverse strings stored in an array of pointers */
#include <stdio.h>
#include <string.h>
void xstrrev ( char *ss ) ;
int main( )
{
    char str[][ 35 ] = {
        "To ere is human...",
        "But to really mess things up...",
        "One needs to know C !!"
    } ;
    int i ;
    for ( i = 0 ; i < 2 ; i++ )
    {
        xstrrev ( str[i] ) ;
        printf ( "%s\n", str[i] ) ;
    }
    return 0 ;
}
```

```c
void absorb ( char *t )
{
    int i, j ;
    char *temp ;
    i = strlen ( t ) ;
    temp = t ;
    t = t + i - 1 ;
    for ( i = 0 ; i <= j ; i++ )
    {
        temp = *t ; *t = *j ; *temp ;
        j-- ;
    }
}
```

### Output

...sum of ... of ...
...put ... from ... of ...
...C ... of ... end ...

![](img/b89c7894022dcee44acd869c71d258b6_301_0.png)

## [A] Answer the following questions:

- (a) How many bytes in memory would be occupied by the following array of pointers to strings? How many bytes would be required to store the same strings, if they are stored in a two-dimensional character array?

```c
char *mess[] = {
    "Hammer and tongs", "Tooth and nail",
    "Spit and polish", "You and C"
};
```

- (b) Write a program to delete all vowels from a sentence. Assume that the sentence is not more than 80 characters long.

- (c) Write a program that will read a line and delete from it all occurrences of the word 'the'.

- (d) Write a program that takes a set of names of individuals and abbreviates the first and middle name to their first letter.
