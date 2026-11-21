```
// Fig. 7.9: fig07_09.cpp
// Bar chart printing program.
#include <iostream>
#include <iomanip>
#include <array>
using namespace std;

int main()
{
   const size_t arraySize = 11;
   unsigned int n[ arraySize ] =
   { 0, 0, 0, 0, 0, 0, 1, 2, 4, 2, 1 };

   cout << "Grade distribution:" << endl;

   // for each element of array n, output a bar of the chart
   for ( size_t i = 0; i < n.size(); ++i )
   {
      // output bar labels ("0-9:", ..., "90-99:", "100: " )
      if ( 0 == i )
         cout << " 0-9: ";
      else if ( 10 == i )
         cout << " 100: ";
      else
         cout << i * 10 << "-" << ( i * 10 ) + 9 << ": ";

      // print bar of asterisks
      for ( unsigned int stars = 0; stars < n[ i ]; ++stars )
         cout << '*}';

      cout << endl; // start a new line of output
   } // end outer for
} // end main
```

```
Grade distribution:
0-9:
10-19:
20-29:
30-39:
40-49:
50-59: *
60-69: *
70-79: **
80-89: ****
90-99: ***
100: *
```

# Fig. 7.9 | Bar chart printing program.

n[10] indicates the number of grades of 100. The GradeBook versions in Figs. 7.15–7.16 and Figs. 7.22–7.23 contain code that calculates these grade frequencies based on a set of grades. For now, we manually create the array by looking at the set of grades.

The program reads the numbers from the array and graphs the information as a bar chart, displaying each grade range followed by a bar of asterisks indicating the number of