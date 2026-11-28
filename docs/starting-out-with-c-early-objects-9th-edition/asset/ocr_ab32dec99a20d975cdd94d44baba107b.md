# Figure 14-2

![](bbox=[0.395, 0.125, 0.595, 0.52])

fourth instance of the function will return. Control of the program will return from the fourth instance of the function to the point in the third instance directly after the recursive function call:

```
if (times > 0)
{
    cout << "This is a recursive function.\n";
    message(times - 1);
}
```

Because there are no more statements to be executed after the function call, the third instance of the function returns control of the program to the second instance. This repeats until all instances of the function return. Program 14-1 demonstrates the recursive message function, modified to show the value of the parameter to each call.

# Program 14-1

```
// This program demonstrates a simple recursive function.
#include <iostream>
using namespace std;
```