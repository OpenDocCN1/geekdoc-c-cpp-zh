This program segment converts the integer value 1200 to a string. The string is stored in the array numArray. The third argument, 10, means the number should be written in decimal, or base 10 notation. The output of the cout statement is

```
1200
```

> WARNING! As always, C++ performs no array bounds checking. Make sure the array whose address is passed to itoa is large enough to hold the converted number, including the null terminator.

Now let's look at Program 10-10, which uses a string-to-number conversion function, atoi. It allows the user to enter a series of values, or the letters q or Q to quit. The average of the numbers is then calculated and displayed.

# Program 10-10

```
// This program demonstrates the strtomp and atoi functions.
#include <iostream>
#include <cctype> // For tolower
#include <cstring> // For strtomp
#include <cstdlib> // For atoi
using namespace std;

int main()
{
   const int SIZE = 20; // Array size
   char input[SIZE]; // To hold user input
   int total = 0; // Accumulator
   int count = 0; // Loop counter
   double average; // To hold the average of numbers

   // Get the first number.
   cout << "This program will average a series of numbers.\n";
   cout << "Enter the first number or Q to quit: ";
   cin.getline(input, SIZE);

   // Process the number and subsequent numbers.
   while (tolower(input[0]) != 'q')
   {
      total += atoi(input); // Keep a running total
      count++; // Count the numbers entered
      // Get the next number.
      cout << "Enter the next number or Q to quit: ";
      cin.getline(input, SIZE);
   }

   // If any numbers were entered, display their average.
   if (count != 0)
   {
      average = static_cast<double>(total) / count;
      cout << "Average: " << average << endl;
   }

   return 0;
}
```