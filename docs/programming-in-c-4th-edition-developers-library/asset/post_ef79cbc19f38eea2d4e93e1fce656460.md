
must be typed *before* the program name on the command line). This technique enables names to be defined *without* having to edit the source program.

A value can also be assigned to the defined name on the command line. For example,

Click here to view code image

```
gcc -D GNUDIR=/c/gnustep program.c
```

invokes the gcc compiler, defining the name GNUDIR to be the text /c/gnustep.

## Avoiding Multiple Inclusion of Header Files

The #ifndef statement follows along the same lines as the #ifdef. This statement is used the same way the #ifdef statement is used, except that it causes the subsequent lines to be processed if the indicated symbol is *not* defined. This statement is often used to avoid multiple inclusion of a file in a program. For example, inside a header file, if you want to make certain it is included only once in a program, you can define a unique identifier that can be tested later. Consider the sequence of statements:

```
#ifndef _MYSTDIO_H
#define _MYSTDIO_H
...
#endif /* _MYSTDIO_H */
```

Suppose you typed this into a file called mystdio.h. If you included this file in your program with a statement like this:

```
#include "mystdio.h"
```

the #ifndef inside the file would test whether _MYSTDIO_H were defined. Because it wouldn't be, the lines between the #ifndef and the matching #endif would be included in the program. Presumably, this would contain all of the statements that you want included in your program from this header file. Notice that the very next line in the header file defines _MYSTDIO_H. If an attempt were made to again include the file in the program, _MYSTDIO_H would be defined, so the statements that followed (up to the #endif, which presumably is placed at the very end of your header file) would not be included in the program, thus avoiding multiple inclusion of the file in the program.

This method as shown is used in the system header files to avoid their multiple inclusion in your programs. Take a look at some and see!

## The #if and #elif Preprocessor Statements

The #if preprocessor statement offers a more general way of controlling conditional compilation. The #if statement can be used to test whether a constant expression evaluates to nonzero. If the result of the expression is nonzero, subsequent lines up to a #else, #elif, or #endif are processed; otherwise, they are skipped. As an example of how this might be used, assume you define the name OS, which is set to 1 if the operating system is Macintosh OS, to 2 if the operating system is Windows, to 3 if the operating system is Linux, and so on. You could write a sequence of statements to conditionally compile statements based upon the value of OS as follows:

Click here to view code image

```
#if OS == 1 /* Mac OS */
...
#elif OS == 2 /* Windows */
...
#elif OS == 3 /* Linux */
...
#else
...
#endif
```

With most compilers, you can assign a value to the name OS on the command line using the -D option discussed earlier. The command line

```
gcc -D OS=2 program.c
```

compiles program.c with the name OS defined as 2. This causes the program to be compiled to run under Windows.

The special operator

```
defined (name)
```

can also be used in #if statements. The set of preprocessor statements

```
#if defined (DEBUG)
...
#endif
```

and

```
#ifdef DEBUG
...
#endif
```

does the same thing. The statements

Click here to view code image

```
#if defined (WINDOWS) || defined (WINDOWSNT)
# define BOOT_DRIVE "C:/"
#else
# define BOOT_DRIVE "D:/"
#endif
```

define BOOT_DRIVE as "C:/" if either WINDOWS or WINDOWSNT is defined and as "D:/" otherwise.

## The #undef Statement

On some occasions, you might need to cause a defined name to become undefined. This is done with the #undef statement. To remove the definition of a particular name, you write

```
#undef name
```

So the statement

```
#undef LINUX
```

removes the definition of LINUX. Subsequent #ifdef LINUX or #if defined (LINUX) statements will evaluate as FALSE.

This concludes the discussion of the preprocessor. You have seen how the preprocessor can be used to make programs easier to read, write, and modify. You'll also see how you can use include files to group common definitions and declarations together into a file that can be shared among different files. Some other preprocessor statements that weren't described here are described in Appendix A, "C Language Summary."

In the next chapter, you'll learn more about data types and type conversions. Before proceeding, try the following exercises.

## Exercises

- 1. Type in and run the three programs presented in this chapter, remembering to type in the .h include file associated with Program 12.3. Compare the output produced by each program with the output presented in the text.
- 2. Locate the system header files <stdio.h>, <limits.h>, and <float.h> on your system (on Unix systems, look inside the /usr/include directory). Examine the files to see what's in them.
- 3. Define a macro MIN that gives the minimum of two values. Then write a program to test the macro definition.
- 4. Define a macro MAX3 that gives the maximum of three values. Write a program to test the definition.
- 5. Write a macro SHIFT to perform the identical purpose as the shift function of Program 11.3.
- 6. Write a macro IS_UPPER_CASE that gives a nonzero value if a character is an uppercase letter.
- 7. Write a macro IS_ALPHABETIC that gives a nonzero value if a character is an alphabetic character. Have the macro use the IS_LOWER_CASE macro defined in the chapter text and the IS_UPPER_CASE macro defined in exercise 6.
- 8. Write a macro IS_DIGIT that gives a nonzero value if a character is a digit '0' through '9'. Use this macro in the definition of another macro IS_SPECIAL, which gives a nonzero result if a character is a special character; that is, not alphabetic and not a digit. Be certain to use the IS_ALPHABETIC macro developed in exercise 7.
- 9. Write a macro ABSOLUTE_VALUE that computes the absolute value of its argument. Make certain that an expression such as

```
ABSOLUTE_VALUE (x + delta)
```

is properly evaluated by the macro.
- 10. Consider the definition of the printfint macro from this chapter:

Click here to view code image

```
#define printfint(n) printf ("%i\n", x ## n)
```

Could the following be used to display the values of the 100 variables x1-x100? Why or why not?

```
for (i = 1; i < 100; ++i)
printfint (i);
```
- 11. Test the system library functions that are equivalent to the macros you developed in the preceding three exercises. The library functions are called isupper, isalpha, and isdigit. You need to include the system header file <ctype.h> in your program in order to use them.

## 13. Extending Data Types with the Enumerated Data Type, Type Definitions, and Data Type Conversions

This chapter introduces you to a data type that has not yet been described: the enumerated data type. You also learn about the `typedef` statement, which enables you to assign your own names to basic data types or to derived data types. Finally, in this chapter you see the precise rules that are used by the compiler in the conversion of data types in an expression. Although the three topics covered in this chapter are diverse, understanding them is an important step in maximizing the power of data use in your programs. The topics covered include

- Using enumerated data types
- Creating your own labels of C's existing data types with the `typedef` statement
- Converting existing data types to others

## Enumerated Data Types

Wouldn't it be nice if you could define a variable and specify the valid values that could be stored into that variable? For example, suppose you had a variable called `myColor` and you wanted to use it to store only one of the primary colors, `red`, `yellow`, or `blue`, and no other values. This type of capability is provided by the enumerated data type.

An enumerated data type definition is initiated by the keyword `enum`. Immediately following this keyword is the name of the enumerated data type, followed by a list of identifiers (enclosed in a set of curly braces) that define the permissible values that can be assigned to the type. For example, the statement

Click here to view code image

```
enum primaryColor { red, yellow, blue };
```

defines a data type `primaryColor`. Variables declared to be of this data type can be assigned the values `red`, `yellow`, and `blue` inside the program, _and no other values_. That's the theory anyway! An attempt to assign another value to such a variable causes some compilers to issue an error message. Other compilers simply don't check.

To declare a variable to be of type `enum primaryColor`, you again use the keyword `enum`, followed by the enumerated type name, followed by the variable list. So the statement
