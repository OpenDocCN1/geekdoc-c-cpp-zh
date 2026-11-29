
## Pointers and Strings

Suppose we wish to store "Hello". We may either store it in a string or we may ask the C compiler to store it at some location in memory and assign the address of the string in a char pointer. This is shown below:

```c
char str[] = "Hello";
char *p = "Hello";
```

There is a subtle difference in usage of these two forms. For example, we cannot assign a string to another, whereas, we can assign a char pointer to another char pointer. This is shown in the following program.

```c
/* Program 39 */
main()
{
 char str1[] = "Hello";
 char str2[10];
 char *s = "Good Morning";
 char *q;
 str2 = str1 ; /* error */
 q = s ; /* works */
}
```

Also, once a string has been defined it cannot be initialised to another set of characters. Unlike strings, such an operation is perfectly valid with char pointers.

```c
/* Program 40 */
main()
{
 char str1[] = "Hello";
 char *p = "Hello";
 str1 = "Bye" ; /* error */
 p = "Bye" ; /* works */
}
```

## The const Qualifier

The keyword **const** (for constant), if present, precedes the type of a variable. It specifies that the value of the variable will not change throughout the program. Any attempt to alter the value of the variable defined with this qualifier will result into an error message from compiler. **const** is usually used to replace #defined constants.

**const** qualifier ensures that your program does not inadvertently alter a variable that you intended to be a constant. It also reminds anybody reading the program listing that the variable is not intended to change. Variables with this qualifier are often named in all uppercase, as a reminder that they are constants. The following program shows the usage of **const**.

```c
/* Program 41 */
main()
{
 float r, a;
 const float PI = 3.14 ;
 printf ( "\nEnter radius: " );
 scanf ( "%f", &r );
 a = PI * r * r ;
 printf ( "Area of circle = %f", a );
}
```

const is a better idea as compared to #define because its scope of operation can be controlled by placing it appropriately either inside a function or outside all functions. If a const is placed inside a function its effect would be localised to that function, whereas, if it is placed outside all functions then its effect would be global. We cannot exercise such finer control while using a #define.

## const Pointers

Look at the following program:

```c
/* Program 42 */
main( )
{
    char str1[] = "Nagpur" ;
    char str2[10] ;

    xstrcpy ( str2, str1 ) ;
    printf ( "\n%s", str2 ) ;
}
xstrcpy ( char *t, char *s )
{
    while ( *t != '\0' )
    {
        *t = *s ;
        t++ ;
        s++ ;
    }
    *t = '\0' ;
}
```

This program simply copies the contents of str1[ ] into str2[ ] using the function xstrcpy( ). What would happen if we add the following lines beyond the last statement of xstrcpy( )?

```c
s = s - 6 ;
```

```c
*s = 'K' ;
```

This would change the source string to "Kagpur". Can we not ensure that the source string doesn't change even accidentally in xstrcpy( )? We can, by changing the prototype of the function to

```c
void xstrcpy ( char*, const char* ) ;
```

Correspondingly the definition would change to:

```c
void xstrcpy ( char *t, const char* s )
{
    /* code */
}
```

The following code fragment would help you to fix your ideas about const further.

```c
char *p = "Hello" ; /* pointer is variable, so is string */
*p = 'M' ; /* works */
p = "Bye" ; /* works */
```

```c
const char *q = "Hello" ; /* string is constant pointer is not */
*q = 'M' ; /* error */
q = "Bye" ; /* works */
```

```c
char const *s = "Hello" ; /* string is constant pointer is not */
*s = 'M' ; /* error */
s = "Bye" ; /* works */
```

```c
char * const t = "Hello" ; /* pointer is constant string is not */
*t = 'M' ; /* works */
t = "Bye" ; /* error */
```

```c
const char * const u = "Hello" ; /* string is constant, so is pointer */
*u = 'M' ; /* error */
u = "Bye" ; /* error */
```

## Returning const Values

A function can return a pointer to a constant string as shown below.

```c
/* Program 43 */
main( )
{
    const char *fun( ) ;
    const char *p ;

    p = fun( ) ;
    *p = 'A' ; /* error */
    printf ( "\n%s", p ) ;
}

const char * fun( )
{
    return "Rain" ;
}
```

Here since the function fun( ) is returning a constant string, we cannot use the pointer p to modify it. Not only this, the following operations too would be invalid:

- (a) main( ) cannot assign the return value to a pointer to a non-const string.
- (b) main( ) cannot pass the return value to a function that is expecting a pointer to a non-const string.

## Two Dimensional Array of Characters

In the previous chapter we saw several examples of 2-D numeric arrays. Let's now look at a similar phenomenon, but one dealing with characters. The best way to understand this concept is through a program. Our example program asks you to type your name. When you do so, it checks your name against a master list to see if you are worthy of entry to the palace. Here's the program...

```c
/* Program 44 */
#include <string.h>
#define FOUND 1
#define NOTFOUND 0
main( )
{
    char masterlist[6][10] = {
        "akshay",
        "parag",
        "raman",
        "srinivas",
        "gopal",
        "rajesh"
    };

    int i, flag, a ;
    char yourname[10] ;

    printf ( "\nEnter your name : " ) ;
    scanf ( "%s", yourname ) ;

    flag = NOTFOUND ;
    for ( i = 0 ; i < 5 ; i++ )
    {
        a = strcmp ( &masterlist[i][0], yourname ) ;
        if ( a == 0 )
        {
            printf ( "Welcome, you can enter the palace" ) ;
            flag = FOUND ;
            break ;
        }
    }
    if ( flag == NOTFOUND )
        printf ( "Sorry, you are a trespasser" ) ;
}
```

And here is the output for two sample runs of this program...

```
Enter your name: dinesh
Sorry, you are a trespasser
Enter your name: raman
Welcome, you can enter the palace
```

Notice how the two-dimensional character array has been initialised. The order of the subscripts in the array declaration is important. The first subscript gives the number of names in the array, while the second subscript gives the length of each item in the array.

Instead of initialising names, had these names been supplied from the keyboard, the program segment would look like this...

```c
for ( i = 0 ; i <= 5 ; ++i )
    scanf ( "%s", &masterlist[i][0] ) ;
```

While comparing the strings through strcmp( ), note that the addresses of the strings are being passed to strcmp( ). As seen in the last section, if the two strings match, strcmp( ) would return a value 0, otherwise it would return a non-zero value.

The variable flag is used to keep a record of whether the control did reach inside the if or not. To begin with, we set this flag to NOTFOUND. Later through the loop if the names match this flag is set to FOUND. When the control reaches beyond the for loop, if flag is still set to NOTFOUND, it means none of the names in the masterlist[ ][ ] matched with the one supplied from the keyboard.

The names would be stored in memory as shown in Figure 3.2. Note that each string ends with a '\0'. The arrangement as you can appreciate is similar to that of a two-dimensional numeric array.

| akshay\0 | parag\0 | raman\0 | srinivas\0 | gopal\0 | rajesh\0 |
|---|---|---|---|---|---|
| 1001 | 1011 | 1021 | 1031 | 1041 | 1051 |

Figure 3.2

Here, 1001, 1011, 1021, etc. are the base addresses of successive names. As seen from the above figure, some of the names do not occupy all the bytes reserved for them. For example, even though 10 bytes are reserved for storing the name "akshay", it occupies only 7 bytes. Thus, 3 bytes go waste. Similarly, for each name there is some amount of wastage. In fact, more the number of names, more would be the wastage. Can this not be avoided? Yes, it can be... by using a data type called an array of pointers to strings, which is our next topic of discussion.

## Array of Pointers to Strings

As we know, a pointer variable always contains an address. Therefore, if we construct an array of pointers it would contain a number of addresses. Let us see how the names in the earlier example can be stored in the array of pointers.

```c
char *names[] = {
    "akshay",
    "parag",
    "raman",
    "srinivas",
    "gopal",
    "rajesh"
};
```
