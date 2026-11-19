```
Factorial after multiplication = 0
Current factorial = 0
Factorial after multiplication = 0
Current factorial = 0
Factorial after multiplication = 0
Current factorial = 0
Factorial after multiplication = 0
Value of Factorial is 0
```

Looking at the for statement header in the program code, we realize that we have set the initial value of the multiplier variable i to zero. The first time that the multiplication is done, the product is set to zero and remains at zero thereafter. Changing the initial value of the multiplier variable i to 1 will rectify the problem, as shown below in the updated version of the program.

```
// This program finds the factorial of the user's input non-negative
// integer.
#include <iostream>
#include <cstdlib>
using namespace std;

int main ( ) {
  int x;
  int factorial = 1; // initialize value of factorial
  cout << "Please enter a non-negative integer: ";
  cin >> x;
  if ((cin.eof ( ) && cin.good ( ))
  {for (int i = 1; i <= x; ++i)
  { cout << "Current factorial = " << factorial
    << endl;
    factorial *= i;
    cout << "Factorial after multiplication = "
    << factorial << endl;
  }
  cout << "Value of Factorial is " << factorial << endl;
  }
  else
  if (!cin.good ( ))
    cout << "Invalid input value";
  return EXIT_SUCCESS;
```