| Manipulator | Description |
| :--- | :--- |
| setw(int n) | Sets the display field width to size n. |
| fixed | Displays floating-point numbers in fixed f.f., decimal form. |
| showpoint | Displays the decimal point and trailing zeros for floating-point numbers even if they are not fractional parts. |
| setprecision(int n) | If the fixed manipulator is not set, n indicates the total number of significant digits to display. If the fixed manipulator is set, n indicates digits to the right of the decimal point. |
| left | Causes subsequent output to be left-justified. |
| right | Causes subsequent output to be right-justified. |

# Checkpoint

3.24 Write cout statements with stream manipulators that perform the following:

+   A) Display the number 34789 in a field of nine spaces with two decimal places of precision.
+   B) Display the number 7.0 in a field of five spaces with three decimal places of precision. The decimal point and any trailing zeroes should be displayed.
+   C) Display the number 5.789e+12 in fixed-decimal notation.
+   D) Display the number 67 left-justified in a field of seven spaces.

3.25 The following program skeleton asks for an angle in degrees and converts it to radians. The formatting of the final output is left to you.

```
#include <iostream>
#include <cmath>
using namespace std;

int main()
{
   const double PI = 3.14159;
   double degrees, radians;
```