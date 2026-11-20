
big = a[ 0 ][ 0 ];
for ( i = 0 ; i < 4 ; i++ )
{
    for ( j = 0 ; j < 4 ; j++ )
    {
        if ( a[ i ][ j ] > big )
            big = a[ i ][ j ];
    }
}
printf ( "\nLargest number in the matrix is %d\n", big );
return 0 ;
}

### Output

Largest number in the matrix is 89

## Problem 14.2

Write a program to obtain transpose of a 4 x 4 matrix. The transpose of a matrix is obtained by exchanging the elements of each row with the elements of the corresponding column

### Program

```
/* Program to copy one array into another in reverse order */
#include <stdio.h>
int main( )
{
    int arr1[ 5 ], arr2[ 5 ], i, j;
    printf ( "\nEnter 5 elements of array:\n" );
    for ( i = 0 ; i < 4 ; i++ )
        scanf ( "%d", &arr1[ i ] );
    for ( i = 0, j = 4 ; i < 4 ; i++, j-- )
        arr2[ j ] = arr1[ i ];
    printf ( "\nElements in reverse order:\n" );
    for ( i = 0 ; i < 4 ; i++ )
        printf ( "%d\t", arr2[ i ] );
    return 0 ;
}
```

### Output

Original matrix:

```
1 2 2 1
7 5 4 1
1 -4 1 1
6 8 9 0
```

Transpose of the matrix is:

```
1 1 1 6
2 5 4 8
2 4 1 9
1 1 1 0
```

## [A] What will be the output of the following programs:

- (a)
  ```
  # include <stdio.h>
  int main()
  {
      int n [3] [3] = {
      {2, 4, 3}, {6, 8, 5}, {3, 5, 1}
      };
      printf ( "%d %d %d\n", *n, n [1] [1], n [2] [2] );
      return 0 ;
  }
  ```

- (b)
  ```
  # include <stdio.h>
  int main()
  {
      int n [3] [3] = {
      {2, 4, 3}, {6, 8, 5}, {3, 5, 1}
      };
      int i, *ptr ;
      ptr = &n [0] [0] ;
      for ( i = 0 ; i <= 8 ; i++ )
      printf ( "%d\n", * ( ptr + i ) ) ;
      return 0 ;
  }
  ```

```
# include <stdio.h>
int main()
{
    int n [3] [3] = {
        2, 4, 3, 6, 8, 5, 3, 5, 1
    };
    int i, j ;
    for (i = 0 ; i <= 2 ; i ++ )
        for (j = 0 ; j <= 2 ; j ++ )
            printf ( "%d %d\n", n [i] [j], * ( * ( n + i ) + j ) ) ;
    return 0 ;
}
```

## [B] Point out the errors, if any, in the following programs:

```
# include <stdio.h>
int main()
{
    int twod [ ] [ ] = {
        2, 4, 6, 8
    };
    printf ( "%d\n", twod );
    return 0 ;
}
```

```
# include <stdio.h>
int main()
{
    int three [3] [ ] = {
        { 2, 4, 3 }, { 6, 8, 2 }, { 2, 3, 1 }
    };
    printf ( "%d\n", three [1] [1] ) ;
    return 0 ;
}
```

## [C] Attempt the following questions:

### (a) How will you initialize a three-dimensional array threed [3] [2] [3]? How will you refer the first and last element in this array?

### (b) Match the following with reference to the program segment given below:

```
int i, j = 25 ;
int *pi, *pj = & j ;
```

/* more lines of program */
*pj = j + 5 ;
j = *pj + 5 ;
pj = pj ;
*pi = i + j ;

Each integer quantity occupies 2 bytes of memory. The value assigned to i begins at (hexadecimal) address F9C and the value assigned to j begins at address F9E. Match the value represented by left hand side quantities with the right.

| 1. &i | a. 30 |
| --- | --- |
| 2. &j | b. F9E |
| 3. pj | c. 35 |
| 4. *pj | d. FA2 |
| 5. i | e. F9C |
| 6. pi | f. 67 |
| 7. *pi | g. unspecified |
| 8. ( pi + 2 ) | h. 65 |
| 9. (*pi + 2) | i. F9E |
| 10. * ( pi + 2 ) | j. F9E |
| | k. FA0 |
| | l. F9D |

### (c) Match the following with reference to the following program segment:

```
int x[3][5] = {
    { 1, 2, 3, 4, 5 },
    { 6, 7, 8, 9, 10 },
    { 11, 12, 13, 14, 15 }
    }*n = &x;
```

| 1. *(*(x+2)+1) | a. 9 |
| --- | --- |
| 2. *(*x+2)+5 | b. 13 |
| 3. *(*[x+1]) | c. 4 |
| 4. *(*(x)+2)+1 | d. 3 |
| 5. * (*(x+1)+3) | e. 2 |
| 6. *n | f. 12 |
| 7. *(n +2) | g. 14 |
| 8. (*(n +3)+1 | h. 7 |
| 9. *(n+5)+1 | i. 1 |
| 10. ++*n | j. 8 |
| | k. 5 |
| | l. 10 |
| | m. 6 |

### (d) Match the following with reference to the following program segment:

```
unsigned int arr[3][3] = {
 {2, 4, 6}, {9, 1, 10}, {16, 64, 5}
 };
```

| 1. **arr | a. 64 |
| --- | --- |
| 2. **arr < *(*arr + 2) | b. 18 |
| 3. *(arr + 2) / (*(*arr + 1) > **arr ) | c. 6 |
| 4. *(arr[1] + 1) \| arr[1][2] | d. 3 |
| 5. *(arr[0]) \| *(arr[2]) | e. 0 |
| 6. arr[1][1] < arr[0][1] | f. 16 |
| 7. arr[2][1] && arr[2][0] | g. 1 |
| 8. arr[2][2][1] && arr[0][1][0] | h. 11 |
| 9. arr[0][1] ^ arr[0][2] | i. 20 |
| 10. +**arr + -arr[1][1] | j. 2 |
| | k. 5 |
| | l. 4 |

- (e) Write a program to find if a square matrix is symmetric.
- (f) Write a program to add two 6 x 6 matrices.
- (g) Write a program to multiply any two 3 x 3 matrices.
- (h) Given an array p[ 5 ], write a function to shift it circularly left by two positions. Thus, if the original array is { 15, 30, 28, 19, 61 } then after shifting it will be { 28, 19, 61, 15, 30 } Call this function for a 4 x 5 matrix and get its rows left shifted.

## Kips Korner

- 2-D array is a collection of several 1-D arrays
- If 2-D arrays is initialized at the same place where it is declared, then mentioning the column dimension is optional
- A 2-D array is laid out linearly in memory in row-major fashion i.e. row after row
- Given a 2-D array int a[4][5];
  - a[2][3] == *a[2] + 3 == *(* (a + 2) + 3)
- int *p[4] ; - p is an array of 4 integer pointers. Size of p = 16 bytes
- int (*p)[4] ; - p is a pointer to an array of 4 integers. Size of p = 4 bytes
- Typical applications of 2-D arrays :
  - All matrix and determinant operations
- Applications of 2-D arrays in games :
  - Chess, Ludo, Snakes and Ladders, Brainvita, Any other board game
- 3-D array is a collection of several 2-D arrays
- Size of a 3-D Array is sum of sizes of all its elements
- Following expressions are referring to the element in the 1st row, 3rd column of the 2nd 2-D array :
  - a[2][1][3]
  - * (a[2][1] + 3)
  - * (* (a[2] + 1) + 3)
  - * (* (* (a + 2) + 1) + 3)
- For a 3-D array :
  - a, *a, **a, will give address
  - ***a will give the integer at a[0][0][0]

## 15 Strings

![](img/b89c7894022dcee44acd869c71d258b6_271_0.png)

> > "Puppetting on strings..."

The way an integer array is a collection of several integers, a character array is a collection of several characters. Well, almost. The 0 that is present at the end of a character array makes it different. What is the importance of this 0, why it matters and what convenience it provides? Well, this chapter has all these answers and more...

## Contents

- What are Strings
- More about Strings
- Pointers and Strings
- Standard Library String Functions
  - strlen()
  - strcpy()
  - strcat()
  - strcmp()
- Programs
- Exercises
- KanNotes

In the last chapter, we learnt how to define arrays of various sizes and dimensions, how to initialize them, how to pass them to a function, etc. With this knowledge under our belt, we are ready to handle strings, which are, simply put, a special kind of array.

### What are Strings?

The way a group of integers can be stored in an integer array, similarly a group of characters can be stored in a character array. A string is a 1-D array of characters terminated by a null ( '\0' ). For example,

```
char name[] = { 'H', 'A', 'E', 'S', 'L', 'E', 'R', '\0' };
```

'\0' is called null character. Note that '\0' and '0' are not same. ASCII value of '\0' is 0, whereas ASCII value of '0' is 48. Figure 15.1 shows the way a string is stored in memory. Note that the elements of the string are stored in contiguous memory locations.

| H | A | E | S | L | E | R | \0 |
|---|---|---|---|---|---|---|---|
| 65518 | 65519 | 65520 | 65521 | 65522 | 65523 | 65524 | 65525 |

Figure 15.1

The terminating null ('\0') is important, because it is the only way the functions that work with a string can know where the string ends. In fact, a string not terminated by a '\0' is not really a string, but merely a collection of characters.

C concedes the fact that you would use strings very often and hence provides a shortcut for initializing strings. For example, the string used above can also be initialized as,

```
char name[] = "HAESLER";
```

Note that, in this declaration '\0' is not necessary. C inserts the null character automatically.

### More about Strings

We can use the '\0' present at the end of a string to our advantage while accessing its elements as shown below:
