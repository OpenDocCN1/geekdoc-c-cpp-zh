```
```cpp
int testVal = 0;
while (testVal++ < 10)
{
   if (testVal == 4)
   {
      continue;
      cout << testVal << " ";
   }
}
```
```

This loop looks like it displays the integers 1 through 10. When testVal is equal to 4, however, the continue statement causes the loop to skip the cout statement and begin the next iteration. The output of the loop is

+   1 2 3 5 6 7 8 9 10

Program 26 demonstrates the continue statement. The program calculates the charges for DVD rentals, where current releases cost $3.50 and all others cost $2.50. If a customer rents several DVDs, every third one is free. The continue statement is used to skip the part of the loop that calculates the charges for every third DVD.

# Program 26

```
```cpp
// This program calculates the charges for DVD rentals.
// Every third DVD is free.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   int dvdCount = 1;      // DVD counter
   int numDVDs;           // Number of DVDs rented
   double total = 0.0;    // Accumulator
   char current;          // Current release, Y or N

   // Get the number of DVDs.
   cout << "How many DVDs are being rented? ";
   cin >> numDVDs;

   // Determine the charges.
   do
   {
      if ((dvdCount % 3) == 0)
      {
         cout << "DVD #" << dvdCount << " is free\n";
         continue; // Immediately start the next iteration
      }

      cout << "Is DVD #" << dvdCount;
      cout << " a current release? (Y/N) ";
      cin >> current;
      if (current == 'Y' || current == 'y')
         total += 3.50;
      else
         total += 2.50;
   } while (dvdCount++ < numDVDs);
```
```