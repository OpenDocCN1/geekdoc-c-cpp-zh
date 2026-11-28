And the elements in row 2 are
score[2][0]
score[2][1]
score[2][2]
score[2][3]

The subscripted references are used in a program just like the references to elements in a one-dimensional array. For example, the following statement assigns the value 92.25 to the element at row 2, column 1 of the score array:

```
score[2][1] = 92.25;
```

And the following statement displays the element at row 0, column 2:

```
cout << score[0][2];
```

Programs that cycle through each element of a two-dimensional array usually do so with nested loops. Program 8-21 shows an example.

# Program 8-21

```
// This program uses a two-dimensional array. The
// data stored in the array is read in from a file.
#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;

int main()
{
   const int NUM_DIVS = 3;      // Number of divisions
   const int NUM_QTRS = 4;      // Number of quarters
   double sales[NUM_DIVS][NUM_QTRS]; // 2D array with 3 rows & 4 columns
   double totalSales = 0;       // Accumulates total sales
   int div, qtr;                // Loop counters
   ifstream inputFile;          // Used to read data from a file

   inputFile.open("sales2.dat");
   if (!inputFile)
      cout << "Error opening data file.\n";
   else
   {
      cout << fixed << showpoint << setprecision(2);
      cout << "Quarterly Sales by Division\n\n";

      // Nested loops are used to fill the array with quarterly
      // sales figures for each division and to display the data
      for (div = 0; div < NUM_DIVS; div++)
      {
         for (qtr = 0; qtr < NUM_QTRS; qtr++)
         {
            cout << "Division " << (div + 1)
                 << ", Quarter " << (qtr + 1) << ": $";
            inputFile >> sales[div][qtr];
            cout << sales[div][qtr] << endl;
         }
         cout << endl;          // Print blank line
      }
      inputFile.close();
   }
}
```