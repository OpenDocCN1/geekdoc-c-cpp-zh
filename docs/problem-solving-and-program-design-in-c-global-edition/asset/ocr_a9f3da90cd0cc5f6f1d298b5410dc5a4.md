# FIGURE 3.11 Function Prototypes and Main Function for Stick Figure

```
/*
 * Draws a stick figure
 */

#include <stdio.h>         /* printf definition */

/* function prototypes */

void draw_circle(void);   /* Draws a circle   */
void draw_intersect(void); /* Draws intersecting lines */
void draw_base(void);      /* Draws a base line   */
void draw_triangle(void);  /* Draws a triangle   */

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

main function. A function prototype tells the C compiler the data type of the function, the function name, and information about the arguments that the function expects. The data type of a function is determined by the type of the value returned by the function. The functions declared in Fig. 3.11 are void functions (that is, their type is void) because they do not return a value. In the function prototype

void function a function that does not return a value

void draw_circle(void); /* Draws a circle */ the second void indicates that draw_circle expects no arguments.