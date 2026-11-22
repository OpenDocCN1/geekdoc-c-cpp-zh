
7. This depends entirely on the particular machine and compiler being used.

```c
int coin_values[] = { 1, 5, 10, 25, 50, 100 };
```

10. With two-byte elements, each of the four rows occupies four bytes.

| Expression | Value |
| --- | --- |
| array | 1000 |
| array + 2 | 1008 |
| array[3] | 1012 |
| array[2] - 1 | 1006 |
| array[1] [2] | 1008 |
| array[2] [0] | 1008 |

11. This exercise is tedious, but not really difficult.

| Expression | Value | Type of x |
| --- | --- | --- |
| array | 1000 | int (*x)[2][3][6]; |
| array + 2 | 1288 | int (*x)[2][3][6]; |
| array[3] | 1432 | int (*x)[2][3][6]; |
| array[2] - 1 | 1216 | int (*x)[3][6]; |
| array[1] [2] | 1360 | int (*x)[6]; |
| array[1] [0] + 1 | 1168 | int (*x)[6]; |
| array[1] [0] [2] | 1192 | int *x; |
| array[0] [1] [0] + 2 | 1080 | int *x; |
| array[3] [1] [2] [5] | can't tell | int x; |
| sarray[3] [1] [2] [5] | 1572 | int *x; |

| Expression | Subscript expression |
| --- | --- |
| *array | array[0] |
| *( array + 2 ) | array[2] |
| *( array + 1 ) + 4 | array[1] + 4 |
| *( *( array + 1 ) + 4 ) | array[1][4] |
| *( *( *( array + 3 ) + 4 ) + 1 ) + 2 | array[3][1][2] |
| *( *( *array + 1 ) + 2 ) | array[0][1][2] |
| *( **array + 2 ) | array[0][0][2] |
| *( *array + 1 ) | array[0][1][0] |
| ***array | array[0][0][0] |

14. If i were declared as a pointer to an integer, there is no error.

15. The second makes more sense. If which is out of range, using it as a subscript could crash the program.

16. There are several differences. Being an argument, array1 is actually a pointer variable; it points to the array passed as the actual argument, and its value can be changed by the function. No space for this array is allocated in this function, and there is no guarantee that the argument actually passed has ten elements.

On the other hand, array2 is a pointer constant, so its value cannot be changed. It points to the space allocated in this function for ten integers.

18. There are two ways:

```c
void function( int array[][2][5] );
```

```c
void function( int (*array)[2][5] );
```

The second and third sizes cannot be omitted or the compiler will have no idea how large each of those dimensions is. The first size can be omitted because the subscript calculation does not depend on it.

Technically, there are millions of additional ways—just give arbitrary integers for the first size. The value is ignored, so they all have the same effect. This isn't very useful, though.

- 19. Simply append an empty string to it. The end of the table can then be checked like this:

```c
for( kwp = keyword_table; **kwp != '\0'; kwp++ )
```

## 8.2 Programming Exercises

- 1. The key to this is that the initialization be done statically, not with assignment statements. This means that the array must be in static memory, even though the problem did not specifically state that.

Also, the problem purposely avoids specifying any locations that have a zero for any subscript. This simply tests whether the student remembers that subscripts begin at zero.

The solution below exploits incomplete initialization to avoid having to enter each value explicitly.

```c
unsigned char char_values[3][6][4][5] = {
{ /* 0 */
{ /* 0,0 */
{ 0 },
}
},
{ /* 1 */
{ /* 1,0 */
{ 0 }
},
{ /* 1,1 */
{ 0 },
{ 0 }, }
},
{ /* 1,2 */
{ 0 },
{ 0 },
{ 0, 0, 0, 'A' },
{ 0, 0, 0, 0, 'X' }
},
{ /* 1,3 */
{ 0 },
{ 0 },
{ 0, 0, 0, 0363 }
},
{ /* 1,4 */
{ 0 },
{ 0 },
{ 0, 0, 0, '\n' }
},
{ /* 2 */
{ /* 2,0 */
{ 0 }
},
{ /* 2,1 */
{ 0 },
{ 0, 0, 0320 }
},
{ /* 2,2 */
{ 0 },
{ 0, '0' },
{ 0, 0, '\'', },
{ 0, '\121' }
},
{ /* 2,3 */
{ 0 }
},
{ /* 2,4 */
{ 0 },
{ 0 },
{ 0 },
{ 0, '3', 3 }
},
{ /* 2,5 */
{ 0 },
{ 0 },
{ 0 },
{ 0, 0, 0, 0, '}' }
}
},
};
```

### Solution 8.1 arr_init.c

3. This problem is simple because the argument must be a specific size. The test for zero or one is simple, though perhaps not immediately obvious.

```c
/*
** Test a 10 by 10 matrix to see if it is an identity matrix.
*/

#define FALSE 0
#define TRUE 1

int
identity_matrix( int matrix[10][10] )
{
    int row;
    int column;

    /**
     * Go through each of the matrix elements.
     */
    for( row = 0; row < 10; row += 1 ) {
        for( column = 0; column < 10; column += 1 ) {
            /**
             * If the row number is equal to the column number, the
             * value should be 1, else 0.
             */
            if( matrix[ row ][ column ] != ( row == column ) )
                return FALSE;
        }
    }
    return TRUE;
}
```

### Solution 8.3 identity1.c

4. The storage order of the array elements allows a pointer to an integer to be walked sequentially through the elements. Separate counters keep track of the row and column, using the size argument provided. Note that there is no way to check whether the matrix is actually the size indicated by the second argument.

```c
/**
 * Test a square matrix to see if it is an identity matrix.
 */
#define FALSE 0
#define TRUE 1

int identity_matrix( int *matrix, int size )
{
    int row;
    int column;

    /**
     * Go through each of the matrix elements.
     */
    for( row = 0; row < size; row += 1 ) {
        for( column = 0; column < size; column += 1 ) {
            /**
             * If the row number is equal to the column number, the
             * value should be 1, else 0.
             */
            if( *matrix++ != ( row == column ) )
                return FALSE;
        }
    }
    return TRUE;
}
```

Solution 8.4 continued ...

### Solution 8.4 identity2.c

6. If you have some method for the students to submit their programs electronically, giving bonus points for achieving a program that is smaller than some threshold gives students strong motivation to write compact code.

```c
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
    for( i = 0; i < ndim; i++ )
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

    /*
     ** Note that it is not necessary to test for hi < lo
     ** because if this is true, then at least one of the
     ** tests below will fail.
     */
    if( s[i] < lo || s[i] > hi )
        return -1;

    /*
     ** Compute the offset.
     */
    offset *= hi - lo + 1;
    offset += s[i] - lo;

    return offset;
}
return -1;
}
```

### Solution 8.6 subscr1.c

7. This function is very similar to the previous one except that the subscripts must be processed from right to left.

```c
/*
 ** Compute an array offset from a set of subscripts and dimension information.
 */

#include <stdarg.h>
#define reg register

int
array_offset2( reg int *arrayinfo, ... )
{
    reg int ndim;
    reg int hi;
    reg int offset;
    reg int lo;
    reg int *sp;
    int s[10];
    va_list subscripts;

    /*
     ** Check number of dimensions
     */
    ndim = *arrayinfo++;
    if( ndim >= 1 && ndim <= 10 ){

        /*
         ** Copy subscripts to array
         */
    va_start( subscripts, arrayinfo );
    for( offset = 0; offset < ndim; offset += 1 )
        s[offset] = va_arg( subscripts, int );
    va_end( subscripts );

    /**
    ** Compute offset, starting with last subscript and working back
    ** towards the first.
    */
    offset = 0;
    arrayinfo += ndim * 2;
    sp = s + ndim;
    while( ndim-- >= 1 ) {
    /**
    ** Get the limits for the next subscript.
    */
    hi = *--arrayinfo;
    lo = *--arrayinfo;

    /**
    ** Note that it is not necessary to test for hi < lo
    ** because if this is true, then at least one of the
    ** tests below will fail.
    */
    if( *--sp > hi || *sp < lo ) {
        return -1;
    }

    /**
    ** Compute the offset.
    */
    offset *= hi - lo + 1;
    offset += *sp - lo;
    }
    return offset;
}
return -1;
}
```

### Solution 8.7 subscr2.c

8. There are 92 valid solutions. The key to making the program simple is to separate the functionality into separate functions. The search for conflicts is limited to only those rows with queens in them, as described in the comments. Doing this eliminates roughly 3/8 of the work.

```c
/*
** Solve the Eight Queens Problem.
*/
#include <stdio.h>
#define TRUE 1
```

### Solution 8.8
