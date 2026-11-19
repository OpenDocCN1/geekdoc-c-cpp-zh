![](bbox=[0.106, 0.122, 0.888, 0.378])

Figure 1.10 The Workspace Window for Solution Explorer and Class View

dividing bar and the cursor will move to main() in the file Hello.cpp displaying the code. This feature is very helpful as projects and programs become more complicated and include many functions and classes.

Let's now fix the HelloProject so that it operates easily as a standalone executable. We will do this by arranging to have “Hello World!” remain on the screen until you are ready to terminate the program. The lines of code below (in printf form) will provide that capability:

```
/* Hello World Example - Writes "Hello World" to the screen
And waits for a keystroke to terminate*/
#include <stdio.h>
#include <conio.h>
void main (void)
{
printf ("\n\nHello World!\n\n");
printf ("\n\n\nFinished reading? Strike any key...\n");
_getch();
}
```