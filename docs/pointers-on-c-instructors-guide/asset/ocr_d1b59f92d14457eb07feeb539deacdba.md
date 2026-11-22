# Solution 8.4

identity2.c

6. If you have some method for the students to submit their programs electronically, giving bonus points for achieving a program that is smaller than some threshold gives students strong motivation to write compact code.

```
/*
 ** Compute an array offset from a set of subscripts and dimension information.
 */
#include <stdarg.h>
#define reg register

int
array_offset( reg int *arrayinfo, ... )
{
    reg int ndim,
    reg int offset,
    reg int hi, lo;
    reg int i;
    int s[10];
    va_list subscripts;

    /* Check the number of dimensions. */
    /*
    ndim = *arrayinfo++;
    if( ndim >= 1 && ndim <= 10 ){

    /*
     ** Copy the subscript values to an array.
     */
    va_start( subscripts, arrayinfo );
    for( i = 0; i < ndim; i ++ 1 )
    s[i] = va_arg( subscripts, int );
    va_end( subscripts );

    /*
     ** Compute the offset one dimension at a time.
     */
    offset = 0;
    for( i = 0; ndim; ndim--, i++ ){
    /*
     ** Get the limits for the next subscript.
     */
    lo = *arrayinfo++;
    hi = *arrayinfo++;
```