
```c
fptr = ( float * ) malloc ( sz * sizeof ( float ) );
}
```

```c
/* Method II */
#include <stdio.h>
int main()
{
int sz ;
printf ( "Enter size of the array : " );
scanf ( "%d", &sz ) ;
float arr[ sz ] ;
}
```

## [D] Attempt the following questions: [20 Marks, 5 Marks each]

### (1) Write a function that receives as parameters, a 1-D array, its size and an integer and returns number of times the integer occurs in the array.

```c
#include <stdio.h>
int countnum ( int* , int, int );
int main()
{
int arr[ 100 ], size, num, i, count ;
printf ( "Enter the size of array:\n" );
scanf ( "%d", &size ) ;
printf ( "Enter the elements of an array:\n" );
for ( i = 0 ; i < size ; i++ )
scanf ( "%d", &arr[ i ] ) ;
printf ( "Enter the number you want to count:\n" );
scanf ( "%d", &num ) ;
count = countnum ( arr, size, num ) ;
printf ( "count = %d", count ) ;
return 0 ;
}
```

```c
int countnum ( int *a, int sz, int n )
{
int j, cnt = 0 ;
for ( j = 0 ; j < sz ; j++ )
{
if ( *a == n )
cnt++ ;
a++;
}
return cnt ;
}
```

### (2) Create an array of pointers containing names of 10 cities. Write a program that sorts the cities in reverse alphabetical order and prints this reversed list.

```c
#include <stdio.h>
#include <string.h>
int main()
{
 char *cities[] = {
 "Nagpur", "Kanpur" ,"Delhi",
 "Sikandarabad", "Akola", "Ghatanji",
 "Jabalpur", "Ziri", "Shegaon", "Bombay"
 };
 char *t ;
 int i, j ;
 for ( i = 0 ; i < 9 ; i++ )
 {
 for ( j = i + 1 ; j < 10 ; j++ )
 {
 if ( strcmp( cities[i], cities[j] ) < 0 )
 {
 t = cities[i] ;
 cities[i] = cities[j] ;
 cities[j] = t ;
 }
 }
 }
 for ( i = 0 ; i < 10 ; i++ )
 printf( "%s\n", cities[i] ) ;
 return 0 ;
}
```

### (3) Declare a structure called student containing his name, age and address. Create and initialize three structure variables. Define a function to which these variables are passed. The function should convert the names into uppercase. Print the resultant structure variables.

```c
#include <stdio.h>
#include <string.h>
void upper ( struct stud * );
struct stud
{
    char name[ 20 ] ;
    int age ;
    char addr[ 40 ] ;
};
struct stud s1 = { "akshay", 20, "Ravinagar" } ;
struct stud s2 = { "shubham", 21, "Civil Lines" } ;
struct stud s3 = { "nilesh", 22, "Khamla" } ;
int main( )
{
    upper( &s1 ) ;
    upper( &s2 ) ;
    upper( &s3 ) ;
    return 0 ;
}
void upper ( struct stud *s )
{
    printf( "Before conversion:\n" ) ;
    printf( "%s %d %s\n", s->name, s->age, s->addr ) ;
    strupr( s->name ) ;
    printf( "After conversion:\n" ) ;
    printf( "%s %d %s\n", s->name, s->age, s->addr ) ;
}
```

### (4) Write a program that checks and reports whether sum of elements in the i'th row of a 5 x 5 array is equal to sum of elements in i'th column.

```c
#include <stdio.h>
int main( )
{
    int a[ 5 ][ 5 ], i, j, sumr = 0, sumc = 0 ;
    printf( "Enter elements of a 5 x 5 array\n" ) ;
    for (i = 0; i < 5 ; i++ )
        for (j = 0; j < 5 ; j++ )
            scanf ( "%d", &a [ i ] [ j ] ) ;
    printf ( "Enter row and column you wish to check\n" ) ;
    scanf ( "%d", &i ) ;
    for ( j = 0 ; j < 5 ; j++ )
        sumr = sumr + a [ i - 1 ] [ j ] ;
    for ( j = 0 ; j < 5 ; j++ )
        sumc = sumc + a [ j ] [ i - 1 ] ;
    if ( sumr == sumc )
        printf ( "Sums are equal" ) ;
    else
        printf ( "Sums are not equal" ) ;
    return 0 ;
}
```

## Periodic Test IV

### [A] Fill in the blanks: [5 Marks, 1 Mark each]

- (1) 0xAAAB | 0xBBAA evaluates to 0xBBBB.
- (2) The values of an enum are stored as integers.
- (3) An existing data type can be given a new name using the typedef keyword.
- (4) The >> operator can be used to eliminate 3 least significant bits from a character.
- (5) The ~ operator is used to invert the bits in a byte.

### [B] State True or False: [5 Marks, 1 Mark each]

- (1) To check whether a particular bit in a byte is on or off, the bitwise | operator is useful. False
- (2) It is possible to create a union of structures. True
- (3) The callback mechanism can be implemented using function pointers. True
- (4) On evaluating the expression a ^ 5 value of a would change. False
- (5) Bitwise operators can work on floats and doubles. False

### [C] Answer the following questions: [10 Marks, 2 Marks each]

#### (1) What is the utility of <<, >>, & and | bitwise operators?

<<, >> operators are useful to shift out bits in a number from left or right. & is used to check whether a bit is on or off, and to set a particular bit to 0. | operator is used to put on a bit.

#### (2) Define the _BV macro. How would the following expressions involving the _BV macro be expanded by the preprocessor?

```c
int a = _BV ( 5 ) ;
int b = ~_BV ( 5 ) ;
```

```c
#define _BV( x ) 1 << x
int a = _BV( 5 ) is expanded to int a = 1 << 5
int b = ~_BV( 5 ) is expanded to int b = ~ ( 1 << 5 )
```

#### (3) In the following expression what does p signify?

```c
long ( *p [ 3 ] ) ( int, float ) ;
```

In this declaration p is an array of three function pointers, each pointer points to a function that receives an int and a float and returns a long int.

#### (4) Suggest a suitable printf( ) that can be used to print the grocery items and their prices in the following format:

| Item | Price |
|------|-------|
| Tomato Sauce | : Rs. 225.50 |
| Liril Soap | : Rs. 55.45 |
| Pen Refill | : Rs. 8.95 |

```c
printf ( "\n%25s: Rs. %8.2f\n", item, price ) ;
```

#### (5) When it is useful to make use of a union? What is the size of a union variable? How can the elements of a union variable be accessed?

We should use a union when we wish to access same memory locations in multiple ways. Size of a union variable is size of the biggest element in the union. Elements of a union variable can be accessed using the . and -> operators.

### [D] Attempt the following questions: [20 Marks, 5 Marks each]

#### (1) Write a program to multiply two integers using bitwise operators.

```c
#include <stdio.h>
int add ( int, int ) ;
int main( )
{
    int a, b, result ;
    printf ( "\nEnter the numbers to be multiplied : " ) ;
    scanf ( "%d%d", &a, &b ) ;
    result = 0 ;
    while ( b != 0 )
    {
    if ( b & 1 )
    result = add ( result, a ) ;
    a <<= 1 ;
    b >>= 1 ;
    }
    printf ( "Result:%d", result ) ;
}
int add ( int x, int y )
{
while ( y != 0 )
{
int carry = x & y ;
x = x ^ y ;
y = carry << 1 ;
}
return x ;
}
```

#### (2) Write a program to count number of words in a given text file.

```c
#include <stdio.h>
#include <stdlib.h>
int main()
{
char ch ; FILE *fp ;
char fname[ 67 ] ;
int count = 0 ;
printf ( "Enter File name : " ) ;
gets ( fname ) ;
fp = fopen ( fname, "r" ) ;
if ( fp == NULL )
{
printf ( "Unable to open file\n" ) ;
exit ( 1 ) ;
}
while ( ( ch = getc ( fp ) ) != EOF )
{
    if ( ch == ' ' )
        count++;
}
printf ( "No of words = %d", count + 1 );
fclose ( fp ) ;
}
```

#### (3) Write a program that receives a set of numbers as command- line arguments and prints their average.

```c
#include <stdio.h>
#include <stdlib.h>
int main ( int argc, char* argv[] )
{
    int sum, i, avg ;
    sum = 0 ;
    for ( i = 1 ; i < argc ; i++ )
        sum = sum + atoi ( argv[ i ] ) ;
    avg = sum / ( argc - 1 ) ;
    printf ( "Average = %d", avg ) ;
    return 0 ;
}
```

#### (4) Write a program to check whether contents of the two files are same by comparing them on a byte-by-byte basis.

```c
#include <stdio.h>
#include <stdlib.h>
int main()
{
    char ch1,ch2 ;
    FILE *fp,*fq ;
    char fname1[ 67 ], fname2[ 67 ] ;
    printf ( "Enter File1 name : " ) ;
    gets ( fname1 ) ;
    printf ( "Enter File2 name : " ) ;
    gets ( fname2 ) ;
    fp = fopen ( fname1, "rb" ) ;
    if ( fp == NULL )
    {
    printf("Unable to open file1\n");
    exit(1);
    }
    fq = fopen(fname2, "rb");
    if (fq == NULL)
    {
    printf("Unable to open file2\n");
    exit(1);
    }
    while(1)
    {
    ch1 = getc(fp);
    ch2 = getc(fq);
    if(ch1 == EOF && ch2 == EOF)
    {
    printf("File contents match");
    break;
    }

    if(ch1 != ch2 || ch1 == EOF && ch2 != EOF ||
       ch1 != EOF && ch2 == EOF)
    {
    printf("File contents do not match");
    break;
    }
    }
    fclose(fp);
    fclose(fq);
}
```
