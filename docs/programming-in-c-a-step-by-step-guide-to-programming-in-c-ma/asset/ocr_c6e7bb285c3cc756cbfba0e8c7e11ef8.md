```
/* Evaluation of expressions */
{
float a, b, c, x, y, z;
a=20;
b=2;
c=-23;
x = a + b / (3 + c * 4 - 1);
y = a - b / (3 + c) * (4 - 1);
z = a - ( b / (3 + c) * 2 ) - 1;
printf( "x=%f\n", x);
printf( "y=%f\n", y);
printf( "z=%f\n", z);
}
```

Execute the above program and observe the result.

# Program 2.7: Program to convert seconds to minutes and seconds

```
#include <stdio.h>
#define SEC_PER_MIN 60 // seconds in a minute
int main(void)
{
int sec, min, left;

printf("Convert seconds to minutes and seconds!\n"); printf("Enter the number of seconds you wish to convert.\n");
scanf("%d", &sec);*number of seconds is read in
```