```
// Ex3_10.cpp
// Using an indefinite for loop to compute an average
#include <iostream>
using std::cin;
using std::cout;
using std::endl;

int main()
{
   double value {};     // Value entered stored here
   double sum {};       // Total of values accumulated here
   int i {};            // Count of number of values
   char indicator {'n'}; // Continue or not?

   for(;;)              // Indefinite loop
   {
      cout << endl
           << "Enter a value: ";   // Prompt
      cin >> value;               // Read a value
      ++i;                        // Increment count
      sum += value;               // Add current input to total

      cout << endl
           << "Do you want to enter another value (enter y or n)? ";
      cin >> indicator;           // Read indicator
      if (('n' == indicator) || ('N' == indicator)) // Exit from loop
         break;
   }

   cout << endl
        << "The average of the " << i
        << " values you entered is " << sum/i << ".\n"
        << endl;
   return 0;
}
```

# How It Works

This program computes the average of an arbitrary number of values. After each value is entered, you must indicate whether you want to enter another value, by entering a single character, y or n. Typical output from executing this example is:

```
Enter a value: 10

Do you want to enter another value (enter y or n)? y

Enter a value: 20

Do you want to enter another value (enter y or n)? y

Enter a value: 30

Do you want to enter another value (enter y or n)? n
```