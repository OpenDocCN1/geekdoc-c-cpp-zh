The following code shows an if/else statement that uses a call to the function:

```
int value = 20;
if (isValid(value))
    cout << "The value is within range.\n";
else
    cout << "The value is out of range.\n";
```

When this code executes, the message “The value is within range.” will be displayed.

Program 6-15 shows another example. This program has a function named isEven which returns true if its argument is an even number. Otherwise, the function returns false.

# Program 6-15

```
// This program uses a function that returns true or false.
#include <iostream>
using namespace std;

// Function prototype
bool isEven(int);

int main()
{
    int val;

    // Get a number from the user.
    cout << "Enter an integer and I will tell you ";
    cout << "if it is even or odd: ";
    cin >> val;

    // Indicate whether it is even or odd.
    if (isEven(val))
        cout << val << " is even.\n";
    else
        cout << val << " is odd.\n";
    return 0;
}

/********************************************************************
 * Definition of function isEven. This function accepts an          *
 * integer argument and tests it to be even or odd. The function    *
 * returns true if the argument is even or false if the argument    *
 * is odd. The return value is a bool.                              *
 ********************************************************************/
bool isEven(int number)
{
    bool status;

    if (number % 2 == 0)
        status = true; // The number is even if there is no remainder.
    else
        status = false; // Otherwise, the number is odd.
    return status;
}
```