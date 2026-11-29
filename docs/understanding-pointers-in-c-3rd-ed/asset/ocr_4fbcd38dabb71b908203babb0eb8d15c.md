![](bbox=[0.03, 0.09, 0.47, 0.26])

Figure 2.3

Thus, 1234 is stored in **stud[0][0]**, 56 is stored in **stud[0][1]** and so on. The above arrangement highlights the fact that a two-dimensional array is nothing but a collection of a number of one-dimensional arrays placed one after another.

Remember that the arrangement of a 2-D array into row and columns is only conceptually true. This is because in memory there are no rows and columns. In memory whether it's a 1-D or a 2-D array the elements are stored in one continuous chain.

# Pointers and Two Dimensional Arrays

Can we not refer elements of a 2-D array using pointer notation, the way we did in one-dimensional array? Answer is yes, only the procedure is slightly difficult to understand. Let us see how.

The C language embodies an unusual but powerful capability: it can treat parts of an array as arrays. More specifically, each row of a two-dimensional array can be thought as a one-dimensional array. This is a very important fact if we wish to access array elements of a two-dimensional array using pointers.

Thus, the declaration,

```
int stud[5][2] ;
```

can be thought of as setting up a one-dimensional array of 5 elements, each of which is a one-dimensional array 2 elements long. We refer to an element of a one-dimensional array using a single subscript. Similarly, if we can imagine **stud** to be a one-dimensional array then we can refer to its zeroth element as **stud[0]**, the next element as **stud[1]** and so on. More specifically, if we execute the statement,

```
printf( "%u", stud[0] );
```

we expect the 0th element to get printed and the 0th element is a 1-D array. We know that just mentioning a 1-D array gives its base address. Hence the **printf( )** would print base address of the 0th 1-D array. Similarly, **stud[1]** would give address of 1st 1-D array and so on.

This fact can be illustrated by the following program:

```
/* Program 22 */
/* Refer figure 2.3 given in the previous section */
main( )
{
    int stud[5][2] = {
        { 1234, 56 },
        { 1212, 33 },
        { 1434, 80 },
        { 1312, 78 },
        { 1203, 75 }
    };

    int i, j ;

    for ( i = 0 ; i < 4 ; i++ )
        printf ( "\nAddress of %d th 1-D array = %u", i, stud[i] );
}
```

And here is the output...

Address of 0 th 1-D array = 4001