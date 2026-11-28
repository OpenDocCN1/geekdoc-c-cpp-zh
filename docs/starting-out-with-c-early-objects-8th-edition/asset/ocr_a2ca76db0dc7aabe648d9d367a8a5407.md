Another useful manipulator, showpoint, allows these defaults to be overridden. When showpoint is used, it indicates that a decimal point and decimal digits should be printed for a floating-point number, even if the value being displayed has no decimal digits. Here is the same code with the addition of the showpoint manipulator.

```
double x = 456.0;
cout << showpoint << x << endl;
```

It displays the following output:

456.000

Three zeros are shown because six significant digits are displayed if we do not specify how many decimal digits we want. We can use the fixed, showpoint, and setprecision manipulators together, as shown below, for even more control over how the output looks.

```
double x = 456.0;
cout << fixed << showpoint << setprecision(2) << x << endl;
```

This version of the code produces the following output:

456.00

Program 3-19 further illustrates the use of these manipulators. As with setprecision, the fixed and showpoint manipulators remain in effect until the programmer explicitly changes them.

# Program 3-19

```
// This program illustrates the how the showpoint, setprecision, and
// fixed manipulators operate both individually and when used together.
#include <iostream>
#include <iomanip> // Header file needed to use stream manipulators
using namespace std;

int main()
{
   double x = 6.0;

   cout << x << endl;
   cout << showpoint << x << endl;
   cout << setprecision(2) << x << endl;
   cout << fixed << x << endl;

   return 0;
}
```

# Program Output

6
6.00000
6.0
6.00