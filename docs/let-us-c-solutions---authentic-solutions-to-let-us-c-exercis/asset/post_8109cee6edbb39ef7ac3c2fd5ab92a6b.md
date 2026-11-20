
## Program:

```c
/* Program to obtain running sum of natural numbers */
# include <stdio.h>
int getsun ( int ) ;
int main()
{
    int s ;
    s = getsun ( 0 ) ;
    printf ( "The sum of first 25 natural numbers is %d\n", s ) ;
    return 0 ;
}
int getsun ( int n )
{
    int sum = 0 ;
    if ( n == 25 )
        return sum ;
    sum = n + getsun ( ++n ) ;
    return ( sum ) ;
}
```

(c) There are three pegs labeled A, B and C. Four disks are placed on peg A. The bottom-most disk is largest, and disks go on decreasing in size with the topmost disk being smallest. The objective of the game is to move the disks from peg A to peg C, using peg B as an auxiliary peg. The rules of the game are as follows:

- (1) Only one disk may be moved at a time, and it must be the top disk on one of the pegs.

- (2) A larger disk should never be placed on the top of a smaller disk.

Write a program to print out the sequence in which the disks should be moved such that all disks on peg A are finally transferred to peg C.

## Program:

```c
#include <stdio.h>
void move( int, char, char, char );
int main()
{
    int n = 4 ;
    move ( n, 'A', 'B', 'C' ) ;
    return 0 ;
}

void move ( int n, char sp, char ap, char ep )
{
    if ( n == 1 )
        printf ( "Move from %c to %c\n", sp, ep ) ;
    else
    {
        move ( n - 1, sp, ep, ap ) ;
        move ( 1, sp, ap, ep ) ;
        move ( n - 1, ap, sp, ep ) ;
    }
}
```

## CHAPTER ELEVEN

### Data Types Revisited

### [A] What will be the output of the following programs?

```c
(a) # include <stdio.h>
int i = 0 ;
void val() ;
int main()
{
    printf ( "main's i = %d\n", i ) ;
    i++ ;
    val() ;
    printf ( "main's i = %d\n", i ) ;
    val() ;
    return 0 ;
}

void val()
{
    i = 100 ;
    printf ( "val's i = %d\n", i ) ;
    i++ ;
}
```

Output:

main's i = 0
val's i = 100
main's i = 101
val's i = 100

```c
(b) # include <stdio.h>
int main()
{
    static int count = 5 ;
    printf ( "count = %d\n", count-- ) ;
    if ( count != 0 )
        main() ;
    return 0 ;
}
```

Output:
count = 5
count = 4
count = 3
count = 2
count = 1

```c
(c) # include <stdio.h>
void func() ;
int main()
{
    func() ; func() ;
    return 0 ;
}
void func()
{
    auto int i = 0 ;
    register int j = 0 ;
    static int k = 0 ;
    i++ ; j++ ; k++ ;
    printf ( " %d %d %d\n", i, j, k ) ;
}
```

Output:
1 1 1
1 1 2

```c
(d) # include <stdio.h>
int x = 10 ;
int main()
{
    int x = 20 ;
    {
        int x = 30 ;
        printf( "%d\n", x ) ;
    }
    printf( "%d\n", x ) ;
    return 0 ;
}
```

Output:

30
20

### [B] Point out the errors, if any, in the following programs:

- (a) # include <stdio.h>
  int main()
  {
      long num ;
      num = 2 ;
      printf( "%d\n", num ) ;
      return 0 ;
  }
  
  No Error

- (b) # include <stdio.h>
  int main()
  {
      char ch = 200 ;
      printf( "%d\n", ch ) ;
      return 0 ;
  }
  
  No Error

- (c) # include <stdio.h>
  int main()
  {
      unsigned a = 25 ; long unsigned b = 251 ;
      printf( "%lu %u\n", a, b ) ;
      return 0 ;
  }
  
  Error. Format %lu should be used for b and %u should be used for a.

```c
(d) # include <stdio.h>
int main()
{
    long float a = 25.345e454 ; unsigned double b = 25 ;
    printf ( "%lf %d\n", a, b ) ;
    return 0 ;
}
```

Error. Format %lf should be used for b.

### [C] State whether the following statements are True or False:

- (a) The value of an automatic storage class variable persists between various function invocations.
  Answer: False

- (b) If the CPU registers are not available, the register storage class variables are treated as static storage class variables.
  Answer: False

- (c) If we try to use register storage class for a float variable the compiler will report an error message.
  Answer: False

- (d) The default value for automatic variable is zero.
  Answer: False

- (e) The life of static variable is till the control remains within the block in which it is defined.
  Answer: False

- (f) If a global variable is to be defined, then the extern keyword is necessary in its declaration.
  Answer: False

- (g) The address of register variable is not accessible.
  Answer: True.

## CHAPTER TWELVE

### The C Preprocessor

### [A] Answer the following questions:

- (a) A preprocessor directive is:
  1. a message from compiler to the programmer
  2. a message from compiler to the linker
  3. a message from programmer to the preprocessor
  4. a message from programmer to the microprocessor

  Answer:
  (3) a message from programmer to the preprocessor

- (b) Which of the following are correctly formed #define statements?

  ```c
  #define INCH PER FEET 12
  #define SQR (X) ( X * X )
  #define SQR(X) X * X
  #define SQR(X) ( X * X )
  ```

  Answer:
  #define SQR(X) ( X * X )

- (c) State True or False:

  - (1) A macro must always be written in capital letters.
    Answer: False

  - (2) A macro must always be accommodated in a single line.
    Answer: Usually true. Some compilers allow multi-line macros

  - (3) After preprocessing when the program is sent for compilation the macros are removed from the expanded source code.
    Answer: True

  - (4) Macros with arguments are not allowed.
    Answer: False

  - (5) Nested macros are allowed.
    Answer: False

  - (6) In a macro call the control is passed to the macro.
    Answer: False

- (d) A header file is:
  1. A file that contains standard library functions
  2. A file that contains function declarations and macros
  3. A file that contains user-defined functions
  4. A file that is present in current working directory

  Answer:
  2. A file that contains definitions and macros

- (e) All macro substitutions in a program are done
  1. Before compilation of the program
  2. After compilation of the program
  3. During execution of the program
  4. During linking of the program

  Answer:
  1. Before compilation of the program

### [B] What will be the output of the following programs?

```c
(a) # include <stdio.h>
int main()
{
    int i = 2 ;
    # ifdef DEF
    i *= i ;
    # else
    printf ( "%d\n", i ) ;
    # endif
    return 0 ;
}
```

Output:
2

```c
(b) # include <stdio.h>
# define PRODUCT(x) ( x * x )
int main()
{
    int i = 3, j, k, l ;
    j = PRODUCT( i + 1 ) ;
    k = PRODUCT( ++i ) ;
    l = PRODUCT( i++ ) ;
    printf ( "%d %d %d %d\n", i, j, k, l ) ;
    return 0 ;
}
```

Output:
7 7 9 49

```c
(c) # include <stdio.h>
# define PI 3.14
# define AREA( x, y, z ) ( PI * x * x + y * y * z ) ;
int main()
{
    float a = AREA ( 1, 5, 8 ) ;
    float b = AREA ( 1, 5, 8 ), 4, 5 ) ;
    printf ( " a = %f\n", a ) ;
    printf ( " b = %f\n", b ) ;
    return 0 ;
}
```

Output:
Error. Since there is a semicolon in the macro definition of AREA. If we drop the semicolon then the program will compile successfully. Nested macros are allowed.

### [C] Attempt the following questions:

- (a) If a macro is not getting expanded as per your expectation, how will you find out how it is being expanded by the preprocessor.

  Answer:

  In such a case we should preprocess our program and see the expanded source code. Assuming that you program is stored in a file called PR1.C. For Turbo C++ environment this can be done as shown below.

  ```
  C:\> CPP PR1.C
  ```

  Here CPP stands for C PreProcessor. On running this preprocessor on PR1.C a file PR1.I will get created. This file contains the expanded source code. This file can be opened in Turbo C++ editor (or any other editor) and its contents can be be viewed to find out how the macro has been expanded by the preprocessor.

- (b) Write macro definitions for the following:

  1. To find arithmetic mean of two numbers.
  2. To find absolute value of a number.
  3. To convert an uppercase alphabet to lowercase.
  4. To obtain the bigger of two numbers.

## Program:

```c
# include <stdio.h>
/* Macros Defined Below */
#define MEAN(x,y) ( ( x + y ) / 2 )
#define ABS(x) ( x < 0 ? x * -1 : x )
#define TOLOWER(x) ( x + 32 )
#define BIG(x,y,z) ( x > y && x > z ? x : y > x && y > z ? y : z )
int main()
{
	char ch ;
```
