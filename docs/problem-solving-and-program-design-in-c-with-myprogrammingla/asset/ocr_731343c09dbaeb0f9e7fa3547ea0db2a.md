The function call statement

```
draw_circle();
```

causes these printf statements to execute. Control returns to the main function after the circle shape is displayed.

# Function Definition (Function Without Arguments)

```
fname
name(void)
{
 local declarations
 executable statements
}
```

```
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