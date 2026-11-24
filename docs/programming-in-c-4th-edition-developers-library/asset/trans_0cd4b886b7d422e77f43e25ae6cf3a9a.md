
```
a = 25, b = 5, c = 10, and d = 7
a % b = 0
a % c = 5
a % d = 4
a / d * d + a % d = 25
```

```
// Basic conversions in C

#include <stdio.h>

int main (void)
{
    float   f1 = 123.125, f2;
    int     i1, i2 = -150;
    char    c = 'a';

    i1 = f1;        // floating to integer conversion
    printf ("%f assigned to an int produces %i\n", f1, i1);

    f1 = i2;        // integer to floating conversion
    printf ("%i assigned to a float produces %f\n", i2, f1);

    f1 = i2 / 100;  // integer divided by integer
    printf ("%i divided by 100 produces %f\n", i2, f1);

    f2 = i2 / 100.0;  // integer divided by a float
    printf ("%i divided by 100.0 produces %f\n", i2, f2);

    f2 = (float) i2 / 100;  // type cast operator
    printf ("(float) %i divided by 100 produces %f\n", i2, f2);

    return 0;
}
```

```
123.125000 assigned to an int produces 123
-150 assigned to a float produces -150.000000
-150 divided by 100 produces -1.000000
-150 divided by 100.0 produces -1.500000
(float) -150 divided by 100 produces -1.500000
```

```
f2 = (float) i2 / 100;  // type cast operator
```

| Int | char | 6__05 | alpha_beta_routine |
|---|---|---|---|
| Calloc | Xx | | |
| floating | _1312 | z | |
| ReInitialize | _ | | A$ |

| 123.456 | 0x10.5 | 0X0G1 |
| 0001 | 0xFFFF | 123L |
| 0Xab05 | 0L | -597.25 |
| 123.5e2 | .0001 | +12 |
| 98.6F | 98.7U | 17777s |
| 0996 | -128-12 | 07777 |
| 1234uL | 1.2Fe-7 | 15,000 |
| 1.234L | 197u | 100U |
| 0XABCDEFL | 0xabcu | +123 |

```
(3.31 x 10^-8 x 2.01 x 10^-7) / (7.16 x 10^-6 + 2.01 x 10^-8)
```

```
Next_multiple = 256 + 7 - 256 % 7
= 256 + 7 - 4
= 259
```

```
// Program to calculate the eighth triangular number

#include <stdio.h>

int main ()
{
    int triangularNumber;

    triangularNumber = 1 + 2 + 3 + 4 + 5 + 6 + 7 + 8;

    printf ("The eighth triangular number is %i\n", triangularNumber);

    return 0;
}
```

```
/* Program to calculate the 200th triangular number
   Introduction of the for statement   */

#include <stdio.h>

int main (void)
{
    int  n,  triangularNumber;

    triangularNumber = 0;

    for ( n = 1;  n <= 200;  n = n + 1 )
        triangularNumber = triangularNumber + n;

    printf ("The 200th triangular number is %i\n", triangularNumber);

    return 0;
}
```

```
for ( init_expression; loop_condition; loop_expression )
program statement (or statements)
```

```
triangularNumber = triangularNumber + n;
```

```
// Program to generate a table of triangular numbers

#include <stdio.h>

int main (void)
{
    int n, triangularNumber;

    printf ("TABLE OF TRIANGULAR NUMBERS\n\n");
    printf (" n      Sum from 1 to n\n");
    printf ("---   ----------------\n");

    triangularNumber = 0;

    for ( n = 1; n <= 10; ++n ) {
        triangularNumber += n;
        printf (" %i              %i\n", n, triangularNumber);
    }

    return 0;
}
```

## 三角数表

| n | 1到n的和 |
|---|---|
| 1 | 1 |
| 2 | 3 |
| 3 | 6 |
| 4 | 10 |
| 5 | 15 |
| 6 | 21 |
| 7 | 28 |
| 8 | 36 |
| 9 | 45 |
| 10 | 55 |

```
for ( n = 1; n <= 10; ++n )
{
    triangularNumber += n;
    printf ( " %i          %i\n", n, triangularNumber );
}
```

```
triangularNumber = triangularNumber + n;
```

```
bean_counter = bean_counter - 1
```

```
printf ("%2i \n", n, triangularNumber);
```

```
// Program to calculate triangular number based on user input

#include <stdio.h>

int main (void)
{
    int n, number, triangularNumber;

    printf ("What triangular number do you want? ");
    scanf ("%i", &number);

    triangularNumber = 0;

    for ( n = 1; n <= number; ++n )
        triangularNumber += n;

    printf ("Triangular number %i is %i\n", number, triangularNumber);

    return 0;
}
```

```
What triangular number do you want? 100
Triangular number 100 is 5050
```

```
#include <stdio.h>

int main (void)
{
    int n, number, triangularNumber, counter;

    for ( counter = 1; counter <= 5; ++counter ) {
        printf ("What triangular number do you want? ");
        scanf ("%i", &number);

        triangularNumber = 0;

        for ( n = 1; n <= number; ++n )
            triangularNumber += n;

        printf ("Triangular number %i is %i\n", number, triangularNumber);
    }

    return 0;
}
```

```
What triangular number do you want? 12
Triangular number 12 is 78

What triangular number do you want? 25
Triangular number 25 is 325

What triangular number do you want? 50
Triangular number 50 is 1275

What triangular number do you want? 75
Triangular number 75 is 2850

What triangular number do you want? 83
Triangular number 83 is 3486
```

```
for ( counter = 1; counter <= 5; ++counter )
```

```
For 5 times
{
    Get the number from the user.
    Calculate the requested triangular number.
    Display the result.
}
```

```
for ( i = 0, j = 0; i < 10; ++i )
...
```

```
for ( i = 0, j = 100; i < 10; ++i, j = j - 10 )
...
```

```
for ( int counter = 1; counter <= 5; ++counter )
```

```
for ( int n = 1, triangularNumber = 0; n <= 200; ++n )
triangularNumber += n;
```

```
while ( expression )
program statement (or statements)
```

```
// Program to introduce the while statement

#include <stdio.h>

int main (void)
{
    int count = 1;

    while ( count <= 5 ) {
        printf ( "%i\n", count );
        ++count;
    }

    return 0;
}
```

```
for ( init_expression; loop_condition; loop_expression )
program statement (or statements)
```

```
init_expression;
while ( loop_condition ) {
    program statement (or statements)
    loop_expression;
}
```

```
/* Program to find the greatest common divisor
   of two nonnegative integer values             */

#include <stdio.h>

int main (void)
{
    int u, v, temp;

    printf ("Please type in two nonnegative integers.\n");
    scanf ("%i%i", &u, &v);

    while ( v != 0 ) {
        temp = u % v;
        u = v;
        v = temp;
    }

    printf ("Their greatest common divisor is %i\n", u);

    return 0;
}
```

```
Please type in two nonnegative integers.
150 35
Their greatest common divisor is 5
```

```
Please type in two nonnegative integers.
1026 405
Their greatest common divisor is 27
```

```
// Program to reverse the digits of a number

#include <stdio.h>

int main (void)
{
    int number, right_digit;

    printf ("Enter your number.\n");
    scanf ("%i", &number);

    while ( number != 0 ) {
        right_digit = number % 10;
        printf ("%i", right_digit);
        number = number / 10;
    }

    printf ("\n");

    return 0;
}
```

```
do
    program statement (or statements)
while ( loop_expression );
```

```
// Program to reverse the digits of a number

#include <stdio.h>

int main ()
{
    int number, right_digit;

    printf ("Enter your number.\n");
    scanf ("%i", &number);

    do {
        right_digit = number % 10;
        printf ("%i", right_digit);
        number = number / 10;
    }
    while ( number != 0 );

    printf ("\n");
    return 0;
}
```

```
5! = 5 x 4 x 3 x 2 x 1 = 120
```

```
#include <stdio.h>
int main(void){
    int n,two_to_the_n;
    printf("TABLE OF POWERS OF TWO\n\n");
    printf(" n       2 to the n\n");
    printf("---     ----------------\n");
    two_to_the_n=1;
    for(n=0;n<=10;++n){
        printf("%3i     %13i\n",n,two_to_the_n); two_to_the_n*=2;}
    return 0;}
```

```
printf ("%-2i \n", n, triangularNumber);
```

```
#include <stdio.h>

int main (void)
{
    int dollars, cents, count;

    for ( count = 1; count <= 10; ++count ) {
        printf ( "Enter dollars: " );
        scanf ( "%i", &dollars );
        printf ( "Enter cents: " );
        scanf ( "%i", &cents );
        printf ( "$%i.%.2i\n\n", dollars, cents );
    }

    return 0;
}
```

