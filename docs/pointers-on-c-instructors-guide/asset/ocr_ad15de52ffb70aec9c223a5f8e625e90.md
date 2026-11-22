```
};
#define N_TRANSACTIONS  ( sizeof( function ) / sizeof( function[ 0 ] ) )

/**
 * Invoke the proper function to perform a transaction (this is where the
 * switch statement used to be).
 */
if( transaction->type < 0 || transaction_type >= N_TRANSACTIONS )
    printf( "Illegal transaction type\n" );
else
    function[ transaction->type ]( list, &current, transaction );
```

# Solution 13.3

Note that the solution is considerably longer than the original code. This is primarily due to the overhead of creating a function to perform a one-line-of-code task. As the number of transactions grows, though, the jump table combined with the separate transaction functions will be more manageable than a large switch statement.

+   4. This function is patterned after the qsort function provided in the ANSI C library. The only two tricks are locating the beginning of each array element and interchanging two elements. The element length is used for both tasks.

```
/*
 ** Sort an array of arbitrary fixed-length elements.  The caller passes a
 ** pointer to a function which compares two elements.
 */

/*
 ** Exchange two elements with each other.
 */
swap( char *i, char *j, int recsize )
{
    char    x;

    while( recsize-- > 0 ) {
        x = *i;
        *i++ = *j;
        *j++ = x;
    }
}

/*
 ** Sort the array.
 */
void sort( char *base, int nel, int recsize, int (*comp)( char *, char * ) )
{
    reg    char    *i;
    reg    char    *j;
    reg    char    *last;
```

# Solution 13.4