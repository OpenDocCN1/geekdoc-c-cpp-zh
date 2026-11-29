
printf( "\n" ) ;
}
show ( int ( *q )[4], int row, int col )
{
int i, j ;
int *p ;
for ( i = 0 ; i < row ; i++ )
{
p = q + i ;
for ( j = 0 ; j < col ; j++ )
printf( "%d ", *( p + j ) ) ;
}
printf( "\n" ) ;
}
printf( "\n" ) ;
}

print ( int q[][4], int row, int col )
{
int i, j ;
for ( i = 0 ; i < row ; i++ )
{
for ( j = 0 ; j < col ; j++ )
printf( "%d ", q[i][j] ) ;
}
printf( "\n" ) ;
}
printf( "\n" ) ;
}

And here is the output...

```
1 2 3 4
5 6 7 8
9 0 1 6
```

```
1 2 3 4
5 6 7 8
9 0 1 6
1 2 3 4
5 6 7 8
9 0 1 6
```

In the display() function we have collected the base address of the 2-D array being passed to it in an ordinary int pointer. Then through the two for loops using the expression * ( q + i * col + j ) we have reached the appropriate element in the array. Suppose i is equal to 2 and j is equal to 3, then we wish to reach the element a[2][3]. Let us see whether the expression * ( q + i * col + j ) does give this element or not. Refer Figure 2.4 to understand this.

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 0 | 1 | 6 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 4001 | 4003 | 4005 | 4007 | 4009 | 4011 | 4013 | 4015 | 4017 | 4019 | 4021 | 4023 |

Figure 2.4

The expression * ( q + i * col + j ) becomes * ( 4001 + 2 * 4 + 3 ). This turns out to be * ( 4001 + 11 ). Since 4001 is address of an integer, * ( 4001 + 11 ) turns out to be * ( 4023 ). Value at this address is 6. This is indeed same as a[2][3]. A more general formula for accessing each array element would be:

```
* ( base address + row no. * no. of columns + col no. )
```

In the show() function we have defined q to be a pointer to an array of 4 integers through the declaration:

```
int (*q)[4];
```

To begin with, q holds the base address of the zeroth 1-D array, i.e. 4001 (refer Figure 2.4). This address is then assigned to p, an int pointer, and then using this pointer all elements of the zeroth 1-D array are accessed. Next time through the loop when i takes a value 1, the expression q + i fetches the address of the first 1-D array. This is because, q is a pointer to zeroth 1-D array and adding 1 to it would give us the address of the next 1-D array. This address is once again assigned to p, and using it all elements of the next 1-D array are accessed.

In the third function print(), the declaration of q looks like this:

```
int q[][4];
```

This is same as int ( *q )[4], where q is pointer to an array of 4 integers. The only advantage is that we can now use the more familiar expression q[i][j] to access array elements. We could have used the same expression in show() as well.

## Three Dimensional Arrays

Consider the following array declaration:

```
int a[3][4][2] = {
    {
        {2, 4},
        {7, 8},
        {3, 4},
        {5, 6}
    },
    {
        {7, 6},
        {3, 4},
        {5, 3},
        {2, 3}
    }
};
```

Here a is a 3-dimensional array. A 3-D array can be thought of as an array of arrays of arrays. The outer array has three elements, each of which is a two-dimensional array of four rows, each of which is a one-dimensional array of two elements. In other words, a one-dimensional array of two elements is constructed first. Then four such one-dimensional arrays are placed one below the other to give a two-dimensional array containing four rows. Then three such two-dimensional arrays are placed one behind the other to yield a three-dimensional array containing three 2-dimensional arrays. In the array declaration note how the commas have been given. Following figure would possibly help you in visualising the situation better.

![](img/6577173eed0a4e69b21775a979fdd704_34_0.png)

Figure 2.5

Again remember that the arrangement shown above is only conceptually true. In memory the same array elements are stored linearly as shown in the following figure.

![](img/6577173eed0a4e69b21775a979fdd704_35_0.png)

How would you refer to the array element 1 in the above array? The first subscript should be [2], since the element is in third two-dimensional array; the second subscript should be [3] since the element is in fourth row of the two-dimensional array; and the third subscript should be [1] since the element is in the second position in the one-dimensional array. We can therefore say that the element 1 can be referred as, arr[2][3][1]. It may be noted here that the counting of array elements even for a 3-D array begins with zero.

Can we not refer to elements of a 3-D array using the pointer notation instead of the subscript notation? Certainly. Let's first begin with a simple program.

/* Program 26 */
main( )
{
    int a[2][3][2] = {
        {
            { 2, 4 },
            { 7, 8 },
            { 3, 4 }
        },
        {
            { 2, 2 },
            { 2, 3 },
            { 3, 4 }
        }
    };
    printf( "%u", a );
    printf( "%u", *a );
    printf( "%u", **a );
    printf( "%u", ***a );
    printf( "%u", a + 1 );
    printf( "%u", *a + 1 );
    printf( "%u", **a + 1 );
    printf( "%u", ***a + 1 );
}

Figure 2.7 shows the arrangement of the 3-D array in memory.

![](img/6577173eed0a4e69b21775a979fdd704_35_1.png)

And here is the output of the program...

```
104
104
104
2
116
108
106
```

Referring Figure 2.7 it's not difficult to imagine why the first printf( ) prints out 104. However, the output of second and third printf( ) is a little surprising. Let's try to understand it.

Each element of a 3-D array is a 2-D array. Once the 3-D array is declared a is treated as pointer to zeroth element of the array. Hence *a gives the zeroth element which is a 2-D array. We know that on mentioning a 2-D array we get its base address hence the second printf( ) outputs 104. What about the expression **a ? a gives pointer to zeroth element of the 2-D array, hence ***a would give the zeroth element. But the zeroth element of the 2-D array is a 1-D array. And on mentioning 1-D array we get the address of its zeroth element. Hence **a also yields 104. Now you can guess that ***a would give the element at address 104, i.e. 2. Let's now try to analyse the output of the next printf( ) statement. a gives the address of zeroth 2-D array, therefore, a + 1 would give the address of first 2-D array, which as per the figure is 116. Can you now imagine the output of the rest of the printf( )s? Try it.

## Passing 3-D Array to a Function

There are three ways in which we can pass a 3-D array to a function. These are illustrated below.

/* Program 27 */
/* Three ways of passing a 3-D array to function */
main( )
{
    int i, j, k ;
    int a[2][3][4] = {
        {
            1, 2, 3, 4,
            5, 6, 7, 8,
            9, 3, 2, 1
        },
        {
            2, 3, 5, 7,
            4, 3, 9, 2,
            1, 6, 3, 6
        }
    } ;
    clrscr( ) ;
    display (a, 2, 3, 4) ;
    show (a, 2, 3, 4) ;
    print (a, 2, 3, 4) ;
    getch( ) ;
}

display (int *q, int ii, int jj, int kk)
{
    int i, j, k ;
    for (i = 0 ; i < ii ; i++)
    {
        for (j = 0 ; j < jj ; j++)
        {
            for (k = 0 ; k < kk ; k++)
                printf ( "%d", *(q + i * jj * kk + j * kk + k) ) ;
            printf ( "\n" ) ;
        }
        printf ( "\n" ) ;
    }
}

show (int (*q)[3][4], int ii, int jj, int kk)
{
    int i, j, k ;
    int *p ;
    for (i = 0 ; i < ii ; i++)
    {
        for (j = 0 ; j < jj ; j++)
        {
            p = q[i][j] ;
            for ( k = 0 ; k < kk ; k++ )
            {
                printf ( "%d", *(p + k) ) ;
                printf ( "\n" ) ;
            }
            printf ( "\n" ) ;
        }
    }
}

print ( int q[][3][4], int ii, int jj, int kk )
{
    int i, j, k ;
    for ( i = 0 ; i < ii ; i++ )
    {
        for ( j = 0 ; j < jj ; j++ )
        {
            for ( k = 0 ; k < kk ; k++ )
                printf ( "%d", q[i][j][k] ) ;
            printf ( "\n" ) ;
        }
        printf ( "\n" ) ;
    }
}

And here is the output...

```
1234
5678
9321

2357
4392
1636

1234
5678
9321

2357
4392
1636

1234
5678
9321

2357
4392
1636
```

The working of this program is same as that of Program 25 discussed earlier. Hence all that I would do here is explain how q has been declared in each function.

| Expression | Meaning |
| :--- | :--- |
| int *q | q is an integer pointer |
| int (*q)[3][4] | q is a pointer to a 2-D array of 3 rows and 4 columns |
| int q[][3][4] | q is a pointer to a 2-D array of 3 rows and 4 columns |

Table 2.1

## Returning Array from Function

Now that we know how to pass a 2-D or a 3-D array to a function, let us find out how to return an array from a function. There are again three methods to achieve this. Suppose we wish to return a 2-D array of integers from a function we can return the base address of the array as:

- A pointer to an integer
- A pointer to the zeroth 1-D array
- A pointer to the 2-D array
