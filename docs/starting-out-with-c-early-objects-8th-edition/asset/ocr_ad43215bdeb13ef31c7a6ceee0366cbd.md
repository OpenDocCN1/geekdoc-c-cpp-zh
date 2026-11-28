# Program 8-7 (continued)

```
#include <iomanip>
#include <string>
using namespace std;

int main()
{
   const int NUM_MONTHS = 12;
   int choice;
   string name[NUM_MONTHS] =
      { "January", "February", "March", "April",
        "May", "June", "July", "August",
        "September", "October", "November", "December" };

   int days[NUM_MONTHS] = {31, 28, 31, 30,
                           31, 30, 31, 31,
                           30, 31, 30, 31};

   cout << "This program will tell you how many days are "
        << "in any month.\n\n";

   // Display the months
   for (int month = 1; month <= NUM_MONTHS; month++)
      cout << setw(2) << month << "  " << name[month-1] << endl;

   cout << "\nEnter the number of the month you want: ";
   cin >> choice;

   // Use the choice the user entered to get the name of
   // the month and its number of days from the arrays.
   cout << "The month of " << name[choice-1] << " has "
        << days[choice-1] << " days.\n";

   return 0;
}
```

# Program Output with Example Input Shown in Bold

This program will tell you how many days are in any month.

1 January
2 February
3 March
4 April
5 May
6 June
7 July
8 August
9 September
10 October
11 November
12 December

Enter the number of the month you want: 4[Enter]
The month of April has 30 days.