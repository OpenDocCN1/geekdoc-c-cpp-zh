such occurrences are ea, ea, ui.

# Program:

```
/* Check for 2 vowels in succession */
# include <stdio.h>
int main()
{
 char str[ 80 ] ;
 int count = 0 ;
 char *s = str ;

printf ( "\nEnter the string:\n" ) ;
gets ( str ) ;
while ( *s )
{
 if ( *s == 'a' || *s == 'e' || *s == 'i' || *s == 'o' || *s == 'u' )
 {
 s++ ;
 if ( *s == 'a' || *s == 'e' || *s == 'i' || *s == 'o' ||
 *s == 'u' )
 count ++ ;
 }
 s++ ;
 }
printf ( "No. of occurrences: %d\n", count ) ;
return 0 ;
}
```

(f) Write a program that receives an integer (less than or equal to nine digits in length) and prints out the number in words. For example, if the number input is 12342, then the output should be Twelve Thousand Three Hundred Forty Two.

# Program:

```
/* Convert number to words */
#include<stdio.h>
void convert ( long, char [] ) ;
char *one[] = {
 "", "One","Two","Three", "Four","Five",
```