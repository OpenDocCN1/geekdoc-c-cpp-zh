# Problem Solving Case Study

```
IF the remainder isn't 0
RETURN true       (We know the year is a leap year)
Divide the year by 400   (To get to this step, the year must be divisible by 100)
IF the remainder isn't 0
RETURN false      (We know the year is not a divisible-by-400 leap year)
RETURN true       (To get to this point, the year is divisible by 400)
                      (The year is a divisible-by-400 leap year)
```

The only piece left is to write the results. If IsLeapYear returns true, then we write that the year is a leap year; otherwise, we write that it is not a leap year. Now we can write the complete algorithm for this problem.

# Main Algorithm

+   Prompt the user to enter a four-digit year
+   Read the year
+   If IsLeapYear(year)
+   Write year is a leap year
+   ELSE
+   Write year is not a leap year

Not only is this algorithm clear, concise, and easy to follow, but once you have finished the next few chapters, you will see that it is easy to translate into a C++ program. We present the program here so that you can compare it to the algorithm. You do not need to know how to read C++ programs to begin to see the similarities. Note that the symbol % is what C++ uses to calculate the remainder, and whatever appears between // and the end of the line is a comment that is ignored by the compiler.

```
// ****Leap year program
// This program inputs a year and prints whether the year
// is a leap year
// ********************************************************

#include <iostream>        // Access output stream

using namespace std;

bool IsLeapYear( int year ); // Prototype for subalgorithm

int main()
{
   int year;              // Year to be tested
   cout << "Enter a year AD, for example, 1997."
   << endl;               // Prompt for input
```