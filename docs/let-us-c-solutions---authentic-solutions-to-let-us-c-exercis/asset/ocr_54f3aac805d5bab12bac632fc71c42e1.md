```
int n, a, b, num ;
long int revnum = 0 ;
printf ( "\nEnter a 5-digit number <= 32767." ) ;
scanf ( "%d", &n ) ;
num = n ;
a = n % 10 ;      /* last digit */
n = n / 10 ;      /* remaining digits */
revnum = revnum + a * 10000L ;
a = n % 10 ;      /* 4 th digit */
n = n / 10 ;      /* remaining digits */
revnum = revnum + a * 1000 ;
a = n % 10 ;      /* 3 rd digit */
n = n / 10 ;      /* remaining digits */
revnum = revnum + a * 100 ;
a = n % 10 ;      /* 2 nd digit */
n = n / 10 ;      /* remaining digits */
revnum = revnum + a * 10 ;
a = n % 10 ;      /* 1 st digit */
revnum = revnum + a ;
if ( revnum == num )
   printf ( "Given No. & its reversed number are equal\n" ) ;
else
   printf ( "Given No. & its reversed number are not equal\n" ) ;
return 0 ;
}
```

(b) If ages of Ram, Shyam and Ajay are input through the keyboard, write a program to determine the youngest of the three.

# Program:

```
/* Find the youngest amongst three friends */
# include <stdio.h>
int main( )
{
   int r, s, a, young ;
   printf ( "\nEnter age of Ram, Shyam and Ajay: " ) ;
   scanf ( "%d %d %d", &r, &s, &a ) ;
   if ( r < s )
   {
      if ( r < a )
         young = r ;
```