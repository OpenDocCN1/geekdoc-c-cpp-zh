![](bbox=[0.193, 0.108, 0.739, 0.382])

# TRY IT OUT Using the while Loop

You could rewrite the earlier example that computes averages (Ex3_10.cpp) to use the while loop.

```
```cpp
// Ex3_12.cpp
// Using a while loop to compute an average
#include <iostream>
using std::cin;
using std::cout;
using std::endl;

int main()
{
   double value {};                              // Value entered stored here
   double sum {};                                // Total of values accumulated here
   int i {};                                     // Count of number of values
   char Indicator {};                            // Continue or not?

   while( 'y' == indicator )                     // Loop as long as y is entered
   {
      cout << endl
           << "Enter a value: ";                // Read a value
      cin >> value;                             // Increment count
      ++i;                                      // Add current input to total
      sum += value;

      cout << endl
           << "Do you want to enter another value (enter y or n)? ";
      cin >> indicator;                         // Read indicator
   }

   cout << endl;
```
```