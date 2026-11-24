```
//********************************************************************
// This program calculates and prints the tuition refund
// owed a student given the beginning and ending dates of the
// semester and the withdrawal date.
//********************************************************************

#include <iostream>
#include <cmath>
using namespace std;

const float TUITION = 3500.00;

bool IsLeapYear(int year);        // Prototype for subalgorithm
// Returns true if the year is a leap year

int Day(int month, int dayOfMonth, int year);
// This function computes and returns the day number within a year,
// given the date. It accounts correctly for leap years.
// Pre: The month, day, and year are within the proper range

int main ()
{
   int month, day, year;
   int start, last, withdraw;
   float fraction;
   float refund;

   cout << "Enter the month, day, and year of beginning of semester."
        << endl;
   cin >> month >> day >> year;
   start = Day(month, day, year);

   cout << "Enter the month, day, and year of end of semester."
        << endl;
   cin >> month >> day >> year;
   last = Day(month, day, year);

   cout << "Enter the month, day, and year of withdrawal."
        << endl;
   cin >> month >> day >> year;
   withdraw = Day(month, day, year);

   fraction = static_cast<float>(last - withdraw + 1) /
              static_cast<float>(last - start + 1);

   refund = TUITION * fraction;
   cout << "The student gets a refund of $" << fixed
        << setprecision(2) << refund << endl;

   return 0;
}

//********************************************************************
int Day(int month, int dayOfMonth, int year)
// This function computes and returns the day number within a year.
```