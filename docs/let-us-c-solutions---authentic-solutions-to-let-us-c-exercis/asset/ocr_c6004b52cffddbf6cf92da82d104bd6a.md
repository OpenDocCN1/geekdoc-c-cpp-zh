# [D] Point out the error, if any, in the following programs: [5 Marks, 1 Mark each]

Use == instead of =
'then' : undeclared identifier
Syntax error: missing ';' before '.'.
No Error.
No Error.

# [E] Attempt the following questions: [20 Marks, 5 Marks each]

(1) Write a program to calculate the sum of the following series:

1! 2! + 2! 3! + 3! 4! + 4! 5! + ...... + 9! 10!

```
#include <stdio.h>
int main( )
{
    int i, j ;
    float prod1, prod2, term, s ;
    s = 0 ;
    for ( i = 1 ; i <= 10 ; i++ )
    {
        prod1 = 1 ;
        for ( j = 1 ; j <= i ; j++ )
            prod1 = prod1 * j ;
        prod2 = prod1 * j ;
        term = prod1 * prod2 ;
        s = s + term ;
    }
    printf ( "sum of series = %f\n", s ) ;
    return 0 ;
}
```

(2) Write a program to enter the numbers till the user wants and at the end it should display the count of positive, negative and zeros entered.

```
#include <stdio.h>
int main( )
{
}
```