![](bbox=[0.235, 0.135, 0.745, 0.535])

of the program will return from the sixth instance of the function to the point in the fifth instance directly after the recursive function call:

```
void message (int times)
{
    if (times > 0)
    {
        cout << "This is a recursive function.\n"
             message (times - 1);  <--- Recursive call
    }  <--- Control returns here from the recursive call,
         causing the function to return.
}
```

Because there are no more statements to be executed after the function call, the fifth instance of the function returns control of the program back to the fourth instance. This repeats until all instances of the function return. Program 1 demonstrates the recursive message function.

# Program 1

```
// This program demonstrates a simple recursive function.
#include <iostream>
using namespace std;
```

(program continues)