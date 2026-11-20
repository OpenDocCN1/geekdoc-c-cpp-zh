
In the last chapter we explored arrays with only one dimension. It is also possible for arrays to have two or more dimensions. This chapter describes how multidimensional arrays can be created and manipulated in C.

## Two-Dimensional Arrays

The two-dimensional (2-D) array is also called a matrix. Let us see how to create this array and work with it. Here is a sample program that stores roll number and marks obtained by a student side-by-side in a matrix.

```c
# include <stdio.h>
int main( )
{
    int stud[4][2] ;
    int i, j ;
    for ( i = 0 ; i <= 3 ; i++ )
    {
        printf ( "Enter roll no. and marks" ) ;
        scanf ( "%d %d", &stud[ i ][ 0 ], &stud[ i ][ 1 ] ) ;
    }
    for ( i = 0 ; i <= 3 ; i++ )
        printf ( "%d %d\n", stud[ i ][ 0 ], stud[ i ][ 1 ] ) ;
    return 0 ;
}
```

There are two parts to the program—in the first part, through a **for** loop, we read in the values of roll number and marks, whereas, in the second part through another **for** loop, we print out these values.

Look at the **scanf()** statement used in the first **for** loop:

```c
scanf ( "%d %d", &stud[ i ][ 0 ], &stud[ i ][ 1 ] );
```

In **stud[ i ][ 0 ]** and **stud[ i ][ 1 ]**, the first subscript of the variable **stud**, is row number which changes for every student. The second subscript tells which of the two columns we are talking about—the zeroth column which contains the roll number or the first column which contains the marks. Remember that the counting of rows and columns begin with zero. Thus, 1234 is stored in **stud [ 0 ][ 0 ]**, 56 is stored in **stud [ 0 ][ 1 ]** and so on. The complete array arrangement is shown in Figure 14.1.

| | column no. 0 | column no. 1 |
|---|---|---|
| row no. 0 | 1234 | 56 |
| row no. 1 | 1212 | 33 |
| row no. 2 | 1434 | 80 |
| row no. 3 | 1312 | 78 |

Figure 14.1 2-D array.

## Initializing a 2-D Array

How do we initialize a 2-D array? As simple as this...

```c
int stud[ 4 ][ 2 ] = {
    { 1234, 56 }, { 1212, 33 }, { 1434, 80 }, { 1312, 78 }
};
```

or even this would work...

```c
int stud[ 4 ][ 2 ] = { 1234, 56, 1212, 33, 1434, 80, 1312, 78 };
```

of course, with a corresponding loss in readability.

While initializing a 2-D array, it is necessary to mention the second (column) dimension, whereas the first dimension (row) is optional. Thus the following declarations are perfectly acceptable,

```c
int arr[ 2 ][ 3 ] = { 12, 34, 23, 45, 56, 45 };
int arr[ ][ 3 ] = { 12, 34, 23, 45, 56, 45 };
```

whereas,

```c
int arr[ 2 ][ ] = { 12, 34, 23, 45, 56, 45 };
int arr[ ][ ] = { 12, 34, 23, 45, 56, 45 };
```

would never work.

## Memory Map of a 2-D Array

The array arrangement shown in Figure 14.1 is only conceptually true. This is because memory doesn't contain rows and columns. In memory, whether it is a 1-D or a 2-D array, the array elements are stored in one continuous chain. So, the actual arrangement of array elements of the 2-D array in memory is as shown in Figure 14.2. For want of space I have changed the array name to s.

| s[0][0] | s[0][1] | s[1][0] | s[1][1] | s[2][0] | s[2][1] | s[3][0] | s[3][1] |
|---|---|---|---|---|---|---|---|
| 1234 | 56 | 1212 | 33 | 1434 | 80 | 1312 | 78 |
| 65508 | 65512 | 65516 | 65520 | 65524 | 65528 | 65532 | 65536 |

Figure 14.2 2-D array in memory.

We can easily refer to the marks obtained by the third student using the subscript notation as shown below.

```c
printf ( "Marks of third student = %d", s [ 2 ] [ 1 ] );
```

Can we not refer to the same element using pointer notation, the way we did in 1-D arrays? Answer is yes. Only the procedure is slightly difficult to understand. So, read on...

## Pointers and 2-D Arrays

C language embodies an unusual but powerful capability—it can treat parts of arrays as arrays. More specifically, each row of a 2-D array can be thought of as a 1-D array.

Thus, the declaration,

```c
int s [ 5 ] [ 2 ] ;
```

can be thought of as setting up an array of 5 elements, each of which is a 1-D array containing 2 integers. We refer to an element of a 1-D array using one subscript. Similarly, if we can imagine s to be a 1-D array, then we can refer to its zeroth element as s [ 0 ], the next element as s [ 1 ] and so on. More specifically, s [ 0 ] gives the address of the zeroth 1-D array, s [ 1 ] gives the address of the first 1-D array and so on. This fact can be demonstrated by the following program:

```c
/* Demo: 2-D array is an array of arrays */
# include <stdio.h>
int main( )
{
    int s[ 4 ][ 2 ] = {
        { 1234, 56 }, { 1212, 33 }, { 1434, 80 }, { 1312, 78 }
    };
    int i ;
    for ( i = 0 ; i <= 3 ; i++ )
        printf ( "Address of %dth 1-D array = %u\n", i, s [ i ] ) ;
    return 0 ;
}
```

And here is the output...

```
Address of 0th 1-D array = 65508
Address of 1th 1-D array = 65516
Address of 2th 1-D array = 65524
Address of 3th 1-D array = 65532
```

This output is consistent with the addresses shown in Figure 14.2. Each 1-D array starts 8 bytes further along than the last one. Thus `s [ 0 ]` and `s [ 1 ]` would yield the addresses 65508 and 65516.

Suppose we want to refer to the element `s [ 2 ] [ 1 ]` using pointers. We know that `s [ 2 ]` would give the address 65524, the address of the second 1-D array. So `( s [ 2 ] + 1 )` or ( 65524 + 1 ) would give the address 65528. The value at this address can be obtained through `* ( s [ 2 ] + 1 )`. We have already studied while learning 1-D arrays that `num[ i ]` is same as `* ( num + i )`. Similarly, `* ( s [ 2 ] + 1 )` is same as, `* ( * ( s + 2 ) + 1 )`. Thus, all the following expressions refer to the same element:

```c
s [ 2 ] [ 1 ]
* ( s [ 2 ] + 1 )
* ( * ( s + 2 ) + 1 )
```

Using these concepts, the following program prints out each element of a 2-D array using pointer notation:

```c
/* Pointer notation to access 2-D array elements */
# include <stdio.h>
int main( )
{
    int s[ 4 ][ 2 ] = {
        { 1234, 56 }, { 1212, 33 }, { 1434, 80 }, { 1312, 78 }
    };
    int i, j ;
    for(i = 0; i < 3; i++)
    {
        for (j = 0; j <= 1; j++)
            printf ( "%d", *(*( s + i ) + j) ) ;
        printf ( "\n" ) ;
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

## Pointer to an Array

If we can have a pointer to an integer, a pointer to a float, a pointer to a char, then can we not have a pointer to an array? We certainly can. The following program shows how to build and use it:

```c
/* Usage of pointer to an array */
# include <stdio.h>
int main( )
{
    int s[ 4 ][ 2 ] = {
        { 1234, 56 }, { 1212, 33 }, { 1434, 80 }, { 1312, 78 }
    } ;
    int ( *p )[ 2 ] ;
    int i, j, *p ;
    for ( i = 0 ; i <= 3 ; i++ )
    {
        p = &s[i] ;
        printf ( "\n" ) ;
        printf ( " \n" ) ;
        for ( j = 0 ; j <= 1 ; j++ )
            printf ( "%d", *( p + j ) ) ;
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

Here p is a pointer to an array of two integers. Note that the parentheses in the declaration of p are necessary. Absence of them would make p an array of 2 integer pointers. Array of pointers is covered in a later section in this chapter.

In the outer for loop, each time we store the address of a new 1-D array in p. Thus, first time through this loop, p would contain the address of the zeroth 1-D array. This address is then assigned to an integer pointer pint. Lastly, in the inner for loop using the pointer pint, we have printed the individual elements of the 1-D array to which p is pointing.

But why should we use a pointer to an array to print elements of a 2-D array. Is there any situation where we can appreciate its usage better? The entry pointer to an array is immensely useful when we need to pass a 2-D array to a function. This is discussed in the next section.

## Passing 2-D Array to a Function

The following program shows how we can pass a 2-D array to a function.

```c
/* Passing 2-D array to a function */
# include <stdio.h>
void display ( int q[] [4], int, int ) ;
int main( )
{
    int a[ 3 ][ 4 ] = {
        1, 2, 3, 4,
        5, 6, 7, 8,
        9, 0, 1, 6
    };
    display ( a, 3, 4 ) ;
    return 0 ;
}
void display ( int q[] [4], int row, int col )
{
    int i, j ;
    for ( i = 0 ; i < row ; i++ )
```
