```
// This program illustrates how the fixed, showpoint, and
// setprecision manipulators work when used together.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   double amount = 125.0;

   cout << setw(4) << amount << endl;
   cout << showpoint;
   cout << setprecision(2) << amount << endl;
   cout << fixed << setprecision(2) << amount << endl;
   return 0;
}
```

# Program Output

```
125
125.00
125.00
```

When amount is printed the first time, in line 11, the showpoint and setprecision manipulators have not yet been set. Therefore, since the value being displayed requires no decimal digits, only 125 is displayed. When amount is printed the second time, in line 14, the showpoint manipulator has been set, so the decimal point is followed by zeros. However, since the setprecision manipulator has not yet been set, we have no control over how many zeroes are to be printed, and 125.00 is displayed. Finally, when amount is printed the third time, in line 17, the fixed and setprecision manipulators have both been set, specifying that exactly two decimal digits are to be printed, so 125.00 is displayed.

Actually, when the fixed and setprecision manipulators are both used, it is not necessary to use the showpoint manipulator. For example,
cout << fixed << setprecision(2);
will automatically display a decimal point before