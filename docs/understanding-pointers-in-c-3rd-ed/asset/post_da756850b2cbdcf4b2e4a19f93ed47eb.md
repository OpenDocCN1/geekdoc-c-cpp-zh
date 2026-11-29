
In this declaration names[] is an array of pointers. It contains base addresses of respective names. That is, base addresses of "akshay" is stored in names[0], base addresses of "parag" is stored in names[1] and so on. This is depicted in the following figure.

![](img/6577173eed0a4e69b21775a979fdd704_78_0.png)

In the two-dimensional array of characters, the strings were occupying a total of 60 bytes. As against this by using the array of pointers to strings the same strings can now be stored using only 53 bytes, 41 bytes for the actual strings and 12 bytes for the array of pointers. A substantial saving that goes on increasing with the number of names being stored.

Thus, one reason to store strings in an array of pointers is to make more efficient use of available memory.

Another reason to use array of pointers to store strings is to obtain greater ease in the manipulation of the strings. The following program shows this. The purpose of the program is very simple. We want to exchange the positions of the names "raman" and "srinivas".

```c
/* Program 45 */
main( )
{
    char *names[] = {
        "akshay",
        "parag",
        "raman",
        "srinivas",
        "gopal",
        "rajesh"
    };
    char *temp ;
    printf( "\nOriginal: %s %s", names[2], names[3] ) ;
    temp = names[2] ;
    names[2] = names[3] ;
    names[3] = temp ;
    printf( "\nNew: %s %s", names[2], names[3] ) ;
}
```

And here is the output...

Original: raman srinivas
New: srinivas raman

In this program all that we are required to do is exchange the addresses of the names stored in the array of pointers, rather than the names themselves. Thus, by effecting just one exchange we are able to interchange names. This makes managing strings very convenient.

Thus, from the point of view of efficient memory usage and ease of programming, an array of pointers to strings definitely scores over a two-dimensional character array. That is why, even though in principle strings can be stored and handled through a two-dimensional array of characters, in actual practice it is the array of pointers to strings which is more commonly used.

In Program 45 instead of exchanging the names within main( ) suppose we decide to carry out this exchange through a function swap( ). To this function suppose we pass the addresses given by ( names + 2 ) and ( names + 3 ). These addresses would be collected in two variables, which are pointers to pointers (why?). Using these pointers then the names can be exchanged. This is how the swap( ) function would look like...

```c
swap ( char **s1, char **s2 )
{
    char *t ;
    t = *s1 ;
    *s1 = *s2 ;
    *s2 = t ;
}
```

## Limitation of Array of Pointers to Strings

When we are using a two-dimensional array of characters we are at liberty to either initialise the strings where we are declaring the array, or receive the strings using scanf( ) function. However, when we are using an array of pointers to strings we can initialise the strings at the place where we are declaring the array, but we cannot receive the strings from keyboard using scanf( ). Thus, the following program would never work out.

```c
/* Program 46 */
main( )
{
    char *names[6] ;
    int i ;

    for ( i = 0 ; i < 5 ; i++ )
    {
        printf( "\nEnter name : " ) ;
        scanf( "%s", names[i] ) ;
    }
}
```

The program doesn't work because when we are declaring the array it is containing garbage values. And it would be definitely wrong to send these garbage values to scanf( ) as the addresses where it should keep the strings received from the keyboard.

As a compromise solution we may first allocate space for each name using malloc( ) and then store the address returned by malloc( ) in the array of pointers to strings. This is shown in the following program.

```c
/* Program 47 */
/* Program to overcome limitation of array of pointers to strings */
#include <alloc.h>
#include <string.h>
main( )
{
    char *name[5] ;
    char str[20] ;
    int i ;
    for ( i = 0 ; i < 5 ; i++ )
    {
        printf( "Enter a String : " ) ;
        gets( str ) ;
        name[i] = ( char * ) malloc ( strlen ( str ) ) ;
        strcpy( name[i], str ) ;
    }
    for ( i = 0 ; i < 5 ; i++ )
        printf( "\n%s", name[i] ) ;
}
```

## Solved Problems

- [A] What will be the output of the following programs:

```c
#include <string.h>
main()
{
   char s[] = "Rendezvous !" ;
   printf ( "\n%d", *( s + strlen ( s ) ) );
}
```

### Output

0

### Explanation

No 'Rendezvous !', but a zero is printed out. Mentioning the name of the string gives the base address of the string. The function strlen ( s ) returns the length of the string s[ ], which in this case is 12. In printf( ), using the 'value at address' operator (often called 'contents of' operator), we are trying to print out the contents of the 12th address from the base address of the string. At this address there is a '\0', which is automatically stored to mark the end of the string. The ASCII value of '\0' is 0, which is what is being printed by the printf( ).

```c
main()
{
   printf ( 5 + "Facsimile" ) ;
}
```

### Output

mile

### Explanation

When we pass a string to a function, what gets passed is the base address of the string. In this case what is being passed to printf( ) is the base address plus 5, i.e. address of 'm' in 'facsimile'. printf( ) prints a string starting from the address it receives, up to the end of the string. Hence, in this case 'mile' gets printed.

```c
main()
{
   char ch[20] ;
   int i ;
   for ( i = 0 ; i < 19 ; i++ )
      *( ch + i ) = 67 ;
   *( ch + i ) = '\0' ;
   printf ( "\n%s", ch ) ;
}
```

### Output

CCCCCCCCCCCCCCCCCCCC

### Explanation

Mentioning the name of the array always gives its base address. Therefore ( ch + i ) would give the address of the i th element from the base address, and *( ch + i ) would give the value at this address, i.e. the value of the i th element. Through the 'for' loop we store 67, which is the ASCII value of upper case 'C', in all the locations of the string. Once the control reaches outside the 'for' loop the value of I would be 19, and in the 19th location from the base address we store a '\0' to mark the end of the string. This is essential, as the compiler has no other way of knowing where the string is terminated. In the printf( ) that follows, %s is the format specification for printing a string, and ch gives the base address of the string. Hence starting from the first element, the complete string is printed out.

```c
/* (4) */
main()
{
char str[] = { 48, 48, 48, 48, 48, 48, 48, 48, 48, 48 };
char *s;
int i;
s = str;
for ( i = 0 ; i <= 9 ; i++ )
{
if ( *s )
printf( "%c", *s );
s++;
}
}
```

### Output

0 0 0 0 0 0 0 0 0 0

### Explanation

In all 10 elements of str[ ], an integer, 48 is stored. Wondering whether a char string can hold ints? The answer is yes, as 48 does not get stored literally in the elements. 48 is interpreted as the ASCII value of the character to be stored in the string. The character corresponding to ASCII 48 happens to be 0, which is assigned to all the locations of the string.

s, a character pointer, is assigned the base address of the string str[ ]. Next, in the if condition, the value at address contained in s is checked for truth/falsity. As 0 represents ASCII 48, the condition evaluates to true every time. Irrespective of whether the condition is satisfied or not, s is incremented so that each time it points to the subsequent array element. This entire logic is repeated in the for loop, printing out 10 zeros in the process.

```c
/* (5) */
main()
{
char str1[] = "Hello";
char str2[] = "Hello";
if ( str1 == str2 )
printf( "\nEqual" );
else
printf( "\nUnequal" );
}
```

### Output

Unequal

### Explanation

When we mention the name of the array we get its base address. Since str1 and str2 are two different arrays, their base addresses would always be different. Hence, the condition in if is never going to get satisfied. If we are to compare the contents of two char arrays, we should compare them on a character by character basis or use strcmp( ).

```c
/* (6) */
main()
{
char str10[] = { 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 };
char *s;
int i;
s = str10;
for ( i = 0 ; i < 9 ; i++ )
```
