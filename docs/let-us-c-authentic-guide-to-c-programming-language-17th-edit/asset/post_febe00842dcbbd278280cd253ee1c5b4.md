
return 0 ;
}

```c
#include <stdio.h>
int main()
{
    char s[] = "Get organized! Learn C!!" ;
    printf ( "%s\n", &s[ 2 ] ) ;
    printf ( "%s\n", s ) ;
    printf ( "%s\n", &s ) ;
    printf ( "%c\n", s[ 2 ] ) ;
    return 0 ;
}
```

```c
#include <stdio.h>
int main()
{
    char s[] = "No two viruses work similarly" ;
    int i = 0 ;
    while ( s[ i ] != 0 )
    {
        printf ( " %c %c\n", s[ i ], *( s + i ) ) ;
        printf ( " %c %c\n", i[ s ], *( i + s ) ) ;
        i++ ;
    }
    return 0 ;
}
```

```c
#include <stdio.h>
int main()
{
    char str1[] = { 'H', 'e', 'l', 'l', 'o', '\0' } ;
    char str2[] = "Hello" ;
    printf ( "%s\n", str1 ) ;
    printf ( "%s\n", str2 ) ;
    return 0 ;
}
```

```c
#include <stdio.h>
int main( )
{
    printf ( 5 + "Good Morning " ) ;
    printf ( "%c\n", "abcdefgh"[ 4 ] ) ;
}
```

return 0 ;
}

```c
#include <stdio.h>
int main()
{
printf ( "%d %d %d\n", sizeof ( '3' ), sizeof ( "3" ), sizeof ( 3 ) ) ;
return 0 ;
}
```

### [B] Fill in the blanks:

- (a) "A" is a ________ whereas 'A' is a ________.
- (b) A string is terminated by a ________ character.
- (c) The array char name[ 10 ] can consist of a maximum of ________ characters.
- (d) The array elements are always stored in ________ memory locations.

### [C] Attempt the following questions:

(a) If the string, "Alice in wonder land" is fed to the following scanf( ) statement, what will be the contents of the arrays str1, str2, str3 and str4?
scanf ( "%s%s%s%s", str1, str2, str3, str4 ) ;

(b) To uniquely identify a book a 10-digit ISBN (International Standard Book Number) is used. The rightmost digit is a checksum digit. This digit is determined from the other 9 digits using the condition that d1 + 2d2 + 3d3 + ... + 10d10 must be a multiple of 11 (where di denotes the ith digit from the right). The checksum digit d1 can be any value from 0 to 10: the ISBN convention is to use the value X to denote 10. Write a program that receives a 10-digit integer, computes the checksum, and reports whether the ISBN number is correct or not.

(c) A Credit Card number is usually a 16-digit number. A valid Credit Card number would satisfy a rule explained below with the help of a dummy Credit Card number—4567 1234 5678 9129. Start with the rightmost - 1 digit and multiply every other digit by 2.

```
4 5 6 7 1 2 3 4 5 6 7 8 9 1 2 9
8 12 2 6 10 14 18 4
```

Then subtract 9 from any number larger than 10. Thus we get:

```
8 3 2 6 1 5 9 4
```

Add them all up to get 38.

Add all the other digits (5, 7, 2, 4, 6, 8, 1, 9) to get 42.

Sum of 38 and 42 is 80. Since 80 is divisible by 10, the Credit Card number is valid.

Write a program that receives a Credit Card number and checks using the above rule whether the Credit Card number is valid.

![](img/b89c7894022dcee44acd869c71d258b6_289_0.png)

- Strings are character arrays ending with '\0'. '\0' is called String Terminator
- Other arrays do not end with '\0'
- ASCII Values : '0' = 48 '\0' = 0
- Ways to output strings :
  - char name[] = "Sanjay";
  - printf ("%s\n", name);
  - puts ( name );
- Ways to input strings :
  - char name[ 30 ];
  - scanf ( "%s", name );
  - gets ( name );
- To receive multiword strings :
  - scanf ( "%[^\n]s", name ); /* ^ means from beginning, \n means up to end */
  - gets ( name );
- Prefer scanf() for receiving name of city, gets() for receiving name and surname
- 3 = integer   3.0 = double

- '3' = character   "3" = string ending with '\0'
- Standard way of processing a string :
  ```c
  char str[] = "Blah blah blah" ; char *p ;
  p = str ;
  while ( *p != '\0' )
  {
      /* process current character given by *p */
      p++ ;
  }
  ```
- printf( "Hello") ; - passes base address of string to printf( )
- Useful string functions :
  - int l = strlen ( str ) ; /* returns length of string str */
  - strcpy ( target, source ) ; /* copies source string to target string*/
  - strcat ( target, source ) ; /* appends source at the end of target*/
  - int l = strcmp ( str1, str2 ) ; /* returns 0 if strings are equal,
                                      nonzero if they are unequal */
  - strupr ( str ) ; /* converts string str to uppercase */
  - strlwr ( str ) ; /* converts string str to lowercase */
  - toupper ( ch ) ; /* converts character ch to uppercase */
  - tolower ( ch ) ; /* converts character ch to lowercase */
- #include <string.h> for prototypes of library string functions
- char p[] = "Nagpur" ;
  p is a constant pointer to string
  p cannot be changed
  Nagpur can be changed
- char *p = "Nagpur" ;
  p is a pointer to a constant string
  p can be changed
  Nagpur cannot be changed

## 16

## Handling Multiple Strings

![](img/b89c7894022dcee44acd869c71d258b6_291_0.png)

> “More Puppets, More Strings...”

Instead of creating several arrays of integers, create a 2D array of integers. Instead of creating several arrays of characters, create a 2D array of characters. Well, don’t. Why? Read on, this chapter provides the answer...

### C Contents

- 2-D Array of Characters
- Array of Pointers to Strings
- Limitation of Array of Pointers to Strings
- Programs
- Exercises
- KanNotes

In the last chapter, we learnt how to deal with individual strings. But often we are required to deal with a set of strings rather than an isolated string. This chapter discusses how such situations can be handled effectively.

### 2-D Array of Characters

In Chapter 14 we saw several examples of 2-D integer arrays. Let's now look at a similar entity, but one dealing with characters. Our example program asks you to type your name. When you do so, it checks your name against a master list to see if you are worthy of entry to the palace. Here's the program...

```c
#include <stdio.h>
#include <string.h>
int main( )
{
    char masterlist[ 6 ][ 20 ] = {
        "akshay", "parag", "raman",
        "srinivas", "gopal", "rajesh"
    };

    int i ;
    char yourname[ 20 ] ;
    printf ( "Enter your name " ) ;
    scanf ( "%s", yourname ) ;
    for ( i = 0 ; i <= 5 ; i++ )
    {
        if ( strcmp ( &masterlist[ i ][ 0 ], yourname ) == 0 )
        {
            printf ( "Welcome, you can enter the palace\n" ) ;
            return 0 ;
        }
    }

    printf ( "Sorry, you are a trespasser" ) ;
    return 0 ;
}
```

And here is the output for two sample runs of this program...

```
Enter your name dinesh
Sorry, you are a trespasser
Enter your name raman
Welcome, you can enter the palace
```

Notice how the two-dimensional character array has been initialized. The first subscript gives the number of names in the array, while the second subscript gives the length of each item in the array.

Instead of initializing names, had these names been supplied from the keyboard, the program segment would have looked like this...

```
for ( i = 0 ; i <= 5 ; i++ )
    scanf ( "%s", &masterlist[i][ 0 ] ) ;
```

While comparing the strings using strcmp( ), the addresses of the strings are being passed to it. If the two strings match, strcmp( ) would return a value 0, otherwise it would return a non-zero value.

The names would be stored in the memory as shown in Figure 16.1. Note that each string ends with a '\0'. The arrangement, as you can appreciate, is similar to that of a 2-D numeric array.

![](img/b89c7894022dcee44acd869c71d258b6_294_0.png)

Figure 16.1

Here, 65454, 65474, etc., are the base addresses of successive names. As seen in Figure 16.1 some of the names do not occupy all the bytes reserved for them. For example, even though 20 bytes are reserved for storing the name "akshay", it occupies only 7 bytes. Thus, 13 bytes go to waste. Similarly, for each name, there is some amount of wastage. This can be avoided using an 'array of pointers to strings'.

### Array of Pointers to Strings

As we know, a pointer variable always contains an address. Therefore, if we construct an array of pointers, it would contain a number of addresses. Following code snippet shows how names can be stored using an array of pointers.
