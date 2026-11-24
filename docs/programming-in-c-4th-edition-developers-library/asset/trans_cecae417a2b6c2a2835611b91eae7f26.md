

```
$ cc mod1.o mod2.c main.o -o dbtest
```

```
$ gcc -c mod1.c                   Compile mod1.c => mod1.o
$ gcc -c mod2.c                   Compile mod2.c => mod2.o
$ gcc -c main.c                   Compile main.c => main.o
$ gcc mod1.o mod2.o mod3.o -o dbtest  Create executable
```

```
$ gcc -c legal.c Compile legal.c, placing output in legal.o
$ gcc legal.o makemove.o exec.o enumerator.o evaluator.o display.o -o superchess
```

```c
#include <stdio.h>

int i = 5;

int main (void)
{
    printf ("%i ", i);
    foo ();
    printf ("%i\n", i);

    return 0;
}
```

```
static double squareRoot (double x)
{
    ...
}
```

```
// Header file for working with dates

#include <stdbool.h>
```

```
// Enumerated types

enum kMonth { January=1, February, March, April, May, June,
              July, August, September, October, November, December };

enum kDay { Sunday, Monday, Tuesday, Wednesday, Thursday, Friday };
```

```
struct date
{
    enum kMonth month;
    enum kDay   day;
    int         year;
};
```

```
// Date type
typedef struct date Date;
```

```
// Functions that work with dates
Date  dateUpdate (Date  today);
int   numberOfDays (Date d);
bool  isLeapYear (Date d);
```

```
// Macro to set a date in a structure
#define setDate(s,mm,dd,yy) s = (Date) {mm, dd, yy}
```

```
// External variable reference
extern Date todaysDate;
```

```c
#include "date.h"

// Function to calculate tomorrow's date
Date dateUpdate (Date today)
{
   Date tomorrow;

   if ( today.day != numberOfDays (today) )
      setDate (tomorrow, today.month, today.day + 1, today.year);
   else if ( today.month == December )      // end of year
      setDate (tomorrow, January, 1, today.year + 1);
   else                                     // end of month
      setDate (tomorrow, today.month + 1, 1, today.year);

   return tomorrow;
}
```

```
$ cat Makefile
SRC = mod1.c mod2.c main.c
OBJ = mod1.o mod2.o main.o
PROG = dbtest

$(PROG): $(OBJ)
	gcc $(OBJ) -o $(PROG)

$(OBJ): $(SRC)
```

```
$ make
gcc -c -o mod1.o mod1.c
gcc -c -o mod2.o mod2.c
gcc -c -o main.o main.c
gcc mod1.o mod2.o main.o -o dbtest
$
```

```
$ make
gcc   -c -o mod1.o mod1.c
gcc   -c -o mod2.o mod2.c
mod2.c: In function 'foo2':
mod2.c:3: error: 'i' undeclared (first use in this function)
mod2.c:3: error: (Each undeclared identifier is reported only once
mod2.c:3: error: for each function it appears in.)
make: *** [mod2.o] Error 1
$
```

```
$ make
gcc -c -o mod2.o mod2.c
gcc -c -o main.o main.c
gcc mod1.o mod2.o main.o -o dbtest
$
```

```
$ grep -n todaysDate *.c *.h
```

```
% [flags] [width] [.prec] [hlL] type
```

```c
// Program to illustrate various printf() formats
#include <stdio.h>

int main (void)
{
    char    c = 'X';
    char    s[] = "abcdefghijklmnopqrstuvwxyz";
    int     i = 425;
    short int j = 17;
    unsigned int u = 0xF179U;
    long int l = 75000L;
    long long int L = 0x1234567812345678LL;
    float   f = 12.978F;
    double  d = -97.4583;
    char    *cp = &c;
    int     *ip = &i;
    int     c1, c2;

    printf ("Integers:\n");
    printf ("%i %o %x %X\n", i, i, i, i);
    printf ("*%x *X %#x %#X\n", i, i, i, i);
    printf ("*%+i % i %07i %.7i\n", i, i, i, i);
    printf ("%i %o %x %u\n", j, j, j, j);
    printf ("*%i %o %x %u\n", u, u, u, u);
    printf ("%ld %lo %lx %lu\n", l, l, l, l);
    printf ("%lli %llo %llx %llu\n", L, L, L, L);
}
```

```c
printf ("\nFloats and Doubles:\n");
printf ("%f %e %g\n", f, f, f);
printf ("%*.2f %2.e\n", f, f);
printf ("%0.f %0.e\n", f, f);
printf ("%7.2f %7.2e\n", f, f);
printf ("%f %e %g\n", d, d, d);
printf ("%*.*f\n", 3, 2, d);
printf ("%*.*f\n", 8, 2, d);
```

```c
printf ("\nCharacters:\n");
printf ("%c\n", c);
printf ("%3c%3c\n", c, c);
printf ("%x\n", c);
```

```c
printf ("\nStrings:\n");
printf ("%s\n", s);
printf ("%.5s\n", s);
printf ("%30s\n", s);
printf ("%20.5s\n", s);
printf ("%-20.5s\n", s);
```

```c
printf ("\nPointers:\n");
printf ("%p %p\n\n", ip, cp);
```

```c
printf ("This\n is fun.\n\n", &c1, &c2);
printf ("c1 = %i, c2 = %i\n", c1, c2);

return 0;
}
```

## 整数：

```
425 651 1a9 425
1a9 1A9 0x1a9 0X1A9
+425 425 0000425 0000425
17 21 11 17
61817 170571 f179 61817
75000 222370 124F8 75000
1311768465173414112 110642547402215053170 1234567812345678 13117684651734141112
```

## 浮点数和双精度数：

```
12.978000 1.297800e+01 12.978
12.98 1.30e+01
13 1e+01
12.98 1.30e+01
-97.458300 -9.745830e+01 -97.4583
-97.458
-97.46
```

## 字符：

```
X
X X
58
```

## 字符串：

```
abcdefghijklmnopqrstuvwxyz
abcde
abcdefghijklmnopqrstuvwxyz
abcde abcde
abcde
```

## 指针：

```
0xbffffc20 0xbffffbf0
```

这很有趣。

c1 = 4, c2 = 12

```c
printf ("%.*f\n", accuracy, d);
```

```c
scanf ("%i:%i:%i", &hour, &minutes, &seconds);
```

```c
scanf ("%i %5c %*f %s", &i, text, string);
```

```c
scanf ("%s %s %i", string2, string3, &i2);
```

```c
if ( scanf ("%i %f %i", &i, &f, &l) != 3 )
    printf ("Error on input\n");
```

```c
//Taking a single number and outputting several calculations
#include <stdio.h>

main()
{
    float d = 6.5;
    float half, square, cube;

    half = d/2;
    square = d*d;
    cube = d*d*d;

    printf("\nYour number is %.2f\n", d);
    printf("Half of it is %.2f\n", half);
    printf("Square it to get %.2f\n", square);
    printf("Cube it to get %.2f\n", cube);

    return 0;
}
```

```c
//Inputting a single number and outputting several calculations
#include <stdio.h>

main()
{
    float d ;
    float half, square, cube;

    printf("Enter a number between 1 and 10: \n");
    scanf("%f", &d);
    half = d/2;
    square = d*d;
    cube = d*d*d;

    printf("\nYour number is %.2f\n", d);
    printf("Half of it is %.2f\n", half);
    printf("Square it to get %.2f\n", square);
    printf("Cube it to get %.2f\n", cube);

    return 0;
}
```

请输入 1 到 100 之间的数字：
您的数字是 6.50
它的一半是 3.25
将其平方得到 42.25
将其立方得到 274.63

请输入 1 到 100 之间的数字：
您的数字是 4.00
它的一半是 2.00
将其平方得到 16.00
将其立方得到 64.00

```
program1503 < simp4.txt > results3.txt
```

```c
// Program to echo characters until an end of file

#include <stdio.h>

int main (void)
{
    int c;

    while ( (c = getchar () ) != EOF )
        putchar (c);

    return 0;
}
```

```c
#include <stdio.h>
FILE *inputFile;
inputFile = fopen ("data", "r");
```

```c
if ( inputFile == NULL )
printf( "**** data could not be opened.\n");
else
// read the data from the file
```

```c
if ( (inputFile = fopen ("data", "r")) == NULL )
   printf ("*** data could not be opened.\n");
```

```c
inputFile = fopen ("data", "rb");
```

这是我们刚才使用 fopen、fclose、getc 和 putc 函数开发的文件复制程序的测试。

```c
// Program to copy one file to another

#include <stdio.h>

int main (void)
{
    char    inName[64], outName[64];
    FILE    *in, *out;
    int     c;

    // get file names from user

    printf ("Enter name of file to be copied: ");
    scanf ("%63s", inName);
    printf ("Enter name of output file: ");
    scanf ("%63s", outName);

    // open input and output files

    if  ( ( in = fopen (inName, "r") ) == NULL )  {
        printf ("Can't open %s for reading.\n", inName);
        return 1;
    }

    if  ( ( out = fopen (outName, "w") ) == NULL )  {
        printf ("Can't open %s for writing.\n", outName);
        return 2;
    }

    // copy in to out

    while  ( c = getc (in)  != EOF  )
        putc (c, out);

    // Close open files

    fclose (in);
    fclose (out);

    printf ("File has been copied.\n");

    return 0;
}
```

请输入要复制的文件名：copyme
请输入输出文件名：here
文件已复制。

