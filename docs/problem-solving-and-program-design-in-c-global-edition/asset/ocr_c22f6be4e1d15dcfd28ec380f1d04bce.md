# Function Prototype (Function Without Arguments)

FORM: ftype fname(void);
EXAMPLE: void draw_circle(void);
INTERPRETATION: The identifier fname is declared to be the name of a function. The identifier ftype specifies the data type of the function result.
Note: ftype is void if the function does not return a value. The argument list (void) indicates that the function has no arguments. The function prototype must appear before the first call to the function.

# Function Definitions

Although the prototype specifies the number of arguments a function takes and the type of its result, it does not specify the function operation. To do this, you need to provide a definition for each function subprogram similar to the definition of the main function. Figure 3.12 shows the definition for function draw_circle.

The function heading is similar to the function prototype in Fig. 3.11 except that it is not ended by the symbol ;. We have adopted a style that places the function type on a separate line. (Industrial C developers often use this style to make function definitions easy to find in long source files.) The function body, enclosed in braces, consists of three calls to function printf that cause the computer to display a circular shape. We omit the return statement because draw_circle does not return a result.

# FIGURE 3.12 Function draw_circle

```
/*
* Draws a circle
*/
void
draw_circle(void)
{
printf(" * \n");
printf(" * \n");
printf(" * \n");
}
```