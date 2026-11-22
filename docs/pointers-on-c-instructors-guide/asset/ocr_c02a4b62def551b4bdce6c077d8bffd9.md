# ## 4.2 Programming Exercises

2. This solution exploits the fact that two is the only even number that is prime. Other than that, it is pretty simplistic.

```
```c
/*
** Compute and print all the prime numbers from 1 to 100.
*/
#include <stdio.h>

int
main()
{
    int     number;
    int     divisor;

    /*
    ** One and two are easy.
    */
    printf( "1\\n2\\n" ) ;

    /*
    ** No other even numbers are prime; look at the remaining odd ones.
    */
    for( number = 3; number <= 100; number = number + 2 ){
        /*
        ** See if any divisor from 3 up to the number evenly divides the
        ** number.
        */
        for( divisor = 3; divisor < number; divisor = divisor + 2 ){
            if( number % divisor == 0 )
                break;
        }

        /*
        ** If the loop above stopped because the divisor got too big,
        ** we've got a prime.
        */
        if( divisor >= number )
            printf( "%d\\n", number );
    }
}
```
```

3. The program should look for numbers that are not a triangle at all: negative numbers and disconnected lines such as 25, 1, and 1. If they're sharp, they will also look for degenerate triangles such as 10, 6, and 4, which have no area and are thus really just a line. The program should use floating-point numbers, since there is no reason why a triangle must have sides of integral length. The logic is greatly simplified by sorting the three numbers before trying to classify them.