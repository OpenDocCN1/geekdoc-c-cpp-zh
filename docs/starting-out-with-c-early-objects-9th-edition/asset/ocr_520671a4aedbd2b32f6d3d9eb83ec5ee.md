Pointer variables can also be used to accept array addresses as arguments. Either subscript or pointer notation may then be used to work with the contents of the array. This is demonstrated in Program 10-12.

# Program 10-12

```
// This program demonstrates that a pointer may be used as a
// parameter to accept the address of an array. Either subscript
// or pointer notation may be used.
#include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
void getSales(double *sales, int size);
double totalSales(double *sales, int size);

int main()
{
   const int QUARTERS = 4;
   double sales[QUARTERS];

   getSales(sales, QUARTERS);
   cout << setprecision(2);
   cout << fixed << showpoint;
   cout << "The total sales for the year are $";
   cout << totalSales(sales, QUARTERS) << endl;
   return 0;
}

/********************************************************************
 * Definition of getSales. This function uses a pointer to accept   *
 * the address of an array of doubles. The number of elements in   *
 * the array is passed as a separate integer parameter. The        *
 * The function asks the user to enter the sales figures for       *
 * four quarters, then stores those figures in the array using     *
 * subscript notation.                                             *
 ********************************************************************/
void getSales(double *array, int size)
{
   for (int count = 0; count < size; count++)
   {
      cout << "Enter the sales figure for quarter ";
      cout << (count + 1) << ": ";
      cin >> array[count];
   }
}

/********************************************************************
 * Definition of totalSales. This function uses a pointer to       *
 * accept the address of an array of doubles whose size is         *
 * is passed as a separate parameter. The function uses pointer    *
 * notation to sum the elements of the array.                      *
 ********************************************************************/
```