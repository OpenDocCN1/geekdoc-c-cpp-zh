Although we've solved this issue, there are times when you want to find more information about different stack frames. You can switch the debugger's context to go to any stack frame to inspect local variables. To do so, right click on the stack frame you are interested in and select "Switch to this frame":

![](bbox=[0.12, 0.15, 0.78, 0.29])

The debugger will move the yellow arrow to show you the function call being made in that stack frame. You will also be able to use the watches window to inspect local variables that are part of that stack frame.

# Breaking into a hung program

Sometimes you don't get a simple crash but instead you have a program that is "stuck"—perhaps in an infinite loop or waiting for some slow system call to finish. If you have a situation like this, you can run under the debugger, wait until you hit the problem, and then ask the debugger to break into the program.

Let's use another piece of example code to see how this works:

```
#include <iostream>

using namespace std;

int main ()
{
    int factorial = 1;
    for ( int i = 0; i < 10; i++ )
    {
        factorial *= i;
    }

    int sum = 0;
    for ( int i = 0; i < 10; i++ )
    {
        sum += i;
    }

    // factorial w/o two
    int factorial_without_two = 1;
    for ( int i = 0; i < 10; i++ )
    {
        if ( i == 2 )
        {
            continue;
        }
        factorial_without_two *= i;
    }

    // sum w/o two
    int sum_without_two = 0;
```