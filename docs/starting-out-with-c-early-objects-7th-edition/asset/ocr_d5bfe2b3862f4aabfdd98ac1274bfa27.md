# 4.35 What is wrong with the following switch statement?

```
```c
switch ( grade ) {
    case 'A' :
        printf( "Excellent!\n" );
    case 'B' :
        printf( "Good!\n" );
    case 'C' :
        printf( "Average!\n" );
    case 'D' :
        printf( "Poor!\n" );
    case 'F' :
        printf( "Failure!\n" );
    default :
        printf( "Invalid grade\n" );
} /* end switch */
```
```

# 4.36 What will the following program segment display?

```
```c
int x = 1, y = 10;
switch ( x ) {
    case 1:
        printf( "x is 1\n" );
    case 2:
        printf( "x is 2\n" );
    default:
        printf( "x is not 1 or 2\n" );
} /* end switch */
```
```

# 4.37 Complete the following program skeleton by writing a switch statement that displays "case 1" if the user has entered 1, "case 2" if the user has entered 2, and "case 3" if the user has entered 3. If a number other than 1, 2, or 3 is entered, the program should display an error message.

```
```c
#include <stdio.h>

int main( void )
{
    int number;

    printf( "Enter one of the numbers 1, 2, or 3: " );
    scanf( "%d", &number );

    /* Write the switch statement here. */

    return 0;
}
```
```