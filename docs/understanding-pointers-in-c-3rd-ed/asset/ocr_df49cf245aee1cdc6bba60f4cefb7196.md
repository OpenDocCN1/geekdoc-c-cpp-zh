# Pointer to an Array

The way we can have a pointer to an integer, or a pointer to a float, can we also have a pointer to an array? The answer is yes. Declaration of a pointer to an array, however, is a little clumsy. For example, the declaration int (*q)[4] means that q is a pointer to an array of 4 integers. Let us use this pointer to an array in a program. Here it is...

```
/* Program 24' */
main( )
{
    int a[][4] = {
        5, 7, 5, 9,
        4, 6, 3, 1,
        2, 9, 0, 6
    };
    int *p ;
    int (*q)[4] ;
    p = ( int * ) a ;
    q = a ;
    printf ( "\n%u %u", p, q ) ;
    p++ ;
    q++ ;
    printf ( "\n%u %u", p, q ) ;
}
```

And here is the output...

65500 65500
65502 65508

To begin with both p and q contain the same address 65500. However, p is an integer pointer, whereas q is a pointer to an array of 4 integers. Hence on incrementing p it points to the next integer,

whereas, q starts pointing to the next 1-D array of 4 integers. Pointer to an array is very useful while passing a 2-D array to a function, as we would see in the next section.

# Passing 2-D Array to a Function

There are three ways in which we can pass a 2-D array to a function. These are illustrated in the following program.

```
/* Program 25' */
/* Three ways of accessing a 2-D array */
#include <alloc.h>
main( )
{
    int a[3][4] = {
        1, 2, 3, 4,
        5, 6, 7, 8,
        9, 0, 1, 6
    };
    clrscr( ) ;
    display ( a, 3, 4 ) ;
    show ( a, 3, 4 ) ;
    print ( a, 3, 4 ) ;
}
display ( int *q, int row, int col )
{
    int i, j ;
    for ( i = 0 ; i < row ; i++ )
    {
        for ( j = 0 ; j < col ; j++ )
            printf ( "%d ", *( q + i * col + j ) ) ;
    }
    printf ( "\n" );
}
```