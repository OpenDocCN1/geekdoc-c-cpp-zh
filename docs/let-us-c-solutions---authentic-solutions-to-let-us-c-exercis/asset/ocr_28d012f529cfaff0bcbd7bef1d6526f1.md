```
{
   return ( ( ( struct library * ) f ) -> accno -
          ( ( struct library * ) ff ) -> accno ) ;
}
void linkfloat( )
{
   float a = 0, *b ;
   b = &a ;
   a = *b ;
}
```

(g) Define a function that compares two given dates. To store a date, use a structure that contains three members namely day, month and year. If the dates are equal the function should return 0, otherwise it should return 1.

# Program:

```
/* Create Date structure and compare the dates */
#include <stdio.h>
#include <stdlib.h>
struct date
{
   int day, month, year ;
};
int check_date ( struct date *dt ) ;
int main( )
{
   int chkdt ;
   struct date d1, d2 ;
   /* Input the dates to be compared */
   printf ( "\nEnter the dates to be compared: " ) ;
   chkdt = check_date ( &d1 ) ;
   if ( chkdt == 0 )
      exit ( 0 ) ;
   fflush ( stdin ) ;
   chkdt = check_date ( &d2 ) ;
   if ( chkdt == 0 )
      exit ( 0 ) ;
   /*Compare the two structures*/
   if ( ( d1.day == d2.day ) && ( d1.month == d2.month )
      && ( d1.year == d2.year ) )
```