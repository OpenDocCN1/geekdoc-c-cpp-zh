```
** Generate the next birthday.
*/
birthdays[ i ] = rand() % 365;

/**
 * See if it matches any of the existing
 * ones; quit as soon as we find a match.
 */
for ( j = 0; !match && j < i; j = j + 1 )
    if ( birthdays[ i ] == birthdays[ j ] )
        match = TRUE;

}

/**
 * Count the results.
 */
if ( match )
    total_matches += 1;
}

printf( "The odds of any two people in a group of %d\n"
    "having the same birthday are %g\n", n_students,
    (double)total_matches / TRIALS );

free( birthdays );
}
```

10. The only difference between this program and the algorithm described is that the sorted part of the array begins with one element in it.

```
/**
 * Do an insertion sort to order the elements in an array.
 */
#include <stdio.h>
#include <assert.h>
#include <malloc.h>

void
insertion_sort( void *base, size_t n_elements, size_t el_size,
    int (*compare)( void const *x, void const *y ) )
{
    char    *array;
    char    *temp;
    int     i;
    int     next_element;

    /**
     * Copy base address into a char * so we can do pointer arithmetic.
     * Then get a temporary array large enough to hold a single element.
     */
```