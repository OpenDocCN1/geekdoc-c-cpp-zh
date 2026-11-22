
## FIGURE 3.11 Function Prototypes and Main Function for Stick Figure

```c
/*
 * Draws a stick figure
 */

#include <stdio.h> /* printf definition */

/* function prototypes */

void draw_circle(void); /* Draws a circle */
void draw_intersect(void); /* Draws intersecting lines */
void draw_base(void); /* Draws a base line */
void draw_triangle(void); /* Draws a triangle */

int
main(void)
{
/* Draw a circle. */
draw_circle();

/* Draw a triangle. */
draw_triangle();

/* Draw intersecting lines. */
draw_intersect();

return (0);
}
```

main function. A function prototype tells the C compiler the data type of the function, the function name, and information about the arguments that the function expects. The data type of a function is determined by the type of the value returned by the function. The functions declared in Fig. 3.11 are **void functions** (that is, their type is void) because they do not return a value. In the function prototype

void function
a function that does
not return a value

void draw_circle(void); /* Draws a circle */
the second void indicates that draw_circle expects no arguments.

## Function Prototype (Function Without Arguments)

### FORM
`ftype fname(void);`

### EXAMPLE
`void draw_circle(void);`

### INTERPRETATION
The identifier `fname` is declared to be the name of a function. The identifier `ftype` specifies the data type of the function result.

Note: `ftype` is `void` if the function does not return a value. The argument list (`void`) indicates that the function has no arguments. The function prototype must appear before the first call to the function.

## Function Definitions

Although the prototype specifies the number of arguments a function takes and the type of its result, it does not specify the function operation. To do this, you need to provide a definition for each function subprogram similar to the definition of the main function. Figure 3.12 shows the definition for function `draw_circle`.

The function heading is similar to the function prototype in Fig. 3.11 except that it is not ended by the symbol `;`. We have adopted a style that places the function type on a separate line. (Industrial C developers often use this style to make function definitions easy to find in long source files.) The function body, enclosed in braces, consists of three calls to function `printf` that cause the computer to display a circular shape. We omit the `return` statement because `draw_circle` does not return a result.

## FIGURE 3.12 Function draw_circle

```c
/*
 * Draws a circle
 */

void
draw_circle(void)
{
    printf(" *   \n");
    printf(" * *\n");
    printf(" *   \n");
}
```

The function call statement

```c
draw_circle();
```

causes these printf statements to execute. Control returns to the main function after the circle shape is displayed.

## Function Definition (Function Without Arguments)

```c
ftype
fname(void)
{
 local declarations
 executable statements
}
```

```c
/*
 * Displays a block-letter H
 */
void
print_h(void)
{
 printf("** *\n");
 printf("*** *\n");
 printf("*****\n");
 printf("*****\n");
 printf("*****\n");
 printf("*****\n");
}
```

The function fname is defined. In the function heading, the identifier ftype specifies the data type of the function result. Notice that there are no semicolons after the lines of the function heading. The braces enclose the function body. Any identifiers that are declared in the optional local declarations are defined only during the execution of the function and can be referenced only within the function. The executable statements of the function body describe the data manipulation to be performed by the function.

> Note: ftype is void if the function does not return a value. The argument list (void) indicates that the function has no arguments. You can omit the void and write the argument list as ( ).

Each function body may contain declarations for its own variables. These variables are considered local to the function; in other words, they can be referenced only within the function. There will be more on this topic later.

The structure chart in Fig. 3.10 shows that the subproblem Draw a triangle (level 1) depends on the solutions to its subordinate subproblems Draw intersecting

```c
/*
 * Draws a triangle
 */
void
draw_triangle(void)
{
   draw_intersect();
   draw_base();
}
```

Lines and Draw a base (both level 2). Figure 3.13 shows how you can use top-down design to code function draw_triangle. Instead of using printf statements to display a triangular pattern, the body of function draw_triangle calls functions draw_intersect and draw_base to draw a triangle.

## Placement of Functions in a Program

Figure 3.14 shows the complete program with function subprograms. The subprogram prototypes precede the main function (after any #include or #define directives) and the subprogram definitions follow the main function. The relative order of the subprogram definitions does not affect their order of execution; that is determined by the order of execution of the function call statements.

```c
/* Draws a stick figure */

#include <stdio.h>     /* printf definition */

/* Function prototypes */
void draw_circle(void);     /* Draws a circle */
void draw_intersect(void);  /* Draws intersecting lines */
void draw_base(void);       /* Draws a base line */
void draw_triangle(void);   /* Draws a triangle */

(continued)
```

## FIGURE 3.14 (continued)

```c
int
main(void)
{
    /* Draw a circle.     */
    draw_circle();

    /* Draw a triangle.   */
    draw_triangle();

    /* Draw intersecting lines.   */
    draw_intersect();

    return (0);
}

/*
 * Draws a circle
 */
void
draw_circle(void)
{
    printf("*   *   *\n");
    printf("*   *   *\n");
    printf("*   *   *\n");
}

/*
 * Draws intersecting lines
 */
void
draw_intersect(void)
{
    printf("*   \\   *\n"); /* Use 2 \'s to print 1 */
    printf("*   \\   *\n");
    printf("*   \\   *\n");
}
```

```c
/*
 * Draws a base line
 */
void
draw_base(void)
{
    printf("-------\n");
}

/*
 * Draws a triangle
 */
void
draw_triangle(void)
{
    draw_intersect();
    draw_base();
}
```

If you look closely at function draw_intersect, you will notice that the symbol pair `\\` represents a single backslash character in a format string. This convention enables C to differentiate the backslash character from the escape symbol (just `\`).

## Program Style: Use of Comments in a Program with Functions

Figure 3.14 includes several comments. Each function begins with a comment that describes its purpose. If the function subprograms were more complex, we would include comments on each major algorithm step just as we did in function main. From now on throughout this text, the block comment and heading of each function definition are in color to help you locate functions in the program listing.

## Order of Execution of Function Subprograms and Main Function

Because the prototypes for the function subprograms appear before the main function, the compiler processes the function prototypes before it translates the main function. The information in each prototype enables the compiler to correctly translate a call to that function. The compiler translates a function call statement as a transfer of control to the function.

After compiling the main function, the compiler translates each function subprogram. During translation, when the compiler reaches the end of a function body, it inserts a machine language statement that causes a transfer of control back from the function to the calling statement.

Figure 3.15 shows the main function and function draw_circle of the stick figure program in separate areas of memory. Although the C statements are shown in Fig. 3.15, it is actually the object code corresponding to each statement that is stored in memory.

When we run the program, the first statement in the main function is the first statement executed (the call to draw_circle in Fig. 3.15). When the computer executes a function call statement, it transfers control to the function that is referenced (indicated by the colored line in Fig. 3.15). The computer allocates any memory that may be needed for variables declared in the function and then performs the statements in the function body. After the last statement in function draw_circle is executed, control returns to the main function (indicated by the black line in Fig. 3.15), and the computer releases any memory that was allocated to the function. After the return to the main function, the next statement is executed (the call to draw_triangle).

## Advantages of Using Function Subprograms

There are many advantages to using function subprograms. Their availability changes the way in which an individual programmer organizes the solution to a programming problem. For a team of programmers working together on a large program, subprograms make it easier to apportion programming tasks: Each programmer will be responsible for a particular set of functions. Finally, they simplify programming tasks because existing functions can be reused as the building blocks for new programs.

### Procedural Abstraction

Function subprograms allow us to remove from the main function the code that provides the detailed solution to a subproblem. Because these details are provided in the function subprograms and not in the main function,

![](img/944e01ebbdc28f505e9d5f582696b394_153_0.png)
