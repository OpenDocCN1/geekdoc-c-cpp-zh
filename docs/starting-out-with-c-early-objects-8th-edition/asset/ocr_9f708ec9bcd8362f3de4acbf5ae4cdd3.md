# Program 4-5 (continued)

# Program Output

```
result = 4
result DOES NOT equal 4!
```

Typically, the value in result will be a number just short of 4, like 3.999996. To prevent errors like this, it is wise to stick with greater-than and less-than comparisons when using floating-point numbers. For example, instead of testing if the result equals 4.0, you could test to see if it is very close to 4.0. Program 4-6 demonstrates this technique.

# Program 4-6

```
// This program demonstrates how to safely test a floating-point number
// to see if it is, for all practical purposes, equal to some value.
#include <iostream>
#include <cmath>
using namespace std;

int main()
{
   double result = .666667 * 6.0;

   // 2/3 of 6 should be 4 and, if you print result, 4 is displayed.
   cout << "result = " << result << endl;

   // However, internally result is NOT precisely equal to 4.
   // So test to see if it is "close" to 4.
   if (abs(result - 4.0 < .0001))
      cout << "result DOES equal 4!" << endl;
   else
      cout << "result DOES NOT equal 4!" << endl;
   return 0;
}
```

# Program Output

```
result = 4
result DOES equal 4!
```

Line 16 of the program uses the abs function introduced in Chapter 3. Recall that it returns the absolute value of the argument. By using it, we ensure that the test condition will be true if the difference between result and 4.0 is less than .0001, regardless of whether result is just a tiny bit smaller or a tiny bit larger than .0001.

# Checkpoint

+   4.12 Write an if/else statement that assigns 0.10 to commission unless sales is greater than or equal to 50,000.00, in which case it assigns 0.20 to commission.
+   
+   4.13 Write an if/else statement that assigns 1 to x if y is equal to 100. Otherwise it should assign 0 to x.