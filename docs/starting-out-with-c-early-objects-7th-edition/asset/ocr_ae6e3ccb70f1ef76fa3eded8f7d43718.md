Regular wages = base pay rate * regular hours
Overtime wages = overtime pay rate * overtime hours
Total wages = regular wages + overtime wages
Display total wages

Figure 2-28 shows the C++ code for the program.

# Program 2-20

```
// This program calculates hourly wages, including overtime.
// Filename: Overtime.cpp
#include <iostream>
using namespace std;

int main()
{
   double basePayRate = 18.25,    // Base pay rate
          regularHours = 40.0,    // Hours worked less than 40
          overtimeHours = 10,     // Overtime hours worked
          overtimeRate = 27.38,   // Overtime pay rate
          regularWages,           // Computed regular wages
          overtimeWages,          // Computed overtime wages
          totalWages;             // Total wages

   // Calculate regular wages
   regularWages = basePayRate * regularHours;

   // Calculate overtime wages
   overtimeWages = overtimeRate * overtimeHours;

   // Calculate total wages
   totalWages = regularWages + overtimeWages;

   // Display total wages
   cout << "Wages for this week are $" << totalWages << endl;

   return 0;
}
```

# Program Output

Wages for this week are $1001.8

Notice that the output displays the wages as $1001.8, with just one digit after the decimal point. In Chapter 3 you will learn to format output so you can control how it displays.