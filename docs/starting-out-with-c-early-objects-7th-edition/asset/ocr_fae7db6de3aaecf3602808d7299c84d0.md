```
```cpp
// This program tests a customer number to determine whether
// it is in the proper format.
#include <iostream>
#include <cctype>
#include <cstring>
using namespace std;

// Function prototypes
bool testNum(char []);

int main()
{
  const int NUM_LENGTH = 8; // Holds customer number
  char customer[NUM_LENGTH]; // Holds customer number

  // Get the customer number from the user.
  cout << "Enter a customer number in the form ";
  cout << "LLLLNNNN\n";
  cout << "(Letters LLLL and digits NNNN): ";
  cin.getline(customer, NUM_LENGTH);

  // Test the customer number and print results.
  if (testNum(customer))
    cout << "That's a valid customer number.\n";
  else
    cout << "That is not the proper format of the\n";
    cout << "customer number. Here is an example:\n";
    cout << "   ABCD1234\n";

  return 0;
}

//********************************************************************
* Definition of function testNum. *
//********************************************************************
```
```