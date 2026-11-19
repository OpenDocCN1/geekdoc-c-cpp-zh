int, positioning the smallest subunit of the currency in the units position for calculations. Subsequently, the decimal point is interpolated into the output results.

With all of these warnings in place, it is important to be aware that floating-point variables are extremely heavily used in scientific and engineering work, as well as in some financial work such as computing interest or the calculating the “present value” of a monetary unit.

The following programmed example illustrates the use of double-precision variables when displaying various quotients. Be aware that the operator << is given a different implementation in the C++ language for displaying double outputs than it is for displaying int outputs. As the four outputs below suggest, the default field formats for double contain six significant digits, a preceding or intervening decimal point as required, a preceding insignificant zero if required and a trailing “e” indicator to indicate a power-of-10 multiplier if required. Also, as you can see in the second output, the default format will round upward if required, and the e+08 expression attached to the fourth output means to multiply the value of 3.33333 by 100,000,000 to obtain the actual value in standard notation. You will note that the nominal field width of the outputs is a maximum of twelve positions, with a precision of up to six digits.

```
#include <iostream>
using namespace std;
int main ()
{
    double a = -1, b = 3, c = 2, d = 1000000, e = 1000000000;
    cout << a / b << endl;
    cout << c / b << endl;
    cout << d / b << endl;
```