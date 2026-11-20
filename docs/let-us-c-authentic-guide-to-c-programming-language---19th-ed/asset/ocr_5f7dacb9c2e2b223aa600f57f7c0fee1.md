than accessing them by subscripts. However, from the point of view of convenience in programming, we should observe the following:

Array elements should be accessed using pointers, if the elements are to be accessed in a fixed order, say from beginning to end, or from end to beginning, or every alternate element or any such definite logic.

If there is no fixed logic in accessing the elements, it would be easier to access the elements using a subscript.

# Passing an Array to a Function

We already know how to pass individual elements of an array or addresses of individual elements of an array to a function. Let us now see how to pass an entire array to a function. Consider the following program:

```
/* Demonstration of passing an array to a function */
/* include <stdio.h> */
void display1( int * , int ) ;
void display2( int [ ] , int ) ;
int main( )
{
    int num[ ] = { 24, 34, 12, 44, 56, 17 } ;
    display1( &num[0], 6 ) ;
    display2( &num[0], 6 ) ;
    return 0 ;
}
void display1( int *ptr, int n )
{
    int i ;
    for ( i = 0 ; i <= n - 1 ; i++ )
    {
        printf( "element = %d\n", *ptr ) ;
        ptr++ ;   /* increment pointer to point to next element */
    }
}
void display2( int ptr[], int n )
{
    int i ;
    for ( i = 0 ; i <= n - 1 ; i++ )
        printf( "element = %d\n", ptr[ i ] ) ;
}
```