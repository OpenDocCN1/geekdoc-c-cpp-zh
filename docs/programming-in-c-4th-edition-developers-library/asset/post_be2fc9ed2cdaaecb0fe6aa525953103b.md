
```c
#include <stdio.h>

void multiplyBy2 (float array[], int n)
{
    int i;

    for ( i = 0; i < n; ++i )
        array[i] *= 2;
}

int main (void)
{
    float floatVals[4] = { 1.2f, -3.7f, 6.2f, 8.55f };
    int i;
    void multiplyBy2 (float array[], int n);

    multiplyBy2 (floatVals, 4);

    for ( i = 0; i < 4; ++i )
        printf ("%.2f ", floatVals[i]);

    printf ("\n");

    return 0;
}
```

```c
// Program to sort an array of integers into ascending order

#include <stdio.h>

void sort (int a[], int n)
{
    int i, j, temp;

    for ( i = 0; i < n - 1; ++i )
        for ( j = i + 1; j < n; ++j )
            if ( a[i] > a[j] ) {
                temp = a[i];
                a[i] = a[j];
                a[j] = temp;
            }
}

int main (void)
{
    int i;
    int array[16] = { 34, -5, 6, 0, 12, 100, 56, 22,
                    44, -3, -9, 12, 17, 22, 6, 11 };
    void sort (int a[], int n);

    printf ("The array before the sort:\n");

    for ( i = 0; i < 16; ++i )
        printf ("%i ", array[i]);

    sort (array, 16);

    printf ("\n\nThe array after the sort:\n");

    for ( i = 0; i < 16; ++i )
        printf ("%i ", array[i]);

    printf ("\n");

    return 0;
}
```

The array before the sort:

34 -5 6 0 12 100 56 22 44 -3 -9 12 17 22 6 11

The array after the sort:

-9 -5 -3 0 6 6 11 12 12 17 22 22 34 44 56 100

```c
scalarMultiply (measured_values, constant);
```

```c
int array_values[100] [50]
```

```c
#include <stdio.h>

int main (void)
{
    void scalarMultiply (int matrix[3][5], int scalar);
    void displayMatrix (int matrix[3][5]);
    int  sampleMatrix[3][5] =
    {
        { 7, 16, 55, 13, 12 },
        { 12, 10, 52, 0, 7 },
        { -2, 1, 2, 4, 9 }
    };

    printf ("Original matrix:\n");
    displayMatrix (sampleMatrix);

    scalarMultiply (sampleMatrix, 2);

    printf ("\nMultiplied by 2:\n");
    displayMatrix (sampleMatrix);

    scalarMultiply (sampleMatrix, -1);

    printf ("\nThen multiplied by -1:\n");
    displayMatrix (sampleMatrix);

    return 0;
}

// Function to multiply a 3 x 5 array by a scalar
void scalarMultiply (int matrix[3][5], int scalar)
{
    int row, column;

    for ( row = 0; row < 3; ++row )
        for ( column = 0; column < 5; ++column )
            matrix[row][column] *= scalar;
}

void displayMatrix (int matrix[3][5])
{
    int row, column;

    for ( row = 0; row < 3; ++row ) {
        for ( column = 0; column < 5; ++column )
            printf ( "%5i", matrix[row][column] );

        printf ( "\n" );
    }
}
```

Original matrix:

| 7 | 16 | 55 | 13 | 12 |
|---|---|---|---|---|
| 12 | 10 | 52 | 0 | 7 |
| -2 | 1 | 2 | 4 | 9 |

Multiplied by 2:

| 14 | 32 | 110 | 26 | 24 |
|---|---|---|---|---|
| 24 | 20 | 104 | 0 | 14 |
| -4 | 2 | 4 | 8 | 18 |

Then multiplied by -1:

| -14 | -32 | -110 | -26 | -24 |
|---|---|---|---|---|
| -24 | -20 | -104 | 0 | -14 |
| 4 | -2 | -4 | -8 | -18 |

```c
#include <stdio.h>

int main (void)
{
    void scalarMultiply (int nRows, int nCols,
                         int matrix[nRows][nCols], int scalar);
    void displayMatrix (int nRows, int nCols, int matrix[nRows][nCols]);
    int sampleMatrix[3][5] =
    {
        { 7, 16, 55, 13, 12 },
        { 12, 10, 52, 0, 7 },
        { -2, 1, 2, 4, 9 }
    };

    printf ("Original matrix:\n");
    displayMatrix (3, 5, sampleMatrix);

    scalarMultiply (3, 5, sampleMatrix, 2);
    printf ("\nMultiplied by 2:\n");
    displayMatrix (3, 5, sampleMatrix);

    scalarMultiply (3, 5, sampleMatrix, -1);
    printf ("\nThen multiplied by -1:\n");
    displayMatrix (3, 5, sampleMatrix);

    return 0;
}

// Function to multiply a matrix by a scalar
void scalarMultiply (int nRows, int nCols,
                     int matrix[nRows][nCols], int scalar)
{
    int row, column;

    for ( row = 0; row < nRows; ++row )
        for ( column = 0; column < nCols; ++column )
            matrix[row][column] *= scalar;
}

void displayMatrix (int nRows, int nCols, int matrix[nRows][nCols])
{
    int row, column;

    for ( row = 0; row < nRows; ++row ) {
        for ( column = 0; column < nCols; ++column )
            printf ( "%5i", matrix[row][column] );

        printf ( "\n" );
    }
}
```

Original matrix:
7 16 55 13 12
12 10 52 0 7
-2 1 2 4 9

Multiplied by 2:
14 32 110 26 24
24 20 104 0 14
-4 2 4 8 18

Then multiplied by -1:
-14 -32 -110 -26 -24
-24 -20 -104 0 -14
4 -2 -4 -8 -18

```c
void scalarMultiply (int nRows, int nCols, int matrix[nRows][nCols], int scalar)
```

```c
void scalarMultiply (int matrix[nRows][nCols], int nRows, int nCols, int scalar)
```

```c
// Program to convert a positive integer to another base

#include <stdio.h>

int		 convertedNumber[64];
long int numberToConvert;
int		 base;
int		 digit = 0;

void getNumberAndBase (void)
{
	printf ("Number to be converted? ");
	scanf ("%li", &numberToConvert);

	printf ("Base? ");
	scanf ("%i", &base);

	if ( base < 2 || base > 16 ) {
		printf ("Bad base - must be between 2 and 16\n");
		base = 10;
	}
}

void convertNumber (void)
{
	do {
		convertedNumber[digit] = numberToConvert % base;
		++digit;
		numberToConvert /= base;
	} while ( numberToConvert != 0 );
}

void displayConvertedNumber (void)
{
	const char baseDigits[16] =
	{ '0', '1', '2', '3', '4', '5', '6', '7',
		'8', '9', 'A', 'B', 'C', 'D', 'E', 'F' };
	int nextDigit;

	printf ("Converted number = ");

	for (--digit; digit >= 0; --digit ) {
		nextDigit = convertedNumber[digit];
		printf ("%c", baseDigits[nextDigit]);
	}

	printf ("\n");
}
```

```c
int main (void)
{
    void getNumberAndBase (void), convertNumber (void),
         displayConvertedNumber (void);

    getNumberAndBase ();
    convertNumber ();
    displayConvertedNumber ();

    return 0;
}
```

Number to be converted? 100
Base? 8
Converted number = 144

Number to be converted? 1983
Base? 0
Bad base - must be between 2 and 16
Converted number = 1983

```c
int             gConvertedNumber[64];
long int      gNumberToConvert;
int           gBase;
int           gDigit = 0;
```

```c
nextMove = gCurrentMove + 1;
```

```c
float squareRoot (float x)
{
    const float epsilon = .00001;
    float guess = 1.0;
    ...
}
```

```c
// Program to illustrate static and automatic variables

#include <stdio.h>

void auto_static (void)
{
    int     autoVar = 1;
    static int staticVar = 1;
    printf ("automatic = %i, static = %i\n", autoVar, staticVar);

    ++autoVar;
    ++staticVar;
}

int main (void)
{
    int     i;

    void auto_static (void);

    for ( i = 0; i < 5; ++i )
        auto_static ();

    return 0;
}
```

automatic = 1, static = 1
automatic = 1, static = 2
automatic = 1, static = 3
automatic = 1, static = 4
automatic = 1, static = 5

5! = 5 x 4 x 3 x 2 x 1
= 120

6! = 6 x 5 x 4 x 3 x 2 x 1
= 720

```c
#include <stdio.h>

int main (void)
{
    unsigned int j;
    unsigned long int factorial (unsigned int n);

    for ( j = 0; j < 11; ++j )
        printf( "%2u! = %lu\n", j, factorial (j));

    return 0;
}

// Recursive function to calculate the factorial of a positive integer

unsigned long int factorial (unsigned int n)
{
    unsigned long int result;

    if ( n == 0 )
        result = 1;
    else
        result = n * factorial (n - 1);

    return result;
}
```

factorial (3) = 3 * factorial (2)
            = 3 * 2 * factorial (1)
            = 3 * 2 * 1 * factorial (0)
            = 3 * 2 * 1 * 1
            = 6

lcm (u, v) = uv / gcd (u, v) u, v >= 0

```c
int month = 9, day = 25, year = 2015;
```

```c
struct date today, purchaseDate;
```

```c
if ( today.month == 1 && today.day == 1 )
    printf ("Happy New Year!!!\n");
```

```c
// Program to illustrate a structure

#include <stdio.h>

int main (void)
{
    struct date
    {
        int month;
        int day;
        int year;
    };

    struct date today;

    today.month = 9;
    today.day = 25;
    today.year = 2015;

    printf ("Today's date is %i/%i/%.2i.\n", today.month, today.day,
             today.year % 100);

    return 0;
}
```
