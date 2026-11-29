3 Referring Figure 2.7 it's not difficult to imagine why the first printf( ) prints out 104. However, the output of second and third printf( ) is a little surprising. Let's try to understand it.

Each element of a 3-D array is a 2-D array. Once the 3-D array is declared a is treated as pointer to zeroth element of the array. Hence *a gives the zeroth element which is a 2-D array. We know that on mentioning a 2-D array we get its base address hence the second printf( ) outputs 104. What about the expression **a ? a gives pointer to zeroth element of the 2-D array, hence ***a would give the zeroth element. But the zeroth element of the 2-D array is a 1-D array. And on mentioning 1-D array we get the address of its zeroth element. Hence **a also yields 104. Now you can guess that ***a would give the element at address 104, i.e. 2. Let's now try to analyse the output of the next printf( ) statement. a gives the address of zeroth 2-D array, therefore, a + 1 would give the address of first 2-D array, which as per the figure is 116. Can you now imagine the output of the rest of the printf( )s? Try it.

# Passing 3-D Array to a Function

There are three ways in which we can pass a 3-D array to a function. These are illustrated below.

```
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
```

```
},
{
    2, 3, 5, 7,
    4, 3, 9, 2,
    1, 6, 3, 6
}, } ;
clrscr( ) ;
display (a, 2, 3, 4) ;
show (a, 2, 3, 4) ;
print (a, 2, 3, 4) ;
getch( ) ;
}
```

```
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
```

```
show (int (*q)[3][4][4], int ii, int jj, int kk)
{
    int i, j, k ;
    int *p ;
    for (i = 0 ; i < ii ; i++)
    {
```