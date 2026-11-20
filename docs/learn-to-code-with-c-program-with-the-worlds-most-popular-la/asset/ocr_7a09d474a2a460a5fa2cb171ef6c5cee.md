controlling the loop in one place. Here’s an example:

```
#include <stdio.h>
void main (void) {
int a;
for (a = 0; a < 5; a++)
{
printf ("a is equal to %d\n", a);
}
printf ("a is equal to %d and I've finished\n", a); }
```

# [ MULTIPLE INITIALISATIONS ]

You can initialise multiple variables in a for loop – just separate them by commas. So if you want to set two variables at the start of the loop, you can use for (a = 0, b = 1;<test>; <increment>)

This isn’t all that different from a while loop, but all of the control for the loop lives in the round brackets after the for keyword. This contains three statements, separated by semicolons: in order, these are the initial condition, the test, and the increment.

a = 0 is the initial condition; the variable a is initialised to 0 at the start of the loop.

a < 5 is the test, just like in a while loop. This is checked on each iteration of the loop, and the loop code is only executed if the test evaluates to true; as soon as the test is false, execution continues after the curly bracket at the end