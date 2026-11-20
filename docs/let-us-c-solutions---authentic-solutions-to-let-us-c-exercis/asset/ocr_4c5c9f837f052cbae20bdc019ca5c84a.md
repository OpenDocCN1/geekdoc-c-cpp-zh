```
int d, a, b, c;
printf ( "\nEnter any two numbers: " );
scanf ( "%d %d", &a, &b ) ;
d = MEAN ( a, b ) ; /* Macro substitution */
printf ( "Mean is %d\n", d ) ;
printf ( "\nEnter any number: " );
scanf ( "%d", &a ) ;
d = ABS ( a ) ;
printf ( "Absolute value is %d\n", d ) ;
fflush ( stdin ) ;
printf ( "\nEnter any upper case character: " );
scanf ( "%c", &ch ) ;
ch = TOLOWER ( ch ) ;
printf ( "Lower case character is %c\n", ch ) ;
printf ( "\nEnter any three numbers: " );
scanf ( "%d %d %d", &a, &b, &c ) ;
d = BIG ( a, b, c ) ;
printf ( "Big number is: %d\n", d ) ;
return 0 ;
}
```

(c) Write macro definitions with arguments for calculation of Simple Interest and Amount. Store these macro definitions in a file “interest.h”. Include this file in your program, and use the macro definitions for calculating Simple Interest and Amount.

# Program:

```
/* interest.h */
/* Storing the macro definitions of Simple Interest and Amount in
the “interest.h” header file */
#define SI( p, n, r ) ( p * n * r / 100 )
#define AMT( p, SI ) ( p + SI )
```

```
/* Main Program to calculate simple interest and amount by
including “interest.h” header file*/
# include <stdio.h>
# include "interest.h"
int main()
{
```