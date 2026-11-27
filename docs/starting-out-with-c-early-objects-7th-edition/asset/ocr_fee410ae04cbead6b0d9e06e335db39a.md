```
// This program demonstrates how the setprecision manipulator
// affects the way a floating-point value is displayed.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   double number1 = 123.4567, number2 = 26.331;

   cout << setprecision(5) << number1 << endl;
   cout << setprecision(9) << number1 << endl;
   cout << setprecision(3) << number1 << endl;
   cout << setprecision(6) << number1 << endl;
   cout << setprecision(2) << number1 << endl;
   cout << setprecision(8) << number2 << endl;
   return 0;
}
```

```
Program Output
4.31000
4.31000
4.31000
4.31
4.3
4.3
4.
```

![](bbox=[0.04, 0.51, 0.1, 0.55])

NOTE: With prestandard compilers, your output may be different from that shown in Program 3-17.

The first value in Program 3-17 is displayed in line 12 without the setprecision manipulator. (By default, the system displays floating-point values with six digits of precision.) The setprecision manipulator tells the print how many digits to print, four, three, two, and one significant digits. Notice that, unlike setw, setprecision does not count the decimal point. When we used setprecision(5), for example, the output contained five significant digits, which required six positions to print 4.31000.

If the value of a number is expressed in fewer