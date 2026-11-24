

```c
if ( expression == value1 )
{
   program statement
   program statement
   ...
}
else if ( expression == value2 )
{
   program statement
   program statement
   ...
}
...
else if ( expression == valuen )
{
   program statement
   program statement
   ...
}
else
{
   program statement
   program statement
   ...
}
```

```c
/* Program to evaluate simple expressions of the form
   value operator value         */

#include <stdio.h>

int main (void)
{
   float value1, value2;
   char operator;

   printf ("Type in your expression.\n");
   scanf ("%f %c %f", &value1, &operator, &value2);

   switch (operator)
   {
      case '+':
         printf ("%.2f\n", value1 + value2);
         break;
      case '-':
         printf ("%.2f\n", value1 - value2);
         break;
      case '*':
         printf ("%.2f\n", value1 * value2);
         break;
      case '/':
         if ( value2 == 0 )
            printf ("Division by zero.\n");
         else
            printf ("%.2f\n", value1 / value2);
         break;
      default:
         printf ("Unknown operator.\n");
         break;
   }

   return 0;
}
```

请输入您的表达式。
178.99 - 326.8
-147.81

```c
switch (operator)
{
    ...
    case '*':
    case 'x':
        printf ("%.2f\n", value1 * value2);
        break;
    ...
}
```

```c
// Program to generate a table of prime numbers

#include <stdio.h>

int main (void)
{
    int  p, d;
    _Bool isPrime;

    for ( p = 2;  p <= 50;  ++p ) {
        isPrime = 1;

        for ( d = 2;  d < p;  ++d )
            if ( p % d == 0 )
                isPrime = 0;

        if ( isPrime != 0 )
            printf ("%i  ", p);
    }

    printf ("\n");
    return 0;
}
```

```c
if ( 100 )
printf ("This will always be printed.\n");
```

```c
while ( char != 'e' && count != 80 )
```

```c
// Program to generate a table of prime numbers

#include <stdio.h>
#include <stdbool.h>

int main (void)
{
    int  p, d;
    bool isPrime;

    for ( p = 2;  p <= 50;  ++p )  {
        isPrime =  true;

        for ( d = 2;  d < p;  ++d  )
            if ( p % d == 0 )
                isPrime =  false;

        if ( isPrime !=  false )
            printf ( "%i ",  p);
    }

    printf ( "\n" );
    return 0;
}
```

```c
condition ? expression1 : expression2
```

```c
sign = ( number < 0 ) ? -1 : (( number == 0 ) ? 0 : 1);
```

```c
printf("Sign = %i\n", ( number < 0 ) ? -1 : ( number == 0 ) ? 0 : 1);
```

开始计算
10 S           将累加器设置为 10
= 10.000000    累加器的内容
2 /            除以 2
= 5.000000     累加器的内容
55 -           减去 55
-50.000000
100.25 S       将累加器设置为 100.25
= 100.250000
4 *            乘以 4
= 401.000000
0 E            结束程序
= 401.000000
计算结束。

```c
for ( i = 0; i < 100; ++i )
sum += grades[i];
```

```c
next_value = sorted_data[(low + high) / 2];
```

```c
int values[10];

values[0] = 197;
values[2] = -100;
values[5] = 350;
values[3] = values[0] + values[5];
values[9] = values[5] / 10;
--values[2];
```

```c
#include <stdio.h>

int main (void)
{
    int values[10];
    int index;

    values[0] = 197;
    values[2] = -100;
    values[5] = 350;
    values[3] = values[0] + values[5];
    values[9] = values[5] / 10;
    --values[2];

    for ( index = 0; index < 10; ++index )
        printf ( "values[%i] = %i\n", index, values[index] );

    return 0;
}
```

values[0] = 197
values[1] = -2
values[2] = -101
values[3] = 547
values[4] = 4200224
values[5] = 350
values[6] = 4200326
values[7] = 4200224
values[8] = 86000872
values[9] = 35

```c
#include <stdio.h>

int main (void)
{
    int ratingCounters[11], i, response;

    for ( i = 1; i <= 10; ++i )
        ratingCounters[i] = 0;

    printf ("Enter your responses\n");

    for ( i = 1; i <= 20; ++i ) {
        scanf ("%i", &response);

        if ( response < 1 || response > 10 )
            printf ("Bad response: %i\n", response);
        else
            ++ratingCounters[response];
    }

    printf ("\n\nRating  Number of Responses\n");
    printf ("------------------\n");

    for ( i = 1; i <= 10; ++i )
        printf ("%4i%14i\n", i, ratingCounters[i]);

    return 0;
}
```

请输入您的响应

+   6
+   5
+   8
+   3
+   9
+   6
+   5
+   7
+   15

错误的响应：15

+   5
+   5
+   1
+   7
+   4
+   10
+   5
+   5
+   6
+   8
+   9

| 评级 | 响应数量 |
|--------|---------------------|
| 1 | 1 |
| 2 | 0 |
| 3 | 1 |
| 4 | 1 |
| 5 | 6 |
| 6 | 3 |
| 7 | 2 |
| 8 | 2 |
| 9 | 2 |
| 10 | 1 |

```c
// Program to generate the first 15 Fibonacci numbers
#include <stdio.h>

int main (void)
{
    int Fibonacci[15], i;

    Fibonacci[0] = 0;   // by definition
    Fibonacci[1] = 1;   // ditto

    for ( i = 2;  i < 15;  ++i )
        Fibonacci[i] = Fibonacci[i-2] + Fibonacci[i-1];

    for ( i = 0;  i < 15;  ++i )
        printf( "%i\n", Fibonacci[i] );

    return 0;
}
```

```c
#include <stdio.h>
#include <stdbool.h>

// Modified program to generate prime numbers

int main (void)
{
    int p, i, primes[50], primeIndex = 2;
    bool isPrime;

    primes[0] = 2;
    primes[1] = 3;

    for ( p = 5; p <= 50; p = p + 2 ) {
        isPrime = true;

        for ( i = 1; isPrime && p / primes[i] >= primes[i]; ++i )
            if ( p % primes[i] == 0 )
                isPrime = false;

        if ( isPrime == true ) {
            primes[primeIndex] = p;
            ++primeIndex;
        }
    }

    for ( i = 0; i < primeIndex; ++i )
        printf( "%i ", primes[i]);

    printf( "\n");

    return 0;
}
```

```c
int counters[5] = { 0, 0, 0, 0, 0 };
```

```c
int integers[5] = { 0, 1, 2, 3, 4 };
```

```c
char letters[5] = { 'a', 'b', 'c', 'd', 'e' };
```

```c
float sample_data[500] = { 100.0, 300.0, 500.5 };
```

```c
float sample_data[500] = { [2] = 500.5, [1] = 300.0, [0] = 100.0 };
```

```c
int x = 1233;
int a[10] = { [9] = x + 1, [2] = 3, [1] = 2, [0] = 1 };
```

```c
#include <stdio.h>

int main (void)
{
    int array_values[10] = { 0, 1, 4, 9, 16 };
    int i;

    for ( i = 5; i < 10; ++i )
        array_values[i] = i * i;

    for ( i = 0; i < 10; ++i )
        printf ("array_values[i] = %i\n", i, array_values[i] );

    return 0;
}
```

array_values[0] = 0
array_values[1] = 1
array_values[2] = 4
array_values[3] = 9
array_values[4] = 16
array_values[5] = 25
array_values[6] = 36
array_values[7] = 49
array_values[8] = 64
array_values[9] = 81

```c
#include <stdio.h>
int main (void)
{
    char word[] = { 'H', 'e', 'l', 'l', 'o', '!' };
    int i;
    for ( i = 0; i < 6; ++i )
        printf ( "%c", word[i] );
    printf ( "\n" );
    return 0;
}
```

```c
float sample_data[] = { [0] = 1.0, [49] = 100.0, [99] = 200.0 };
```

```c
// Program to convert a positive integer to another base

#include <stdio.h>

int main (void)
{
    const char baseDigits[16] = {
        '0', '1', '2', '3', '4', '5', '6', '7',
        '8', '9', 'A', 'B', 'C', 'D', 'E', 'F' };
    int     convertedNumber[64];
    long int numberToConvert;
    int     nextDigit, base, index = 0;

    // get the number and the base
    printf ("Number to be converted? ");
    scanf ("%ld", &numberToConvert);
    printf ("Base? ");
    scanf ("%i", &base);

    // convert to the indicated base
    do {
        convertedNumber[index] = numberToConvert % base;
        ++index;
        numberToConvert = numberToConvert / base;
    }
    while ( numberToConvert != 0 );

    // display the results in reverse order
    printf ("Converted number = ");

    for ( --index; index >= 0; --index ) {
        nextDigit = convertedNumber[index];
        printf ("%c", baseDigits[nextDigit]);
    }

    printf ("\n");
    return 0;
}
```

