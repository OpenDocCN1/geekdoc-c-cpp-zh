```
** Process each number from 3 to as many as the sieve holds. (Note: the
** loop is terminated from inside.)
*/
for( number = 3 ; number += 2 ) {
    /**
    * Set the pointer to the proper element in the sieve, and stop
    * the loop if we've gone too far.
    */
    sp = &sieve[ 0 ] + ( number - 3 ) / 2;
    if( sp >= &sieve[ SIZE ] )
        break;

    /**
    * Now advance the pointer by multiples of the number and set
    * each subsequent entry FALSE.
    */
    while( sp += number, sp < &sieve[ SIZE ] )
        *sp = FALSE;
}

/**
* Go through the entire sieve now and print the numbers corresponding
* to the locations that remain TRUE.
*/
printf( "2\n" );
for( number = 3, sp = &sieve[ 0 ];
    sp < &sieve[ SIZE ];
    number += 2, sp++ )
    if( *sp )
        printf( "%d\n", number );
}
return EXIT_SUCCESS;
}
```

# Solution 6.4

5. This program also computes only the odd numbers, so the bit array is half the size that it would otherwise be. Note the use of CHAR_BIT in the declaration of SIZE to get the number of bits per character. The addition of one in this declaration ensures that enough characters appear in the array even if the number of bits required is not evenly divisible by CHAR_BIT. The initial loop to set the entire array TRUE could have been done bit by bit, but it is faster to do it byte by byte. It would be faster still if the array were declared as integers, however when you called the bit array functions you would have to cast the argument to a character pointer.

```
/*
** Sieve of Eratosthenes -- compute prime numbers using a bit array.
*/
#include <stdio.h>
#include <stdlib.h>
```

# Solution 6.5