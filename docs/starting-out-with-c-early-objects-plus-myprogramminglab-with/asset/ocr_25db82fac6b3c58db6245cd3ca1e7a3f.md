To use the exit function, you must include the cstdlib header file. Notice the function takes an integer argument. This argument is the exit code you wish the program to pass back to the computer's operating system. This code is sometimes used outside of the program to indicate whether the program ended successfully or as the result of a failure. In Program 6-29, the exit code zero is passed. This code, which is also normally used in the return statement at the end of a program's main function, indicates a successful program termination. Another way to signal this is to use the C++ named constant EXIT_SUCCESS. This constant, which is defined in cstdlib, is used with the exit function like this:

```
exit(EXIT_SUCCESS);
```

However, because it is considered good programming practice to always terminate a program at the end of the main function where possible, many programmers use exit() only to handle error conditions. In this case, the error code should indicate that a problem has occurred. This can be done by using another C++ named constant, EXIT_FAILURE. This named constant, also defined in cstdlib, is defined as the termination code that commonly represents an unsuccessful exit under the current operating system. Here is an example of its use:

```
exit(EXIT_FAILURE);
```

> WARNING! The exit() function unconditionally shuts down your program. Because it bypasses a program's normal logical flow, you should use it with caution.

# Checkpoint

+   6.24 Is it required that overloaded functions have different return types, different parameter lists, or both?

+   6.25 What is the output of the following program?

```
#include <iostream>
#include <cstdlib>
using namespace std;

void showVals(double, double);

int main()
{
   double x = 1.2, y = 4.5;

   showVals(x, y);
   return 0;
}

void showVals(double p1, double p2)
{
   cout << p1 << endl;
   exit(0);
   cout << p2 << endl;
}
```