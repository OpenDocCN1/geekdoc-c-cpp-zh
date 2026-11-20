
```c
void swapr ( int *, int * );
int main( )
{
    int a = 10, b = 20 ;
    swapr ( &a, &b ) ;
    printf ( "a = %d b = %d\n", a, b ) ;
    return 0 ;
}
```

```c
void swapr ( int *x, int *y )
{
    int t ;
    t = *x ;
    *x = *y ;
    *y = t ;
}
```

The output of the above program would be:

```
a = 20 b = 10
```

Note that this program manages to exchange the values of a and b using their addresses stored in x and y.

## Utility of Call by Reference

We know that the return statement can return only one value from a function at a time. We can overcome this limitation by using call by reference as shown in the following program.

```c
#include <stdio.h>
void areaperi ( int, float *, float * ) ;
int main( )
{
    int radius ;
    float area, perimeter ;
    printf ( "\nEnter radius of a circle " ) ;
    scanf ( "%d", &radius ) ;
    areaperi ( radius, &area, &perimeter ) ;
    printf ( "Area = %f\n", area ) ;
    printf ( "Perimeter = %f\n", perimeter ) ;
    return 0 ;
}
void areaperi ( int r, float *a, float *p )
{
    *a = 3.14 * r * r;
    *p = 2 * 3.14 * r;
}
```

And here is the output...

```
Enter radius of a circle 5
Area = 78.500000
Perimeter = 31.400000
```

Here, we are making a mixed call, in the sense, we are passing the value of radius but, addresses of area and perimeter. Using the addresses stored in a and p we can change the values of area and perimeter. Hence when control returns from the function areaperi( ), we are able to output the values of area and perimeter.

## Conclusions

From the programs that we have discussed here, we can draw the following conclusions:

- (a) If we want that the value of an actual argument should not get changed in the function being called, pass the actual argument by value.

- (b) If we want that the value of an actual argument should get changed in the function being called, pass the actual argument by reference.

- (c) If a function is to be made to return more than one value at a time, then return these values indirectly by using a call by reference.

## Uses of Pointers

Pointers are popularly used for following purposes:

- (a) To return multiple values from a function in an indirect manner, call by reference is used.

- (b) To access or manipulate elements of an array or string. This would be discussed in Chapters 13 - 16.

- (c) If a large object (like array or structure) is passed to a function by value, a copy of it would be created when the function collects it. This leads to wastage of precious memory space. This can be avoided by passing address of the large object and collecting it in a pointer.

- (d) At times, we are required to allocate memory for an object (like array or structure) dynamically when the program is executing. This dynamically allocated memory is later accessed using pointers.

- (e) There are different ways in which data can be organized in memory with a view to easily store and access it. To do this, different data structures like, stack, queue, tree, hash table and graph are used. To implement these data structures pointers are used.

- (f) Function pointers facilitates implementation of callback mechanism through which a library function can call our function. Function pointers are discussed in Chapter

- (g) In embedded systems often parameters like pressure, temperature, etc. are stored at specific pre-determined locations in memory. These values can then be accessed using pointers.

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_173_0.png)

## Problem 9.1

Write a function that receives 5 integers and returns the sum, average and standard deviation of these numbers. Call this function from main( ) and print the results in main( ).

### Program

```c
/* Function which returns sum, average and standard deviation */
# include <stdio.h>
# include <math.h>
void stats ( int *, int *, double * ) ;
int main( )
{
    int sum, avg ;
    double stdev ;
    stats( &sum, &avg, &stdev ) ;
    printf( "Sum = %d \nAverage = %d \nStandard deviation = %f\n",
            sum, avg, stdev ) ;
    return 0 ;
}
void stats ( int *sum, int *avg, double *stdev )
{
    int n1, n2, n3, n4, n5 ;
    printf( "\nEnter 5 numbers. " ) ;
    scanf( "%d %d %d %d %d", &n1, &n2, &n3, &n4, &n5 ) ;
    *sum = n1 + n2 + n3 + n4 + n5 ;
    *avg = *sum / 5 ;
    *stdev = sqrt ( ( pow ( ( n1 - *avg ), 2.0 ) + pow ( ( n2 - *avg ), 2.0 ) +
    pow ( ( n3 - *avg ), 2.0 ) + pow ( ( n4 - *avg ), 2.0 ) +
    pow ( ( n5 - *avg ), 2.0 ) / 4 );
}
```

### Output

```
Enter 5 numbers: 10 20 30 40 50
Sum = 150
Average = 30
Standard deviation = 15.811388
```

## Problem 9.2

Write a program that defines a function that calculates power of one number raised to another and factorial value of a number in one call.

### Program

```c
# include <stdio.h>
void power_fact ( float, int, int, float *, int * ) ;
int main( )
{
    float a ;
    int b, number, factorial ;
    float pow ;
    printf( "Enter a and b for calculating a raised to b. " ) ;
    scanf( "%f%d ", &a, &b ) ;
    printf( "Enter number whose factorial is to be calculated: " ) ;
    scanf( "%d", &number ) ;
    power_fact ( a, b, number, &pow, &factorial ) ;
    printf( "Power = %f Factorial = %d", pow, factorial ) ;
    return 0 ;
}
void power_fact ( float x, int y, int num, float *power, int *fact )
{
    float res = 1 ;
    int i ;
    for ( i = 1 ; i <= y ; i++ )
        res = res * x ;
    *power = res ;
    res = 1 ;
    for ( i = 1 ; i <= num ; i++ )
        res = res * i ;
    *fact = res ;
}
```

### Output

```
Enter a and b for calculating a raised to b: 2 5
Enter number whose factorial is to be calculated: 6
Power = 32.000000 Factorial = 720
```

## Problem 9.9.3

Figure 9.4 shows three memory locations and values stored in them. Write a program to declare variables that implement the relationship shown. How will you print the values and addresses shown in the figure? On which machine the program should be executed to get such addresses?

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_175_0.png)

Figure 9.4 Memory map of 3 variables.

### Program

```c
#include <stdio.h>
int main( )
{
    float x = 3.14 ;
    float *y ;
    float **z ;
    y = &x ;
    z = &y ;
    printf ( "%p %p %p\n", &x, &y, &z ) ;
    printf ( " %p %p\n", y, z ) ;
    printf ( "%f %f %f", x, y, **z ) ;
    return 0 ;
}
```

### Output

```
0x7ffe600ed9c 0x7ffe600eda0 0x7ffe600eda8
0x7ffe600ed9c 0x7ffe600eda0
3.140000 3.140000 3.140000
```

## Exercises

### [A] What will be the output of the following programs?

- (a) # include <stdio.h>
  void fun ( int, int ) ;
  int main( )
  {
      int i = 5, j = 2 ;
      fun ( i, j ) ;
      printf ( "%d %d\n", i, j ) ;
      return 0 ;
  }
  void fun ( int i, int j )
  {
      i = i * i ;
      j = j * j ;
  }

- (b) # include <stdio.h>
  void fun ( int *, int * ) ;
  int main( )
  {
      int i = 5, j = 2 ;
      fun ( &i, &j ) ;
      printf ( "%d %d\n", i, j ) ;
      return 0 ;
  }
  void fun ( int *i, int *j )
  {
      *i = *i * *i ;
      *j = *j * *j ;
  }

- (c) # include <stdio.h>
  int main( )
  {
      float a = 13.5 ;
      float *b, c ;
      b = &a ; /* suppose address of a is 1006 */
      c = b ;
      printf ( "%u %u %u\n", &b, a, c ) ;
      printf ( "%f %f %f %f %f\n", a, *(&a), *a, *b, *c ) ;
      return 0 ;
  }

### [B] Point out the errors, if any, in the following programs:

- (a) # include <stdio.h>
  int main( )
  {
      float p = 23.24 ;
      int *q, **r ;
      q = &p ;
      r = &q ;
      printf ( "%f %f\n", *q, **r ) ;
      return 0 ;
  }

- (b) # include <stdio.h>
  int main( )
  {
      char ch = 'A' ;
      int k = 35 ;
      float a = 3.14 ;
      printf ( "%c %p %p\n", &ch, &k, &a ) ;
      return 0 ;
  }

```c
# include <stdio.h>
void function ( int * ) ;
int main( )
{
    int i = 35, *z ;
    z = function ( &i ) ;
    printf ( "%d%d", *z ) ;
    return 0 ;
}
void function ( int * m )
{
    return ( *m + 2 ) ;
}
```

### [C] Attempt the following questions:

- (a) Given three variables x, y, z, write a function to circularly shift their values to right. In other words, if x = 5, y = 8, z = 10, after circular shift y = 5, z = 8, x = 10. Call the function with variables a, b, c to circularly shift values.

- (b) Define a function that receives weight of a commodity in Kilograms and returns the equivalent weight in Grams, Tons and Pounds. Call this function from main( ) and print the results in main( ).

- (c) Define a function to compute the distance between two points and use it to develop another function that will compute the area of the triangle whose vertices are A(x1, y1), B(x2, y2), and C(x3, y3). Use these functions to develop a function which returns a value 1 if the point (x, y) lines inside the triangle ABC, otherwise returns a value 0. Would you get any advantage if you develop these functions to work on call by reference principle?

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_178_0.png)

- * Pointers are variables which hold addresses of other variables
- * Address, Reference, Memory Location, Cell number are same
- * & - Address of operator, * - Value at address or Indirection operator
- * &, * - Pointer operators
