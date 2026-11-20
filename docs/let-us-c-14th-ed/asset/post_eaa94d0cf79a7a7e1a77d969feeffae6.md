
Note that the array elements are stored in contiguous memory locations, each element occupying 2 bytes, since it is an integer array. When you run this program, you may get different addresses, but what is certain is that each subsequent address would be 4 bytes (2 bytes in Turbo C/C++) greater than its immediate predecessor.

Our next two programs show ways in which we can access the elements of this array.

```
# include <stdio.h>
int main( )
{
    int num[ ] = { 24, 34, 12, 44, 56, 17 } ;
    int i ;
    for ( i = 0 ; i <= 5 ; i++ )
    {
        printf( "address = %u ", &num[i] ) ;
        printf( "element = %d\n", num[i] ) ;
    }
    return 0 ;
}
```

The output of this program would be:

```
address = 65512 element = 24
address = 65516 element = 34
address = 65520 element = 12
address = 65524 element = 44
address = 65528 element = 56
address = 65532 element = 17
```

This method of accessing array elements by using subscripted variables is already known to us. This method has, in fact, been given here for easy comparison with the next method, which accesses the array elements using pointers.

```
# include <stdio.h>
int main( )
{
    int num[ ] = { 24, 34, 12, 44, 56, 17 } ;
    int i, *j ;
    j = &num[0]; /* assign address of zeroth element */
    for ( i = 0 ; i <= 5 ; i++ )
    {
        printf ( "address = %u ", j ) ;
        printf ( "element = %d\n", *j ) ;
        j++ ; /* increment pointer to point to next location */
    }
    return 0 ;
}
```

The output of this program would be:

```
address = 65512 element = 24
address = 65516 element = 34
address = 65520 element = 12
address = 65524 element = 44
address = 65528 element = 56
address = 65532 element = 17
```

In this program, to begin with, we have collected the base address of the array (address of the 0th element) in the variable j using the statement,

```
j = &num[0]; /* assigns address 65512 to j */
```

When we are inside the loop for the first time, j contains the address 65512, and the value at this address is 24. These are printed using the statements,

```
printf ( "address = %u ", j ) ;
printf ( "element = %d\n", *j ) ;
```

On incrementing j, it points to the next memory location of its type (that is location no. 65516). But location no. 65516 contains the second element of the array, therefore when the printf( ) statements are executed for the second time, they print out the second element of the array and its address (i.e., 34 and 65516)... and so on till the last element of the array has been printed.

Obviously, a question arises as to which of the above two methods should be used when. Accessing array elements by pointers is always faster than accessing them by subscripts. However, from the point of view of convenience in programming, we should observe the following:

Array elements should be accessed using pointers, if the elements are to be accessed in a fixed order, say from beginning to end, or from end to beginning, or every alternate element or any such definite logic.

Instead, it would be easier to access the elements using a subscript if there is no fixed logic in accessing the elements. However, in this case also, accessing the elements by pointers would work faster than subscripts.

## Passing an Entire Array to a Function

In the previous section, we saw two programs—one in which we passed individual elements of an array to a function, and another in which we passed addresses of individual elements to a function. Let us now see how to pass an entire array to a function rather than its individual elements. Consider the following example:

```c
/* Demonstration of passing an entire array to a function */
#include <stdio.h>
void display( int *, int ) ;
int main( )
{
    int num[ ] = { 24, 34, 12, 44, 56, 17 } ;
    display ( &num[ 0 ], 6 ) ;
    return 0 ;
}
void display( int *j, int n )
{
    int i ;
    for ( i = 0 ; i <= n - 1 ; i++ )
    {
        printf( "element = %d\n", *j ) ;
        j++ ; /* increment pointer to point to next element */
    }
}
```

Here, the display( ) function is used to print out the array elements. Note that the address of the zeroth element is being passed to the display( ) function. The for loop is same as the one used in the earlier program to access the array elements using pointers. Thus, just passing the address of the zeroth element of the array to a function is as good as passing the entire array to the function. It is also necessary to pass the total number of elements in the array, otherwise the display( ) function would not know when to terminate the `for` loop. Note that the address of the zeroth element (many a time called the base address) can also be passed by just passing the name of the array. Thus, the following two function calls are same:

```
display ( &num[ 0 ], 6 );
display ( num, 6 );
```

## The Real Thing

If you have grasped the concept of storage of array elements in memory and the arithmetic of pointers, here is some real food for thought. Once again consider the following array:

![](img/ba4d03fb54edbb0717add6d6c33d7c02_283_0.png)

Figure 13.3

This is how we would declare the above array in C,

```
int num[] = { 24, 34, 12, 44, 56, 17 };
```

We also know, that on mentioning the name of the array, we get its base address. Thus, by saying `*num`, we would be able to refer to the zeroth element of the array, that is, 24. One can easily see that `*num` and `*( num + 0 )` both refer to 24.

Similarly, by saying `*( num + 1 )`, we can refer the first element of the array, that is, 34. In fact, this is what the C compiler does internally. When we say, `num[ i ]`, the C compiler internally converts it to `*( num + i )`. This means that all the following notations are same:

```
num[ i ]
*( num + i )
*( i + num )
i[ num ]
i [ num ]
```

And here is a program to prove my point.

```
/* Accessing array elements in different ways */
#include <stdio.h>
int main( )
{
    int num[ ] = { 24, 34, 12, 44, 56, 17 } ;
    int i ;
    for ( i = 0 ; i <= 5 ; i++ )
    {
        printf ( "address = %u ", &num[i] ) ;
        printf ( "element = %d %d ", num[i] , *( num + i ) ) ;
        printf ( "%d %d\n", *( i + num ), i[ num ] ) ;
    }
    return 0 ;
}
```

The output of this program would be:

```
address = 65512 element = 24 24 24
address = 65516 element = 34 34 34 34
address = 65520 element = 12 12 12 12
address = 65524 element = 44 44 44 44
address = 65528 element = 56 56 56 56
address = 65532 element = 17 17 17 17
```

## Summary

- (a) An array is similar to an ordinary variable except that it can store multiple elements of similar type.
- (b) Compiler doesn't perform bounds checking on an array.
- (c) The array variable acts as a pointer to the zeroth element of the array. In a 1-D array, zeroth element is a single value, whereas, in a 2-D array this element is a 1-D array.
- (d) On incrementing a pointer it points to the next location of its type.
- (e) Array elements are stored in contiguous memory locations and so they can be accessed using pointers.
- (f) Only limited arithmetic can be done on pointers.

## Exercise

### [A] What will be the output of the following programs:

```
(a) # include <stdio.h>
int main( )
{
    int num[ 26 ], temp ;
    num[ 0 ] = 100 ;
    num[ 25 ] = 200 ;
    temp = num[ 25 ] ;
    num[ 25 ] = num[ 0 ] ;
    num[ 0 ] = temp ;
    printf ( "%d %d\n", num[ 0 ], num[ 25 ] ) ;
    return 0 ;
}
```

```
(b) # include <stdio.h>
int main( )
{
    int array[ 26 ], i ;
    for ( i = 0 ; i <= 25 ; i++ )
    {
        array[ i ] = 'A' + i ;
        printf ( "%d %c\n", array[ i ], array[ i ] ) ;
    }
    return 0 ;
}
```

```
(c) # include <stdio.h>
int main( )
{
    int sub[ 50 ], i ;
    for ( i = 0 ; i <= 48 ; i++ )
    {
        sub[ i ] = i ;
        printf ( "%d\n", sub[ i ] ) ;
    }
    return 0 ;
}
```

### [B] Point out the errors, if any, in the following program segments:

(a) /* mixed has some char and some int values */

```
# include <stdio.h>
int char mixed[ 100 ];
int main()
{
    int a[ 10 ], i;
    for ( i = 1 ; i <= 10 ; i++ )
    {
        scanf ( "%d", a [ i ] );
        printf ( "%d\n", a [ i ] );
    }
    return 0 ;
}
```

```
(b) # include <stdio.h>
int main()
{
    int size ;
    scanf ( "%d", &size ) ;
    int arr[ size ] ;
    for ( i = 1 ; i <= size ; i++ )
    {
        scanf ( "%d", &arr[ i ] ) ;
        printf ( "%d\n", arr[ i ] ) ;
    }
    return 0 ;
}
```

```
(c) # include <stdio.h>
int main()
{
    int i, a = 2, b = 3 ;
    int arr[ 2 + 3 ] ;
    for ( i = 0 ; i < a+b ; i++ )
    {
        scanf ( "%d", &arr[ i ] ) ;
        printf ( "%d\n", arr[ i ] ) ;
    }
    return 0 ;
}
```

### [C] Answer the following:

- (a) An array is a collection of:
