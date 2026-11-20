

```
int s[4][2] = {
    { 1234, 56 },
    { 1212, 33 },
    { 1434, 80 },
    { 1312, 78 }
};
int i, j;
for (i = 0; i <= 3; i++)
{
    for (j = 0; j <= 1; j++)
    printf( "%d", *( *( s + i ) + j ) );
    printf( "\n" );
}
return 0;
}
```

And here is the output...

```
1234 56
1212 33
1434 80
1312 78
```

## Pointer to an Array

If we can have a pointer to an integer, a pointer to a float, a pointer to a char, then can we not have a pointer to an array? We certainly can. The following program shows how to build and use it:

```
/* Usage of pointer to an array */
#include <stdio.h>
int main( )
{
    int s[4][2] = {
        { 1234, 56 },
        { 1212, 33 },
        { 1434, 80 },
        { 1312, 78 }
    };
    int ( *p )[2] ;
    int i, j, *pint ;
    for ( i = 0 ; i < 4 ; i++ )
    {
        p = &s[ i ] ;
        pint = ( int * ) p ;
        printf( " \n" ) ;
        for ( j = 0 ; j < 2 ; j++ )
            printf( " %d ", *( pint + j ) ) ;
    }
    return 0 ;
}
```

And here is the output...

```
1234 56
1212 33
1434 80
1312 78
```

Here p is a pointer to an array of two integers. Note that the parentheses in the declaration of p are necessary. Absence of them would make p an array of 2 integer pointers. Array of pointers is covered in a later section in this chapter. In the outer for loop, each time we store the address of a new one-dimensional array. Thus first time through this loop, p would contain the address of the zeroth 1-D array. This address is then assigned to an integer pointer pint. Lastly, in the inner for loop using the pointer pint, we have printed the individual elements of the 1-D array to which p is pointing.

But why should we use a pointer to an array to print elements of a 2-D array. Is there any situation where we can appreciate its usage better? The entity pointer to an array is immensely useful when we need to pass a 2-D array to a function. This is discussed in the next section.

## Passing 2-D Array to a Function

There are three ways in which we can pass a 2-D array to a function. These are illustrated in the following program:

```
/* Three ways of accessing a 2-D Array */
#include <stdio.h>
void display ( int *q, int, int ) ;
void show ( int ( *q )[ 4 ], int, int ) ;
void print ( int qt [][ 4 ], int, int );
int main()
{
    int a[ 3 ][ 4 ] = {
        1, 2, 3, 4,
        5, 6, 7, 8,
        9, 0, 1, 6
    };
    display ( a, 3, 4 );
    show ( a, 3, 4 );
    print ( a, 3, 4 );
    return 0 ;
}

void display ( int *q, int row, int col )
{
    int i, j ;
    for ( i = 0 ; i < row ; i++ )
    {
        for ( j = 0 ; j < col ; j++ )
            printf ( "%d ", * ( q + i * col + j ) ) ;
        printf ( "\n" ) ;
    }
    printf ( "\n" ) ;
}

void show ( int ( *q )[ 4 ], int row, int col )
{
    int i, j ;
    int *p ;

    for ( i = 0 ; i < row ; i++ )
    {
        p = q + i ;
        for ( j = 0 ; j < col ; j++ )
            printf ( "%d ", * ( p + j ) ) ;
        printf ( "\n" ) ;
    }
    printf ( "\n" ) ;
}

void print( int q[][4], int row, int col )
{
    int i, j ;

    for( i = 0 ; i < row ; i++ )
    {
        for( j = 0 ; j < col ; j++ )
            printf( "%d", q[i][j] ) ;
        printf( "\n" ) ;
    }
    printf( "\n" ) ;
}
```

And here is the output...

```
1 2 3 4
5 6 7 8
9 0 1 6

1 2 3 4
5 6 7 8
9 0 1 6

1 2 3 4
5 6 7 8
9 0 1 6
```

In the display() function, we have collected the base address of the 2-D array being passed to it in an ordinary int pointer. Then, through the two for loops using the expression * ( q + i * col + j ), we have reached the appropriate element in the array. Suppose i is equal to 2 and j is equal to 3, then we wish to reach the element a[ 2 ][ 3 ]. Let us see whether the expression * ( q + i * col + j ) does give this element or not. Refer Figure 14.4 to understand this.

![](img/ba4d03fb54edbb0717add6d6c33d7c02_305_0.png)

### Figure 14.4

The expression * ( q + i * col + j ) becomes * ( 65502 + 2 * 4 + 3 ). This turns out to be * ( 65502 + 11 ). Since 65502 is the address of an integer, * ( 65502 + 11 ) turns out to be * ( 65546). Value at this address is 6. This is indeed same as a[ 2 ][ 3 ]. A more general formula for accessing each array element would be:

```
* ( base address + row no. * no. of columns + column no. )
```

In the show() function, we have defined q to be a pointer to an array of 4 integers through the declaration:

```
int ( *q )[ 4 ];
```

To begin with, q holds the base address of the zeroth 1-D array, i.e. 65502 ( refer Figure 14.4). This address is then assigned to p, an int pointer, and then using this pointer, all elements of the zeroth 1-D array are accessed. Next time through the loop, when i takes a value 1, the expression q + i fetches the address of the first 1-D array. This is because, q is a pointer to zeroth 1-D array and adding 1 to it would give us the address of the next 1-D array. This address is once again assigned to p, and using it all elements of the next 1-D array are accessed.

In the third function print(), the declaration of q looks like this:

```
int q[ ] [ 4 ];
```

This is same as int ( * q ) [ 4 ], where q is pointer to an array of 4 integers. The only advantage is that, we can now use the more familiar expression q[ i ][ j ] to access array elements. We could have used the same expression in show() as well.

## Array of Pointers

The way there can be an array of ints or an array of floats, similarly, there can be an array of pointers. Since a pointer variable always contains an address, an array of pointers would be nothing but a collection of addresses. The addresses present in the array of pointers can be addresses of isolated variables or addresses of array elements or any other addresses. All rules that apply to an ordinary array apply to the array of pointers as well. I think a program would clarify the concept.

```
#include <stdio.h>
int main()
{
    int *arr[4] ; /\* array of integer pointers \*/
    int i = 31, j = 5, k = 19, l = 71, m ;

    arr[0] = &i ;
    arr[1] = &j ;
    arr[2] = &k ;
    arr[3] = &l ;
    for ( m = 0 ; m <= 3 ; m++ )
        printf ( "%d\n", * ( arr[m] ) ) ;
    return 0 ;
}
```

Figure 14.5 shows the contents and the arrangement of the array of pointers in memory. As you can observe, arr contains addresses of isolated int variables i, j, k and l. The for loop in the program picks up the addresses present in arr and prints the values present at these addresses.

![](img/ba4d03fb54edbb0717add6d6c33d7c02_307_0.png)

### Figure 14.5

An array of pointers can even contain the addresses of other arrays. The following program would justify this:

```
#include <stdio.h>
int main()
{
    static int a[] = {0, 1, 2, 3, 4} ;
    int *p[] = {a, a + 1, a + 2, a + 3, a + 4} ;
    printf( "%u %u %d\n", p, *p, (*p) );
    return 0 ;
}
```

I would leave it for you to figure out the output of this program.

## Three-Dimensional Array

We aren't going to show a programming example that uses a three-dimensional array. This is because, in practice, one rarely uses this array. However, an example of initializing a three-dimensional array will consolidate your understanding of subscripts.

```
int arr[ 3 ][ 4 ][ 2 ] = {
{
{ 2, 4 },
{ 7, 8 },
{ 3, 4 },
{ 5, 6 }
},
{
{ 7, 6 },
{ 3, 4 },
{ 5, 3 },
{ 2, 3 }
},
{
{ 8, 9 },
{ 7, 2 },
{ 3, 4 },
{ 5, 1 },
}
};
```

A 3-D array can be thought of as an array of arrays of arrays. The outer array has three elements, each of which is a 2-D array of four 1-D arrays, each of which contains two integers. In other words, a 1-D array of two elements is constructed first. Then four such 1-D arrays are placed one below the other to give a 2-D array containing four rows. Then, three such 2-D arrays are placed one behind the other to yield a 3-D array containing three 2-D arrays. In the array declaration, note how the commas have been given. Figure 14.6 would possibly help you in visualizing the situation better.

![](img/ba4d03fb54edbb0717add6d6c33d7c02_309_0.png)

### Figure 14.6

Again remember that the arrangement shown above is only conceptually true. In memory, the same array elements are stored linearly as shown in Figure 14.7.

![](img/ba4d03fb54edbb0717add6d6c33d7c02_309_1.png)

### Figure 14.7

How would you refer to the array element 1 in the above array? The first subscript should be [ 2 ], since the element is in third two-dimensional array; the second subscript should be [ 3 ] since the element is in fourth row of the two-dimensional array; and the third subscript should be [ 1 ] since the element is in second position in the one-dimensional array. We can, therefore, say that the element 1 can be referred as arr[ 2 ][ 3 ][ 1 ]. It may be noted here that the counting of array elements even for a 3-D array begins with zero. Can we not refer to this element using pointer notation? Of course, yes. For example, the following two expressions refer to the same element in the 3-D array:

```
arr[ 2 ][ 3 ][ 1 ]
*(*(*( arr + 2 ) + 3 ) + 1 )
```

