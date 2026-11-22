Program 13 shows this type of code used in a function. Instead of asking the user to enter the sales for day 0, day 1, and so forth, it displays the names of the days.

# Program 13

```
```cpp
// This program demonstrates an enumerated data type.
#include <iostream>
#include <iomanip>
using namespace std;

enum Day { MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY };

// Function prototype
void displayDayName(Day);

int main()
{
   const int NUM_DAYS = 5;      // The number of days
   double sales[NUM_DAYS];      // To hold sales for each day
   double total = 0.0;          // Accumulator
   Day workDay;                 // Loop counter

   // Get the sales for each day.
   for (workDay = MONDAY; workDay <= FRIDAY;
      workDay = static_cast<Day>(workDay + 1))
   {
      cout << "Enter the sales for day ";
      displayDayName(workDay);
      cout << ": ";
      cin >> sales[workDay];
   }

   // Calculate the total sales.
   for (workDay = MONDAY; workDay <= FRIDAY;
      workDay = static_cast<Day>(workDay + 1))
      total += sales[workDay];

   // Display the total.
   cout << "The total sales are $ " << setprecision(2)
      << fixed << total << endl;

   return 0;
}

//********************************************************************
// Definition of the displayDayName function *
// This function accepts an argument of the Day type and *
// displays the corresponding name of the day. *
//********************************************************************
(program continues)
```
```