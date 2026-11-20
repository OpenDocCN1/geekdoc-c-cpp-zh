```
using namespace std;

int main ()
{
    // The loop goes while i < 10, and i increases by one every loop
    for ( int i = 0; i < 10; i++ )
    {
        // Keep in mind that the loop condition checks
        // the conditional statement before it loops again.
        // consequently, when i equals 10 the loop breaks.
        // i is updated before the condition is checked.
        cout<< i << " squared is " << i * i << endl;
    }
}
Sample Code 16:for.cpp
```

This program is a very simple example of a for loop. To understand exactly when each part of a for loop executes, let's go through it:

+   1. The initialization step is run: i is set to zero
+   2. The condition is checked; since i is less than 10, the body is executed
+   3. The update step runs, adding 1 to i
+   4. The condition is checked and the loop ends unless the condition is true
+   5. If the condition is true, the body is executed and then everything is repeated, starting at step 3 until i is no longer less than 10.

Remember that the update step happens only after the loop runs. It doesn't take place the first time, before the loop body has run.

# Do-while loops

Do-while loops are special-purpose and fairly rare. The main purpose of do-while loops is to make it easy to write a loop body that happens at least once. The structure is

```
do
{
    // body...
} while ( condition );
```

The condition is tested at the end of the loop body instead of the beginning; therefore, the body of the loop will be executed at least once before the condition is checked. If the condition is true, we jump back to the beginning of the block and execute it again. A do-while loop is basically a reversed while loop. A while loop says, "Loop while the condition is true, and execute this block of code", a do-while loop says, "Execute this block of code, and then loop back while the condition is true". Here's a simple example that lets a user enter the password until it is correct:

```
#include <string>
#include <iostream>

using namespace std;

int main ()
```