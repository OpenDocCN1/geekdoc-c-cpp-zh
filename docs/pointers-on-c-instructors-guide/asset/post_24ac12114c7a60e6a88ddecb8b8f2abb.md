
    return EXIT_FAILURE;
}
}

## Solution 16.1 age.c

- 3. The biggest problem with this is the rounding required to show which number the hour hand is actually closer to.

```c
/*
** Give the current time as a young child would.
*/
#include <time.h>
#include <stdlib.h>
#include <stdio.h>

int
main()
{
    time_t      now;
    struct tm   *tm;
    int         hour;
    int         minute;

/* Get current hour and minute.
*/
now = time( NULL );
tm = localtime( &now );
hour = tm->tm_hour;
minute = tm->tm_min;

/* Round and normalize the hour, convert the minute, and then print them.
*/
if( minute >= 30 )
    hour += 1;
hour %= 12;
if( hour == 0 )
    hour = 12;
minute += 2;
minute /= 5;
if( minute == 0 )
    minute = 12;

printf( "The big hand is on the %d, and the little hand is on the %d.\n",
        minute, hour );

return EXIT_SUCCESS;
}
```

## Solution 16.3 clock.c

- 4. The month and year must be adjusted to the proper range, and a time other than midnight should be chosen to avoid ambiguity. Other than that, the program is straightforward. On a Silicon Graphics Indy, the range of valid dates handled by this program is December 14, 1901 through January 18, 2038. This suggests that the reason time_t is defined as a signed quantity is so that it can represent 68 years before 1970 as well as 68 years after 1970.

```c
/*
 ** Read a month, day, and year from the command line and determine the day of
 ** the week for that date.
 */
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

char *month[] = { "January", "February", "March", "April", "May", "June",
                  "July", "August", "September", "October", "November", "December"
                };

char *day[] = { "Sunday", "Monday", "Tuesday", "Wednesday", "Thursday",
                "Friday", "Saturday"
              };

int
main( int ac, char **av )
{
    struct tm   tm;

    if( ac != 4 ){
        fputs( "Usage: day_of_week month day year\n", stderr );
        exit( EXIT_FAILURE );
    }

/*
 ** Store the arguments in the struct tm variable.
 */
    tm.tm_sec = 0;
    tm.tm_min = 0;
    tm.tm_hour = 12;
    tm.tm_mday = atoi( av[ 2 ] );
    tm.tm_mon = atoi( av[ 1 ] ) - 1;
    tm.tm_year = atoi( av[ 3 ] ) - 1900 ;
    tm.tm_isdst = 0;

/*
 ** Normalize it, then print the answer.
 */
    mktime( &tm );
    printf( " %s %d, %d is a %s\n", month[ tm.tm_mon ], tm.tm_mday,
            tm.tm_year + 1900, day[ tm.tm_wday ] );

    return EXIT_SUCCESS;
}
```

- 5. The most common mistake in this program is to use the temperature directly rather than Δr.

```c
/* Compute wind chill given the temperature in degrees Celsius and wind velocity in meters per second.
 */
#include <math.h>

#define A 10.45
#define B 10.0
#define C -1.0
#define X 1.78816

double
wind_chill( double temp, double velocity )
{
    temp = 33 - temp;
    return 33 - ( ( A + B * sqrt( velocity ) + C * velocity ) * temp ) /
           ( A + B * sqrt( X ) + C * X );
}
```

- 6. There are several common errors: passing the number of payments argument as an integer to pow; failing to convert the years and interest to their monthly equivalents; failing to convert the interest to a decimal; and failing to round to the nearest penny.

```c
/* Compute the monthly mortgage payment given the loan amount, annual interest rate, and loan term.
 */
#include <math.h>

double
payment( double amount, double interest, int periods )
{
    interest /= 1200;
    periods *= 12;
    amount = amount * interest /
             ( 1 - pow( 1 + interest, (double) ( -periods ) ) );
    return floor( amount * 100 + 0.5 ) / 100;
}
```

- 8. sscanf will no longer work, as there may be any number of ages. Instead, we will use strtol.

```c
/* Compute the average age of family members. Each line of input is for one family; it contains the ages of all family members.
 */
#include <stdio.h>
#include <stdlib.h>

int
main()
{
    char    buffer[ 512 ];

    /*
    ** Get the input one line at a time.
    */
    while( fgets( buffer, 512, stdin ) != NULL ) {
        char    *bp;
        int     members;
        long    sum;
        long    age;

        /*
        ** Decode the ages, one by one.
        */
        sum = 0;
        members = 0;

        bp = buffer;
        while( ( age = strtol( bp, &bp, 10 ) ) > 0 ) {
            members += 1;
            sum += age;
        }

        if( members == 0 )
            continue;

        /*
        ** Compute the average and print the results.
        */
        printf( "%5.2f: %s", (double)sum / members, buffer );
    }
}
```

## Solution 16.8

- 9. The answers are surprising: In a group of 30 people, the odds are around 70% that at least two of them share a birthday. It only takes a group of around 23 to get even odds. This program, on the other hand, is unremarkable.

```c
/*
** Determine the odds of two people in a class of 30 having the same birthday.
*/
#include <stdio.h>
#include <malloc.h>
#include <assert.h>
#include <time.h>

#define TRUE 1
#define FALSE 0

#define TRIALS 10000

int
main( int ac, char **av )
{
    int n_students = 30;
    int *birthdays;
    int test;
    int match;
    int total_matches = 0;

    /*
     * See how many students in the class (default 30).
     */
    if( ac > 1 ) {
        n_students = atoi( av[ 1 ] );
        assert( n_students > 0 );
    }

    /*
     * Seed the random number generator.
     */
    srand( ( unsigned int )time( 0 ) );

    /*
     * Allocate an array for the students' birthdays.
     */
    birthdays = ( int * )malloc( n_students * sizeof( int ) );
    assert( birthdays != NULL );

    /*
     * Run the tests a bunch of times!
     */
    for( test = 0; test < TRIALS; test += 1 ) {

        /*
         * Generate the birthdays and check for matches.
         */
        match = FALSE;
        for( i = 0; i < n_students && !match; i += 1 ) {
            int j;
        }

        /*
         * Generate the next birthday.
         */
        birthdays[ i ] = rand() % 365;

        /*
         * See if it matches any of the existing
         * ones; quit as soon as we find a match.
         */
        for ( j = 0; !match && j < i; j = j + 1 )
            if ( birthdays[ i ] == birthdays[ j ] )
                match = TRUE;

        }

        /*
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

## Solution 16.9

- 10. The only difference between this program and the algorithm described is that the sorted part of the array begins with one element in it.

```c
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
    array = base;
    temp = malloc( el_size );
    assert( temp != NULL );

    /*
    ** The first element in the array is already sorted. Insert the
    ** remaining ones one by one.
    */
    for( next_element = 1; next_element < n_elements; next_element += 1 ){
        char *i_ptr = array;
        char *next_ptr = array + next_element * el_size;

    /*
    ** Find the right place to insert the next element.
    */
    for( i = 0; i < next_element; i += 1, i_ptr += el_size )
        if( compare( next_ptr, i_ptr ) < 0 )
            break;

    /*
    ** If we went all the way to the end of the sorted part of the
    ** array, then the next element should go after those that are
    ** already sorted. That's where it is right now, so we're done.
    */
    if( i == next_element )
        continue;

    /*
    ** Otherwise, we must insert the next element before the one
    ** that i points to. First, copy the next element into the
    ** temporary array.
    */
    memcpy( temp, next_ptr, el_size );

    /*
    ** Now copy the elements from i to the end of the sorted part of
    ** the array to the right one place.
    */
    memmove( i_ptr + el_size, i_ptr, ( next_element - i ) * el_size );

    /*
    ** Finally, the next element is inserted.
    */
    memcpy( i_ptr, temp, el_size );
    }

    free( temp );
}
```
