# Using the Value of a Conditional Expression

Remember, in C++ all expressions have a value, and this includes the conditional expression. If the first sub-expression is true, the value of the conditional expression is the value of the second sub-expression. Otherwise it is the value of the third sub-expression. Here is an example of an assignment statement that uses the value of a conditional expression:

```
a = (x > 100) ? 0 : 1;
```

The value assigned to variable a will be either 0 or 1, depending upon whether x is greater than 100. This statement has the same logic as the following if/else statement:

```
if (x > 100)
    a = 0;
else
    a = 1;
```

Program 4-22 can be used to help a consultant calculate her charges. Her rate is $50.00 per hour, but her minimum charge is for five hours. The conditional operator is used in a statement that ensures the number of hours does not go below five.

# Program 4-22

```
// This program calculates a consultant's charges at $50
// per hour, for a minimum of 5 hours. The ?: operator
// adjusts hours to 5 if fewer than 5 hours were worked.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
    const double PAY_RATE = 50.0; // Hourly pay rate
    const int MIN_HOURS = 5; // Minimum billable hours
    double hours,
           charges; // Total charges

    // Get the hours worked
    cout << "How many hours were worked? ";
    cin >> hours;

    // Determine how many hours to charge for
    hours = hours < MIN_HOURS ? MIN_HOURS : hours;

    // Calculate and display the charges
    charges = PAY_RATE * hours;
    cout << fixed << showpoint << setprecision(2)
         << "The charges are $" << charges << endl;
    return 0;
}
```