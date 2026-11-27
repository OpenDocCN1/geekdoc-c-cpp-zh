print it right justified in a field of 10 spaces. Program 15-2 implements this strategy to format a table of prices. The formatting process is embedded in a function that takes a string argument containing the unformatted number and returns the formatted amount as a string object. The main function then writes this string right justified in a field of 10.

# Program 15-5

```
```cpp
// This program demonstrates the use of an ostringstream
// object for dollar-and-cents formatting.
#include <iostream>
#include <iomanip>
#include <sstream>
#include <string>
using namespace std;

string dollarFormat(double); // Function Prototype

int main()
{
   const int ROWS = 3, COLS = 2;

   double amounts[ROWS][COLS] = { { 1845.47, 7.93, 11.11 },
                                  { 44.32, 17.29, 1289.7 },
                                  { 66.44, 7.29, 1289.7 } };

   // Format table of dollar amounts in column of width 10
   for (int row = 0; row < ROWS; row++)
   {
      for (int col = 0; col < COLS; col++)
      {
         cout << setw(10)
              << dollarFormat(amounts[row][col]);
      }
      cout << endl;
   }
   return 0;
}
```
```