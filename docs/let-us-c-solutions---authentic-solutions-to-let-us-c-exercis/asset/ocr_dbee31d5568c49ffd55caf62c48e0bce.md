```
printf ( "Greatest number is: %d\n", great );
return 0 ;
}
```

+   (d) Write a program to receive value of an angle in degrees and check whether sum of squares of sine and cosine of this angle is equal to 1.

Program:

```
/* Determine whether sum of squares of sine and cosine of an angle
is equal to 1 */
# include <stdio.h>
# include <math.h>
int main()
{
int n1, n2, n3 ;
float angle, sum ;
printf ( "\nEnter angle in degrees: " ) ;
scanf ( "%d", &angle ) ;
angle = angle * 3.14 / 180 ;
sum = pow ( sin ( angle ), 2 ) + pow ( cos ( angle ), 2 ) ;
if ( sum == 1 )
printf ( "sum of squares of sin & cos is equal to 1\n" ) ;
else
printf ( "sum of squares of sin & cos is not equal to 1\n" ) ;
return 0 ;
}
```

+   (e) Rewrite the following programs using conditional operators.

```
# include <stdio.h>
int main( )
{
float sal ;
printf ( "Enter the salary" ) ;
scanf ( "%f", &sal ) ;
if ( sal > 25000 && sal <= 40000 )
printf ( "Manager\n" ) ;
else
if ( sal >= 15000 && sal < 25000 )
printf ( "Accountant\n" ) ;
```