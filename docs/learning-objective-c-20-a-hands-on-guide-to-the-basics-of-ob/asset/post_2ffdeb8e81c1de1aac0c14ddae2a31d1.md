
![](img/1c473c34992e5b9d1843b4f55f4a9a5d_70_0.png)

Figure 1.2 Installing the command line tools

You are now ready to compile. If your source code file is named *MyCProgram.c*, you can compile it by typing the following at the command prompt:

```
gcc -o MyProgram MyProgram.c
```

The -o flag allows you to give the compiler a name for your final executable. If the compiler complains that you have made a mistake or two, go back and fix them, then try again. When your program compiles successfully, you can run it by typing the executable name at the command prompt:

MyProgram

If you want to debug your program using gdb, the GNU debugger, you must use the -g flag when you compile:

```
gcc -g -o MyProgram MyProgram.c
```

The -g flag causes gcc to attach debugging information for gdb to the final executable. To use gdb to debug a program, type gdb followed by the executable name:

```
gdb MyProgram
```

Documentation for gdb is available at the GNU website, www.gnu.org/software/gdb/ or from Apple at http://developer.apple.com/mac/library/documentation/DeveloperTools/gdb/gdb/gdb_toc.html. In addition, there are many websites with instructions for using gdb. Search for “gdb tutorial”.

## Summary

This chapter has been a review of the basic parts of the C language. The review continues in Chapter 2, which covers the memory layout of a C program, declaring variables, variable scope and lifetimes, and dynamic allocation of memory. Chapter 3 begins the real business of this book: object-oriented programming and the object part of Objective-C.

## Exercises

- 1. Write a function that returns the average of two floating-point numbers. Write a small program to test your function and log the output. Next, put the function in a separate source file but “forget” to declare the function in the file that has your main routine. What happens? Now add the function declaration to the file with your main program and verify that the declaration fixes the problem.

- 2. Write another averaging function, but this time try to pass the result back in one of the function's arguments. Your function should be declared like this:

  `void average( float a, float b, float average )`

  Write a small test program and verify that your function doesn’t work. You can’t affect a variable in the calling context by setting the value of a function parameter.

  Now change the function and its call to pass a pointer to a variable in the calling context. Verify that the function can use the pointer to modify a variable in the calling context.

- 3. Assume that you have a function, int FlipCoin(), that randomly returns a 1 to represent heads or a 0 to represent tails. Explain how the following code fragment works:

  ```
  int flipResult;

  if ( flipResult = FlipCoin() )
      printf("Heads is represented by %d\n", flipResult );
  else
      printf("Tails is represented by %d\n", flipResult );
  ```

  As you will see in Chapter 6, “Classes and Objects,” an if condition similar to the one in the preceding example is used in the course of initializing an Objective-C object.

- 4. An identity matrix is a square array of numbers with ones on the diagonal (the elements where the row number equals the column number) and zero everywhere else. The 2×2 identity matrix looks like this:

  ```
  [ 1 0 ]
  [ 0 1 ]
  ```

Write a program that calculates and stores the 4×4 identity matrix. When your program is finished calculating the matrix, it should output the result as a nicely formatted square array.

- 5. Fibonacci numbers (http://en.wikipedia.org/wiki/Fibonacci_number) are a numerical sequence that appears in many places in nature and in mathematics. The first two Fibonacci numbers are defined to be 0 and 1. The nth Fibonacci number is the sum of the previous two Fibonacci numbers:
  F_n = F_{n-1} + F_{n-2}
  Write a program that calculates and stores the first 20 Fibonacci numbers. After calculating the numbers, your program should output them, one on a line, along with their index. The output lines should be something like:
  Fibonacci Number 2 is: 1
  Use a #define to control the number of Fibonacci numbers your program produces, so that it can be easily changed.

- 6. Rewrite your program from the previous exercise to use a while loop instead of a for loop.

- 7. What if you are asked to calculate the first 75 Fibonacci numbers? If you are using ints to store the numbers, there is a problem. You will find that the 47th Fibonacci number is too big to fit in an int. How can you fix this?

- 8. Judging by the number of tip calculators available in the iPhone App Store, a substantial fraction of the population has forgotten how to multiply. Help out those who can’t multiply but can’t afford an iPhone. Write a program that calculates a 15% tip on all the checks between $10 and $50. (For brevity, go by $0.50 increments.) Show both the check and the tip.

- 9. Now make the tip calculator look more professional. Add a column for 20% tips (Objective-C programmers eat in classy joints). Place the proper headers on each column and use a pair of nested loops so that you can output a blank line after every $10 increment. Using the conversion specifier %.2f instead of %f will limit the check and tip output to two decimal places. Using %s in the format string will cause printf to output a single % character.

- 10. Define a structure that holds a rectangle. Do this by defining a structure that holds the coordinates of a point and another structure that represents a size by holding a width and a height. Your rectangle structure should have a point that represents the lower-left corner of the rectangle and a size. (The Cocoa frameworks define structures like these, but make your own for now.)

- 11. One of the basic tenets of efficient computer graphics is “Don’t draw if you don’t have to draw.” Graphics programs commonly keep a bounding rectangle for each graphic object. When it is time to draw the graphic on the screen, the program compares the graphic's bounding rectangle with a rectangle representing the window. If there is no overlap between the rectangles, the program can skip trying to draw the graphic. Overall, this is usually a win; comparing rectangles is much cheaper than drawing graphics.

Write a function that takes two rectangle structure arguments. (Use the structures that you defined in the previous exercise.) Your function should return 1 if there is a non-zero overlap between the two rectangles, and 0 otherwise. Write a test program that creates some rectangles and verify that your function works.

This page intentionally left blank

## More About C Variables

When you write a program in most common scripting languages, you rarely have to spend much time thinking about variables. You create variables just by using them and you don't have to worry about what happens to your variables when you are finished with them. The language's interpreter takes care of all the details for you.

When you code in a compiled language, life is not so simple. You must declare any variables that you use in your program by telling the compiler the type and name of each variable. The compiler then looks at the declared type of the variable, reserves the appropriate number of bytes, and associates the variable name with those bytes.

In this chapter, we'll look at the form of variable declarations in Objective-C and where the compiler arranges storage for different kinds of variables.

### Memory Layout of an Objective-C Program

To understand the material in the rest of the chapter, it's helpful to know how an Objective-C program is arranged in memory. Figure 2.1 shows a simplified diagram of a running program's virtual address space.

![](img/1c473c34992e5b9d1843b4f55f4a9a5d_75_0.png)

Figure 2.1 The virtual address space of a running Objective-C program

**Note**

The virtual address space is the address space that a program “sees.” The translation between virtual address space and the actual physical addresses is handled invisibly by the OS and the computer’s Memory Management Unit (MMU).

Going in order from low to high virtual address:

- The text segment contains the program’s executable code and read-only data.
- The data segment contains read-write data including global variables.
- The heap contains blocks of memory that can be dispensed to the program on request. (See Dynamic Allocation, later in this chapter.) When more memory is required, the system may expand the heap upward.
- The stack is used for calling functions. When you call a function, the system constructs a stack frame for the called function. The stack frame is a region of memory built on the bottom (lowest address) of the stack. The stack pointer (which points to the lowest address of the stack) moves downward. The stack frame contains space for the called function’s parameters and local variables, space for saving the values of any registers that need to be saved across the function call, and some control information. When the function returns, the stack pointer is restored to its previous (higher address) value and control returns to the calling function. The important point to remember about this process is after a function returns, the contents of its stack frame are no longer valid.

**Note**

Some people like to think of the stack as expanding upward, analogous to a pile of physical papers on their desk. They refer to the stack pointer as pointing to the “top of the stack.” However you choose to think about it, the stack grows downward in terms of memory addresses. Calling a function moves the stack pointer to a lower address and returning from a function moves it back to a higher address.

## Automatic Variables

Variables you declare in a function or subroutine are called automatic or local variables. Consider the following simple function:

```
void logaverage( float a, float b )
{
    float average;
    average = .5 * ( a + b);
    printf( "The average is %f\n", average);
}
```

In the preceding example, average is an automatic variable.
