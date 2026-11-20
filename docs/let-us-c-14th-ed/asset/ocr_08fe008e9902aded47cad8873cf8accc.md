# printf() and its Purpose

C does not contain any instruction to display output on the screen. All output to screen is achieved using readymade library functions. One such function is **printf()**. Let us understand with respect to our program.

+   (a) Once the value of **si** is calculated it needs to be displayed on the screen. We have used **printf()** to do so.

+   (b) For us to be able to use the **printf()** function, it is necessary to use **#include <stdio.h>** at the beginning of the program. **#include** is a preprocessor directive. Its purpose will be clarified in Chapter 8. For now, use it whenever you use **printf()**.

+   (c) The general form of **printf()** function is,

```
printf ( "<format string>",<list of variables> );
```

<format string> can contain,

```
%f for printing real values
%d for printing integer values
%c for printing character values
```

In addition to format specifiers like %f, %d and %c, the format string may also contain any other characters. These characters are printed as they are when **printf()** is executed.

+   (d) Given below are some more examples of usage of **printf()** function:

```
printf ( "%f", si ) ;
printf ( "%d %d %f %f", p, n, r, si ) ;
printf ( "Simple interest = Rs. %f", si ) ;
printf ( "Principal = %d \nRate = %f", p, r ) ;
```

The output of the last statement would look like this...

```
Principal = 1000
Rate = 8.500000
```

What is '\n' doing in this statement? It is called newline and it takes the cursor to the next line. Therefore, you get the output split over two lines. '\n' is one of the several Escape Sequences available in C. These are discussed in detail in Chapter 18. Right now, all that we