+   (d) At times, we are required to allocate memory for an object (like array or structure) dynamically when the program is executing. This dynamically allocated memory is later accessed using pointers.

+   (e) There are different ways in which data can be organized in memory with a view to easily store and access it. To do this, different data structures like, stack, queue, tree, hash table and graph are used. To implement these data structures pointers are used.

+   (f) Function pointers facilitates implementation of callback mechanism through which a library function can call our function. Function pointers are discussed in Chapter

+   (g) In embedded systems often parameters like pressure, temperature, etc. are stored at specific pre-determined locations in memory. These values can then be accessed using pointers.

![](bbox=[0.23, 0.43, 0.42, 0.46])

# Problem 9.1

Write a function that receives 5 integers and returns the sum, average and standard deviation of these numbers. Call this function from main( ) and print the results in main( ).

# Program

```
/* Function which returns sum, average and standard deviation */
# include <stdio.h>
# include <math.h>
void stats ( int *, int *, double * ) ;
int main( )
{
    int sum, avg ;
    double stdev ;
    stats( &sum, &avg, &stdev ) ;
    printf( "Sum = %d \nAverage = %d \nStandard deviation = %f\n",
            sum, avg, stdev ) ;
    return 0 ;
}
void stats ( int *sum, int *avg, double *stdev )
{
    int n1, n2, n3, n4, n5 ;
```