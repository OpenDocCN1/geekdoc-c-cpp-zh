Program 3-16 shows how the setw and setprecision manipulators may be combined to control the way floating-point numbers are displayed.

# Program 3-16

```
// This program asks for sales figures for three days.
// The total sales are calculated and displayed in a table.
#include <iostream>
#include <iomanip> // Header file needed to use stream manipulators
using namespace std;

int main()
{
   double day1, day2, day3, total;

   // Get the sales for each day
   cout << "Enter the sales for day 1: ";
   cin >> day1;
   cout << "Enter the sales for day 2: ";
   cin >> day2;
   cout << "Enter the sales for day 3: ";
   cin >> day3;

   // Calculate total sales
   total = day1 + day2 + day3;

   // Display the sales figures
   cout << "\nSales Figures\n";
   cout << "----------------\n";
   cout << setprecision(5);
   cout << "Day 1: " << setw(8) << day1 << endl;
   cout << "Day 2: " << setw(8) << day2 << endl;
   cout << "Day 3: " << setw(8) << day3 << endl;
   cout << "Total: " << setw(8) << total << endl;
   return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter the sales for day 1: 321.57[Enter]
Enter the sales for day 2: 269.60[Enter]
Enter the sales for day 3: 307.00[Enter]

Sales Figures
----------------
Day 1: 321.57
Day 2: 269.6
Day 3: 307
Total: 898.17