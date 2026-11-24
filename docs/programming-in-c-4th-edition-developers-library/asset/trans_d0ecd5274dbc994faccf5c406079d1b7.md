

index = bitpat_search (0x1ef4, 0x5, 3);

```c
#include <stdio.h>

#define YES 1
#define NO 0

// Function to determine if an integer is even
int isEven (int number)
{
    int answer;

    if ( number % 2 == 0 )
        answer = YES;
    else
        answer = NO;

    return answer;
}

int main (void)
{
    int isEven (int number);

    if ( isEven (17) == YES )
        printf ("yes");
    else
        printf ("no");

    if ( isEven (20) == YES )
        printf ("yes\n");
    else
        printf ("no\n");

    return 0;
}
```

```c
/* Function to calculate the area and circumference of a
circle, and the volume of a sphere of a given radius */

#include <stdio.h>

#define PI   3.141592654

double area (double r)
{
    return PI * r * r;
}

double circumference (double r)
{
    return 2.0 * PI * r;
}

double volume (double r)
{
    return 4.0 / 3.0 * PI * r * r * r;
}

int main (void)
{
    double area (double r), circumference (double r),
           volume (double r);

    printf ("radius = 1: %.4f %.4f %.4f \n",
            area(1.0), circumference(1.0), volume(1.0));

    printf ("radius = 4.98: %.4f %.4f %.4f \n",
            area(4.98), circumference(4.98), volume(4.98));

    return 0;
}
```

半径 = 1: 3.1416 6.2832 4.1888
半径 = 4.98: 77.9128 31.2903 517.3403

#define MAXIMUM_DATAVALUES 1000

float dataValues[MAXIMUM_DATAVALUES];

for ( i = 0; i < MAXIMUM_DATAVALUES; ++i )
...

if ( index > MAXIMUM_DATAVALUES - 1 )
...

#define MAXIMUM_DATAVALUES 2000

```c
#include <stdio.h>
#define kIntSize 32 // *** machine dependent !!! ***
// Function to rotate an unsigned int left or right
unsigned int rotate (unsigned int value, int n)
{
    unsigned int result, bits;
    /* scale down the shift count to a defined range */
    if ( n > 0 )
        n = n % kIntSize;
    else
        n = -(-n % kIntSize);
    if ( n == 0 )
        result = value;
    else if ( n > 0 ) /* left rotate */
    {
        bits = value >> (kIntSize - n);
        result = value << n | bits;
    }
    else /* right rotate */
    {
        n = -n;
        bits = value << (kIntSize - n) ;
        result = value >> n | bits;
    }
    return result;
}
```

#define TWO_PI 2.0 * 3.141592654

#define PI 3.141592654;

return 2.0 * 3.141592654; * r;

if ( y EQUALS 0 OR y EQUALS value )
...

#define PI 3.141592654
#define TWO_PI 2.0 * PI

#define TWO_PI 2.0 * PI
#define PI 3.141592654

if ( year % 4 == 0 && year % 100 != 0 || year % 400 == 0 )
...

#define IS_LEAP_YEAR year % 4 == 0 && year % 100 != 0 \
|| year % 400 == 0
...
if ( IS_LEAP_YEAR )
...

#define IS_LEAP_YEAR(y) y % 4 == 0 && y % 100 != 0 \
|| y % 400 == 0

if ( IS_LEAP_YEAR ( next_year ) )
...

if ( next_year % 4 == 0 && next_year % 100 != 0 \
|| next_year % 400 == 0 )
...

#define SQUARE(x) ( (x) * (x) )

#define MAX(a,b) ( (a) > (b)) ? (a) : (b) )

#define IS_LOWER_CASE(x) ( ((x) >= 'a') && ((x) <= 'z') )

#define TO_UPPER(x) ( IS_LOWER_CASE (x) ? (x) - 'a' + 'A' : (x) )

while ( *string != '\0' )
{
    *string = TO_UPPER ( *string );
    ++string;
}

#define debugPrintf(...) printf ("DEBUG: " __VA_ARGS__);

debugPrintf ("Hello world!\n");

debugPrintf ("i = %i, j = %i\n", i, j);

printf ("DEBUG: " "Hello world\n");

printf ("DEBUG: Hello world\n");

printf ("Programming in C is fun.\n");

#define printint(var) printf ( # var " = %i\n", var)

printf ("count = %i\n", count);

#define printx(n) printf ("%i\n", x ## n)

#define printx(n) printint(x ## n)

#define INCHES_PER_CENTIMETER 0.394
#define CENTIMETERS_PER_INCH 1 / INCHES_PER_CENTIMETER
#define QUARTS_PER_LITER 1.057
#define LITERS_PER_QUART 1 / QUARTS_PER_LITER
#define OUNCES_PER_GRAM 0.035
#define GRAMS_PER_OUNCE 1 / OUNCES_PER_GRAM
...

```c
/* Program to illustrate the use of the #include statement
Note: This program assumes that definitions are
set up in a file called metric.h     */

#include <stdio.h>
#include "metric.h"

int main (void)
{
    float liters, gallons;

    printf ("*** Liters to Gallons ***\n\n");
    printf ("Enter the number of liters: ");
    scanf ("%f", &liters);

    gallons = liters * QUARTS_PER_LITER / 4.0;
    printf ("%g liters = %g gallons\n", liters, gallons);

    return 0;
}
```

*** 升到加仑 ***

输入升数: 55.75

55.75 升 = 14.73 加仑。

#ifdef UNIX
# define DATADIR "/uxnl/data"
#else
# define DATADIR "/usr\data"
#endif

gcc -D GNUDIR=/c/gnustep program.c

#if OS == 1 /* Mac OS */
...
#elif OS == 2 /* Windows */
...
#elif OS == 3 /* Linux */
...
#else
...
#endif

#if defined (WINDOWS) || defined (WINDOWSNT)
# define BOOT_DRIVE "C:/"
#else
# define BOOT_DRIVE "D:/"
#endif

#define printint(n) printf ("%i\n", x ## n)

enum primaryColor { red, yellow, blue };

enum primaryColor myColor, gregsColor;

enum month { January, February, March, April, May, June,
    July, August, September, October, November, December };

enum direction { up, down, left = 10, right };

```c
// Program to print the number of days in a month
#include <stdio.h>

int main (void)
{
    enum month { January = 1, February, March, April, May, June,
                 July, August, September, October, November, December };
    enum month aMonth;
    int days;

    printf ("Enter month number: ");
    scanf ("%i", &aMonth);

    switch (aMonth) {
    case January:
    case March:
    case May:
    case July:
    case August:
    case October:
    case December:
        days = 31;
        break;

    case April:
    case June:
    case September:
    case November:
        days = 30;
        break;

    case February:
        days = 28;
        break;

    default:
        printf ("bad month number\n");
        days = 0;
        break;
    }

    if ( days != 0 )
        printf ("Number of days is %i\n", days);

    if ( aMonth == february )
        printf ("...or 29 if it's a leap year\n");

    return 0;
}
```

输入月份编号: 5
天数是 31

输入月份编号: 2
天数是 28
...或者如果是闰年则为 29

enum switch { no=0, off=0, yes=1, on=1 };

thisMonth = (enum month) (monthValue - 1);

enum { east, west, south, north } direction;

char text[81], inputLine[81];

Point origin = { 0.0, 0.0 }, currentPoint;

```c
#include <math.h>

double distance (Point p1, Point p2)
{
    double diffx, diffy;

    diffx = p1.x - p2.x;
    diffy = p1.y - p2.y;

    return sqrt (diffx * diffx + diffy * diffy);
}
```

float absoluteValue (float x)
{
 if ( x < 0.0 )
 x = -x;
return x;
}

printf ("%s\n", monthName (aMonth));

$ gcc mod1.c mod2.c main.c -o dbtest

mod2.c:10: mod2.c: In function 'foo':
mod2.c:10: error: 'i' undeclared (first use in this function)
mod2.c:10: error: (Each undeclared identifier is reported only once
mod2.c:10: error: for each function it appears in.)

$ gcc mod1.c mod2.c main.c -o dbtest
$

