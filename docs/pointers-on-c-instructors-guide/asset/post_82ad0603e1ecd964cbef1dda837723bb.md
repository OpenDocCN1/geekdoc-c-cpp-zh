
## 2.2 Programming Exercises

- 9. The answer will vary from system to system, but on a UNIX system `cc main.c list.c report.c` is one command that does the job.

- 10. The answer will vary from system to system, but on a UNIX system you would add `-lparse` to the end of the command.

- 1. The sole purpose of this exercise is to make use of separate compilation, so the hardest thing about this program is accepting that it is as trivial as it sounds. The main program may also be implemented with a loop.

```
/*
** Main program to test the increment and negate functions.
*/
#include <stdio.h>

main( void )
{
    printf( "%d %d\n", increment( 10 ), negate( 10 ) );
    printf( "%d %d\n", increment( 0 ), negate( 0 ) );
    printf( "%d %d\n", increment( -10 ), negate( -10 ) );
}
```

Solution 2.1a main.c

```
/*
** A function to increment a value and return it.
*/
int
increment( int value )
{
    return value + 1;
}
```

Solution 2.1b increment.c

```
/*
** A function to negate a value and return it.
*/
int
negate( int value )
{
    return -value;
}
```

Solution 2.1c negate.c

## 3 Data

### 3.1 Questions

Note to instructor: The first few questions ask the students to investigate some behaviors on their own implementation. The answers given describe what the Standard says about each situation; this is far more detailed than students are likely to discover on their own. You may wish to use some of the material in these answers in your presentation.

- 1. Depends; look in `<limits.h>` for the definitions. The location of this include file may vary; on UNIX systems it is typically found in the directory `/usr/include`. For Borland compilers, look in the `include` directory found where the compiler was installed.

- 2. Depends; look in `<float.h>` for the definitions. See above for the location of this file.

- 3. Many compilers will give a warning message. The Standard defines the runtime behavior roughly this way: if the value to be assigned is small enough to fit in the shorter variable, its value is preserved; otherwise, it is implementation dependent. The carefully worded description implies that the implementation may simply discard the high-order bits that don't fit, which on most machines gives the most efficient object code. This is obviously not portable.

- 4. When you compile it, you may get a warning message. The runtime behavior is defined in much the same manner as for integers: If the value fits in the smaller variable, it works; otherwise it is implementation dependent. With floating-point values, though, a value "doesn't fit" only if its exponent is larger than the shorter type can hold. If the exponent fits, there is still the mantissa, which might have more significance than the shorter type can maintain. In this case, the value is replaced with nearest value that can be represented in the shorter variable; it is implementation dependent whether this rounds, truncates, or does something else.

- 5. `enum Change { PENNY = 1, NICKEL = 5, DIME = 10, QUARTER = 25, HALF_DOLLAR = 50, DOLLAR = 100 };`

  Though the problem did not require it, this declaration gives each symbol a value indicating its actual worth. This would facilitate arithmetic on these values.

- 6. Depends on the implementation; consult the documentation.

- 7. It is needed only for characters, and even then only on machines where the default character is unsigned. It is allowed in other contexts (e.g., `signed int`) only for consistency.

- 12. There is no difference.

- 13. The left declaration still does what it previously did, but the statements on the right are in error; you cannot assign to a constant variable.

- 14. True, except when a nested block declares another variable with the same name, which hides the earlier variable and makes it inaccessible from within the nested block.

- 15. False. The only automatic variables are those with block scope, and these cannot ever be accessed by name from other blocks.

- 16. No, that changes its storage class, but not its scope; the answer is still false.

- 17. None is needed.

- 18. No; it still has internal linkage, so every function that comes later in the file may access it.

- 19. `extern int x;`

- 20. Yes; now there is no declaration that will enable you to access x from a different source file.

- 21. Inside: the variable is automatic, it is reinitialized each time the function is called, its scope is limited to the function, it has no linkage. Outside: the variable is static, it is initialized only once before the program begins to run, it has file scope, and external linkage.

- 22. The trick to this one is to realize that function y can be put ahead of x in the file; after that, the rest is straightforward. Watch for assignment statements though; the problem specifies no executable statements in the functions.

- 23. The trick to this one is to realize that function y can be put ahead of x in the file; after that, the rest is straightforward. Watch for assignment statements though; the problem specifies no executable statements in the functions.

```
static char b = 2;

void y( void )
{
}

int a = 1;

void x( void )
{
    int c = 3;
    static float d = 4;
}
```

- 24. There is one error. The declaration of c in line 6 conflicts with the function parameter c. Some compilers have been seen to flag line 24 as an error, saying it conflicts with the declaration in line 20. This should not be an error, as the scope of y from line 20 runs out at line 22, so there is no conflict.

| Name (Line) | Storage Class | Scope | Linkage | Initial Value |
| :--- | :--- | :--- | :--- | :--- |
| w (1) | static | 1–8, 17–31 | internal | 5 |
| x (2) | static | 2–18, 23–31 | external | Note a |
| func1 (4) | – | 4–31 | external | – |
| a (4) | auto | 5–18, 23 | none | Note b |
| b, c (4) | auto | 5–11, 16–23 | none | Note b |
| d (4) | auto | 6–8, 17, 23 | none | garbage |
| e (4) | auto | 6–8, 17–23 | none | 1 |
| d (9) | auto | 9–11, 16 | none | garbage |
| e, w (9) | auto | 9–16 | none | garbage |
| b, c, d (12) | auto | 12–15 | none | garbage |
| y (12) | static | 13–15 | none | 2 |
| a, d, x (19) | register | 19–22 | none | garbage |
| y (19) | static | 20–22 | external | Note a |
| y (24) | static | 24–31 | internal | zero |
| func2 (26) | – | 26–31 | external | – |
| a (26) | auto | 27–31 | none | Note b |
| y (28) | static | 28–31 | Note c | see y (24) |
| z (29) | static | 29–31 | none | zero |

Note a:
If the variable is not initialized in any other declaration, it will have an initial value of zero.

Note b:
The initial value of a function parameter is the argument that was passed when the function was called.

Note c:
The extern keyword doesn't change the linkage of y that was declared in line 24.

## 4.1 Questions

- 2. Trick question! There is no “assignment statement” in C. Assignments are done with an expression statement that uses the assignment operator, as in:

```
x = y + z;
```

- 3. Yes, it is legal. This is useful if you need to introduce a temporary variable for the enclosed statements, but wish to restrict access to the variable to only those statements.

- 5. The integers starting at 0 and ending with 9. The value 10 is not printed.

- 6. When there are no initialization or adjustment expressions.

- 7. Despite the indentation, the call to putchar is not in the loop because there are no braces. As a result, the input is not printed, only the checksum. Note that the only thing printed by putchar is the end of file indicator; on most systems, this is not a valid character.

- 8. When the body of the loop must be executed once even if the condition is initially false.

- 10. Either a for or a while may be used, but not a do.

```
int n_blank;
int counter;

scanf( "%d", &n_blank );
for( counter = 0; counter < n_blank;
     counter = counter + 1 ) {
    putchar( '\n' );
}
```

- 11. if ( x < y || a >= b )

```
printf( "WRONG" );
else
    printf( "RIGHT" );
```
