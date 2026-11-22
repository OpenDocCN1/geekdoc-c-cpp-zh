# Figure 11 Logic for calculating a running total

![](bbox=[0.14, 0.13, 0.92, 0.46])

When the loop finishes, the accumulator will contain the total of the numbers that were read by the loop. Notice that the first step in the flowchart is to set the accumulator variable to 0. This is a critical step. Each time the loop reads a number, it adds it to the accumulator. If the accumulator starts with any value other than 0, it will not contain the correct total when the loop finishes.

Let's look at a program that calculates a running total. Program 12 calculates a company's total sales over a period of time by taking daily sales figures as input and calculating a running total of them as they are gathered.

# Program 12

```
// This program takes daily sales figures over a period of time
// and calculates their total.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   int days;          // Number of days
   double total = 0.0; // Accumulator, initialized with 0

   // Get the number of days.
   cout << "For how many days do you have sales figures? ";
```