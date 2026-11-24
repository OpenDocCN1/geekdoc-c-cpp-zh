IS_LOWER_CASE macro defined in the chapter text and the IS_UPPER_CASE macro defined in exercise 6.

+   8. Write a macro IS_DIGIT that gives a nonzero value if a character is a digit '0' through '9'. Use this macro in the definition of another macro IS_SPECIAL, which gives a nonzero result if a character is a special character; that is, not alphabetic and not a digit. Be certain to use the IS_ALPHABETIC macro developed in exercise 7.

+   9. Write a macro ABSOLUTE_VALUE that computes the absolute value of its argument. Make certain that an expression such as

```
ABSOLUTE_VALUE (x + delta)
```

+   is properly evaluated by the macro.

+   10. Consider the definition of the printfint macro from this chapter:

Click here to view code image

```
#define printfint(n) printf ("%i\n", x ## n)
```

+   Could the following be used to display the values of the 100 variables x1-x100? Why or why not?

```
for (i = 1; i < 100; ++i)
printfx (i);
```

+   11. Test the system library functions that are equivalent to the macros you developed in the preceding three exercises. The library functions are called isupper, isalpha, and isdigit. You need to include the system header file <ctype.h> in your program in order to use them.