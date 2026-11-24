# 15. Input and Output Operations in C

All reading and writing of data up to this point has been done through your output window, otherwise known as the console or terminal. When you wanted to input some information, you either used the `scanf()` or `getchar()` functions. All program results were displayed in your window with a call to the `printf()` function.

The C language itself does not have any special statements for performing input/output (I/O) operations; all I/O operations in C must be carried out through function calls. These functions are contained in the standard C library. This chapter covers some additional input and output functions as well as how to work with files. Topics covered include

+   - Covering basic I/O with `putchar()` and `getchar()`
+   - Maximizing `printf()` and `scanf()` with flags and modifiers
+   - Redirecting input and output from files
+   - Using file functions and pointers. Recall the use of the following `include` statement from previous programs that used the `printf()` or `scanf()` function:

```
#include <stdio.h>
```

This include file contains function declarations and macro definitions associated with the I/O routines from the standard library. Therefore, whenever using a function from this library, you should include this file in your program.

In this chapter, you learn about many of the I/O functions that are provided in the standard library. Unfortunately, space does not permit lengthy details about these functions or discussions of each function that is offered. Refer to Appendix B, “The Standard C Library,” for a list of most of the functions in the library.

# Character I/O: getchar() and putchar()

The `getchar()` function proved convenient when you wanted to read data a single character at a time. You saw how you could develop a function called `readLine()` to read an entire line of text that the user inputted. This function repeatedly called `getchar()` until a newline character was read.

There is an analogous function for writing data a single character at a time. The name of this function is `putchar()`.

A call to the `putchar()` function is quite simple: The only argument it takes is the character to be displayed. So, the call

```
putchar (c);
```