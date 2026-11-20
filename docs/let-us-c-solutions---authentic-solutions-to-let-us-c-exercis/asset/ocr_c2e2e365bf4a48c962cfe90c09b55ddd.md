# (2) When you prefer a structure over an array to store similar elements? Explain with an example.

A structure is preferred over an array when a set of similar elements are to be returned from a function, because on attempting to return an array only its base address would get returned.

For example, if we are to return a complex number containing a real part and imaginary part (both floats) it is more convenient to put them into a structure rather than in an array.

# (3) What is the limitation of an array of pointers to strings? How can it be overcome?

An array of pointers to strings is not very convenient if we are to receive strings into this array by reading them from keyboard. It can be overcome by first allocating space for strings using malloc( ) and then storing the addresses of strings into the array of pointers.

# (4) In a two-dimensional array a [ 4 ] [ 4 ], why do expressions a and *a yield same base address?

a is supposed to give base address because a, the name of the array, acts as a pointer to the 0th element of the array. A 2-D array is a collection of several 1-D arrays. So, when we use *a, we are referring to the 0th 1-D array. And referring to 1-D array always yields its base address, hence *a also gives the base address.

# (5) How will you allocate space for a float array whose size is received from the keyboard?

```
/* Method I */
# include <stdio.h>
# include <stdlib.h>
int main( )
{
    int sz ;
    float *fptr ;
    printf( "Enter size of the array : " ) ;
    scanf ( "%d", &sz ) ;
```