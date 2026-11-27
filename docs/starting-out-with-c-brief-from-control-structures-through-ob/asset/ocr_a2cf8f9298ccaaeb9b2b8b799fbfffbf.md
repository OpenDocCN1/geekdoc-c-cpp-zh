```
Day workDay; // Define a Day variable

// ERROR!!! This code will NOT work.
for (workDay = MONDAY; workDay <= FRIDAY; workDay++)
{
    cout << "Enter the sales for day "
         << workDay << " : ";
    cin >> sales[workDay];
}
```

Notice that the for loop's update expression uses the ++ operator to increment workDay. Although this works fine with an int variable, the ++ operator cannot be used with an enum variable. Instead, you must convert workDay++ to an equivalent expression that will work. The expression workDay++ attempts to do the same thing as:

```
workDay = workDay + 1; // Good idea, but still won't work.
```

However, this still will not work. We have to use a cast to explicitly convert the expression workDay + 1 to the Day data type, like this:

```
workDay = static_cast<Day>(workDay + 1);
```

This is the expression that we must use in the for loop instead of workDay++. The corrected for loop looks like this:

```
for (workDay = MONDAY; workDay <= FRIDAY;
     workDay = static_cast<Day>(workDay + 1))
{
    cout << "Enter the sales for day "
         << workDay << " : ";
    cin >> sales[workDay];
}
```

Program 11-13 is a version of Program 11-12 that is modified to use a Day variable to step through the elements of the sales array.

# Program 11-13

```
// This program demonstrates an enumerated data type.
#include <iostream>
#include <iomanip>
using namespace std;

enum Day { MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY };

int main()
{
   const int NUM_DAYS = 5;     // The number of days
   double sales[NUM_DAYS];     // To hold sales for each day
   double total = 0.0;         // Accumulator
   Day workDay;                // Loop counter
```