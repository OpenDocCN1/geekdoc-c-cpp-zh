# Program 4-4

```
// This program demonstrates how a lack of precision in
// // floating-point numbers can make equality comparisons unreliable.
#include <iostream>
#include <cmath> // Needed for the abs function
using namespace std;

int main()
{
   double result;

   result = 9.0 * 6.6667 * 6.667;

   // Display result.
   cout << result << endl;

   // Demonstrate result == 4.0 result == 4.0;
   if (result == 4.0)
      cout << "result DOES equal 4." << endl;
   else
      cout << "result DOES NOT equal 4." << endl;

   // Demonstrate result == 4.0 result == 4.0;
   if (abs(result - 4.0) < 0.0001)
      cout << "result DOES equal 4." << endl;
   else
      cout << "result DOES NOT equal 4." << endl;
   return 0;
}
```

# Program Output

```
result = 4
result DOES NOT equal 4
result DOES equal 4
```

Line 16 of the program uses the abs function introduced in Chapter 2. Recall that it returns the absolute value of the argument. By using it, we ensure that the test condition will be true if the difference between result and 4.0 is less than 0.0001, regardless of which one is larger.

# Checkpoint

+   4.5 True or False: Both of the following if statements perform the same operation.

```
if (value > 10000)
   commissionRate = 0.25;
if (value > 10000) commissionRate = 0.25;
```

+   4.6 True or false: Both of the following if