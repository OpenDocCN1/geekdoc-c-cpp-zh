Item 4 from the menu.

# Program 5-8

```
// This menu-driven Health Club membership program carries out the
// following tasks based on the user's choice entered. A do-while loop
// allows the program to repeat until the user selects menu choice 4.
// Include iomanip.h
// Include conio.h
// using namespace std;
#include <iostream>
#include <iomanip>
#include <conio.h>
using namespace std;

// Constants for membership rates
const double ADULT_RATE = 40.0;
const double CHILD_RATE = 20.0;
const double SENIOR_RATE = 30.0;

int choice; // Menu choice
int months; // Number of months
double charges; // Monthly charges;

do
{
    // Display the menu and get the user's choice.
    cout << "\n\n Health Club Membership Menu:\n";
    cout << "1. Standard Adult Membership\n";
    cout << "2. Child Membership\n";
    cout << "3. Senior Citizen Membership\n";
    cout << "4. Quit the Program\n";
    cout << "Enter your choice: ";
```