![](bbox=[0.28, 0.06, 0.85, 0.26])

# FIGURE 7.1 While and Do-While Loops

After we look at some additional looping constructs, we offer some guidelines for determining when to use each type of loop.

Here is a program that encloses the activity message code in a Do-While statement:

```
```cpp
// ****************
// Activity program
// This program outputs an appropriate activity
// for a given temperature.
// ****************
#include <iostream>
#include <string>
using namespace std;

int main()
{
   int temperature; // The outside temperature
   int raining;
   char signal; // Repeat while signal is 'c'
   do
   {
      // Read and echo temperature
      cout << "Enter the outside temperature: " << endl;
      cin >> temperature;
      cout << "Enter 1 if it is raining and 0 if it is not." << endl;
      cin >> raining;
      cout << "The current temperature is " << temperature;
      switch (raining)
      {
         case 0 : cout << " and it is not raining." << endl;
            if (temperature > 60)
               cout << " Go for a walk." << endl;
            else
               cout << "Read a good book." << endl;
            break;
      }
```
```